# Development

Everything needed to work on the integration is in the repository; machine-specific values and
secrets live in `.env` (git-ignored). Every project task is a Python script under `scripts/`,
invoked the same way on Windows and Linux.

## Prerequisites

- **git**
- **[uv](https://docs.astral.sh/uv/)** — provisions the pinned Python (3.14) and installs
  dependencies; the system Python version does not matter (any Python 3.10+ can drive the
  scripts).
  - Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
  - Windows: `powershell -c "irm https://astral.sh/uv/install.ps1 | iex"`

  Open a new terminal afterwards so `uv` is on `PATH`.
- **Windows only: [Docker Desktop](https://www.docker.com/products/docker-desktop/)**, for the
  test suite (see [Tests on Windows](#tests-on-windows)).

## Setup

```
git clone https://github.com/zyndata/ksef-notification.git
cd ksef-notification
python scripts/setup.py
```

(`python` may be `python3` on Linux — either works for the scripts.)

This creates `.venv/` with Python 3.14, installs the pinned dev dependencies from
`requirements-dev.txt`, and installs the pre-commit hooks. It is idempotent — re-run it after
`requirements-dev.txt` changes.

For the deploy script, copy `.env.example` to `.env` and fill in `HA_CONFIG_DIR`. The `KSEF_*`
variables are optional and used only for manual checks against a live KSeF **test**
environment; nothing in the test suite reads them.

## Everyday tasks

| Command | What it does |
|---|---|
| `python scripts/lint.py` | `ruff check` + `ruff format --check` (what CI runs) |
| `python scripts/format.py` | auto-format + auto-fix lint findings |
| `python scripts/test.py [pytest args]` | run the test suite (e.g. `python scripts/test.py -k manifest`) |
| `python scripts/install.py` | deploy `custom_components/ksef_notification/` into a local HA instance |
| `python scripts/release.py` | check that `manifest.json` and `CHANGELOG.md` agree (see [Releasing](#releasing)) |
| `python scripts/github_setup.py [--dry-run]` | apply the GitHub repository settings (description, topics, security, rulesets) |
| `python scripts/make_branding.py` | redraw the icon and logo into `custom_components/ksef_notification/brand/` (see [BRANDING.md](BRANDING.md)) |

Tests use `pytest-homeassistant-custom-component` and must pass with **no network access**.
Every fixture under `tests/fixtures/` is **synthetic** — written by hand to the shape of a real
KSeF response, with invented companies, NIPs and amounts. A real response with the names
changed is still real data and never goes into the repository.

### Tests on Windows

Home Assistant imports `fcntl` (`homeassistant/runner.py`), a Unix-only module, so
`pytest-homeassistant-custom-component` fails at plugin import on Windows — before any test
runs. Everything else (`setup.py`, `lint.py`, `format.py`, `install.py`, `release.py`) works on
both systems.

On Windows, `python scripts/test.py` therefore runs the suite in a Linux container:

- The image is built from `scripts/test.Dockerfile` on first use and tagged
  `ksef-notification-test:<hash>`, the hash covering that file and `requirements-dev.txt`. A
  change to either builds a new image automatically; the build is the only step that needs
  network access.
- The working tree is mounted read-only and copied inside the container without `.venv`, `.git`
  and the caches (copying the virtualenv through the mount takes minutes).
- The container runs with `--network none`, which also proves the offline requirement.

Arguments are passed through to pytest unchanged. On Linux and in CI the same command runs
pytest from `.venv` directly; `python scripts/test.py --docker` forces the container there too.
Old images can be removed with `docker image prune --filter reference=ksef-notification-test`.

### Translations

`strings.json` is the source of truth; `translations/en.json` is a byte-identical copy of it.
Editing a user-facing string means editing both — `tests/test_strings.py` fails otherwise.
`hassfest` validates `strings.json` and `en.json` for a custom integration and ignores every
other language file, so a translation's completeness can only be checked by
`tests/test_strings.py`. Its parity checks run for every code in `TRANSLATED` (now `pl`): the
same keys as `strings.json`, no empty text, the same `{placeholders}`, and no text left in
English except the short list in `SAME_IN_POLISH` (abbreviations such as VAT). A new language
is added to `TRANSLATED`.

Polish phrases with a number avoid plural forms ("Nowe faktury kosztowe: {count}", "jeszcze
{count}"): the formatter substitutes a number and nothing else, and Polish needs three forms.

In a running Home Assistant, a changed translation needs a **full restart**. Reloading the
integration re-reads the code but not the frontend's translation cache.

### Guard-rail tests

Some tests check the shape of the repository rather than behaviour:

| Test | Checks |
|---|---|
| `test_release.py` | `manifest.json`'s version has a dated `CHANGELOG.md` section and is the newest one |
| `test_syntax_floor.py` | every shipped module parses on Python 3.13 (see [Versions and pins](#versions-and-pins)) |
| `test_purity.py` | `core/*` imports only the standard library, reads no clock and does no I/O; `client/*` never imports `core` |
| `test_strings.py` | every step, error, abort reason, entity, exception and issue has a string; `en.json` equals `strings.json`; every translation is complete (see [Translations](#translations)) |
| `test_branding.py` | the brand images exist with the sizes and transparency the brand-image rules require |
| `test_repository.py` | no tracked document links to a git-ignored local working file; only `validate-weekly.yml` has a schedule (see [CI](#ci)) |
| `test_dev_env.py` | the uv Python location stays stable on Linux |

### Budget and failure tests

`tests/test_budget.py` counts every request the integration sends over a simulated day and week
and asserts the peaks per KSeF limit group in sliding windows — the same numbers
`docs/KSEF_API.md` and `docs/ARCHITECTURE.md` quote. A change that costs more requests fails
there; update the documents together with the numbers. It also asserts that memory held by the
integration does not grow over a week. `tests/test_resilience.py` replays each failure path
end to end with the replies KSeF TEST gave when the failure was provoked.

Tests that are about *how often* something happens step time by the minute (`ha_setup.minutes`):
`advance` lets only one due timer fire per jump, so a check scheduled too soon would hide inside
a 15-minute jump.

### Provoking failures on TEST

KSeF TEST has endpoints meant for this, all acting on the **authenticated context** (so they need
an identity that owns a context, not just a read-only token):

| Failure | How |
|---|---|
| Revoked KSeF token | `POST /tokens` (generate one with `InvoiceRead`), then `DELETE /tokens/{referenceNumber}` |
| Token without `InvoiceRead` | `POST /tokens` with another permission only |
| HTTP 429 | `POST /testdata/rate-limits` with lowered values; `DELETE /testdata/rate-limits` resets them and lifts the block |
| Blocked account (status 480) | `POST /testdata/context/block` / `…/unblock` with `{"contextIdentifier": {"type": "Nip", "value": …}}` |

An identity that owns a context can be created on TEST with a self-signed certificate (MF's
official clients include a test-certificate tool). Use only invented NIPs and invented invoice
content, and print status codes rather than bodies: TEST data is shared between integrators.

## Deploying into a test Home Assistant instance

Use the KSeF **test** environment for every manual test. Its data is fictional by definition;
production invoices never belong in a development setup.

### HACS custom repository (simplest for Home Assistant OS)

Home Assistant OS has no config folder a dev machine can write to directly, so install from
the repository instead — this is also the closest thing to how users install it.

1. In HACS: **⋮ → Custom repositories**, paste `https://github.com/zyndata/ksef-notification`,
   category **Integration**, **Add**.
2. Find **KSeF Notification**, **Download**, then restart Home Assistant.
3. To pick up new work: publish a release (below), then **Redownload** in HACS and restart.

HACS installs the newest release and shows its version number. To test an unreleased commit,
pick **Redownload → show all versions → main** — HACS then names the install by its commit
hash.

### Local config folder (a container or Core install on the same machine)

1. Set `HA_CONFIG_DIR` in `.env` to your HA configuration directory (the folder containing
   `configuration.yaml`), as a normal absolute path for the system you are on.
2. `python scripts/install.py` — copies the integration in (refusing to touch a symlinked
   target), then restart Home Assistant.

Alternative on Linux: symlink once and only restart HA afterwards:
`ln -s "$(pwd)/custom_components/ksef_notification" /path/to/ha-config/custom_components/ksef_notification`.

### Home Assistant OS over a network share

To use `scripts/install.py` against a HAOS instance, install the **Samba share** add-on, start
it, authenticate to `\\homeassistant` from the dev machine first (otherwise the script reports
the directory as missing), then set `HA_CONFIG_DIR=\\homeassistant\config`. The `.env` parser
keeps backslashes literally — no quoting or escaping.

## Releasing

One version number, in `custom_components/ksef_notification/manifest.json`. Home Assistant
shows it under the integration, HACS shows it in the store, and the git tag mirrors it. Nothing
derives a version from the git history.

1. Bump `version` in `manifest.json` (SemVer).
2. In `CHANGELOG.md`, rename `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD`, add a fresh empty
   `## [Unreleased]` above it, and update the link references at the bottom of the file.
3. `python scripts/release.py` — checks that the two agree. `tests/test_release.py` checks the
   same thing in CI, so a forgotten bump fails the build rather than reaching a user.
   `--notes` prints the section that becomes the release page.
4. Commit, push, wait for **CI** and **Validate** to pass on that commit, then
   `python scripts/release.py --tag` — it refuses a dirty tree or an existing tag, then pushes
   `vX.Y.Z`.
5. The **Release** workflow picks the tag up, re-checks the tag against the manifest, and
   publishes a GitHub release whose notes are that changelog section. HACS offers it within
   the hour.

Before any release, scan what is being published for secrets and invoice data: tokens, JWTs,
NIPs, bank account numbers, company or person names, invoice numbers or amounts from a real
invoice, Home Assistant URLs. The repository is public from 1.0.0 on, and its whole history
with it.

Never publish a release as a *pre-release*: HACS hides those unless the user has opted into
beta versions, so the update would silently not appear.

## Versions and pins

- `requirements-dev.txt` pins exact versions. `pytest` must stay at the exact version
  `pytest-homeassistant-custom-component` requires — bump the two together (phcc tracks Home
  Assistant releases; its version also pins the `homeassistant` package used in tests). Prefer
  a phcc release that pins a stable Home Assistant over one pinning a beta.
- `astral-sh/setup-uv` is pinned to a full version: since v8 it publishes no `v8`-style tags, so
  Dependabot offers no update from one.
- The `ruff` pin must match the `rev` in `.pre-commit-config.yaml`.
- The Python version for the venv is pinned in `scripts/_env.py` (`PYTHON_VERSION`); the test
  image's base (uv and Python) in `scripts/test.Dockerfile`.
- `hacs.json`'s `homeassistant` minimum is the oldest Home Assistant the suite passes on. When
  the pins move to a newer one, run the suite once more on the old test image before keeping
  the minimum (done for 2026.9.4 with the pins at 2026.10.4); otherwise raise it.
- **Shipped code has a syntax floor of Python 3.13**, one release below what the minimum Home
  Assistant runs. A newer grammar is not a degraded feature — the integration fails to import
  and the user gets a traceback instead of a config flow, and the manual install route has no
  version gate at all. `tests/test_syntax_floor.py` parses every shipped module against that
  floor; it is the only thing that catches it, because the dev interpreter is 3.14.
- **Where uv keeps that Python matters on Linux.** A snap sets `XDG_DATA_HOME` to a
  per-revision directory, and a venv whose interpreter lives there breaks on the next snap
  update. `scripts/_env.py` (`uv_environ`) points uv at `~/.local/share/uv/python` only in that
  case; `python scripts/setup.py` rebuilds a venv that has lost its interpreter.

## CI

| Workflow | Runs on | What it does |
|---|---|---|
| **CI** (`ci.yml`) | push to `main`, pull request | `scripts/setup.py` + `scripts/lint.py` + `scripts/test.py`, i.e. exactly what you run locally |
| **Validate** (`validate.yml`) | push to `main`, pull request | `hassfest` (Home Assistant manifest and translation checks) and HACS validation (no check ignored) |
| **Validate weekly** (`validate-weekly.yml`) | every Monday | calls `validate.yml`, so a rule that changed upstream shows up without a push |
| **CodeQL** (no file) | push to `main`, pull request, weekly | security scan of the Python code and the workflows; see [below](#codeql) |
| **Release** (`release.yml`) | a `v*` tag | publishes the release (see [Releasing](#releasing)); the only one with write access to the code and releases |

**CI** and **Validate** must be green on a commit before it is tagged. The weekly run is a warning
only, nothing depends on it.

### "The … workflow will be disabled soon"

A mail from GitHub with this subject is not a fault in the project. In a public repository GitHub
disables a workflow **that has a schedule** after 60 days without activity in the repository, and
announces it first
([GitHub's rule](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)).

- The mail should name **Validate weekly**, the only workflow with a schedule. Nothing has to be
  done: **CI**, **Validate** and **Release** keep working.
- Any push before the date in the mail restarts the 60 days.
- Already disabled? *Actions → Validate weekly → Enable workflow*, or
  `gh workflow enable validate-weekly.yml`. `gh workflow list --all` shows the state of each.
- If the mail names another workflow, somebody gave it a `schedule`. Move that schedule out:
  disabling switches off **every** trigger in the file, so `validate.yml` with a schedule would
  stop checking pushes too and block releases. `tests/test_repository.py` fails on it.

Until 2026-12-01 the schedule was part of `validate.yml`; that is why it was split. Keeping the
repository artificially active (empty commits, "keepalive" actions) was considered and rejected:
it fills the history or needs wider permissions, and saves one click.

### CodeQL

Enabled on 2026-12-01 as GitHub's *default setup*: it is a repository setting, there is no workflow
file. `python scripts/github_setup.py` applies it together with the other settings.

- Alerts: the repository's **Security** tab, or
  `gh api "repos/zyndata/ksef-notification/code-scanning/alerts?state=open"`.
- Settings: `gh api repos/zyndata/ksef-notification/code-scanning/default-setup`, or *Settings →
  Advanced Security → CodeQL analysis*.
- The weekly scan pauses when no push or pull request triggered one for 180 days
  ([GitHub's rule](https://docs.github.com/en/code-security/concepts/code-scanning/setup-types))
  and comes back with the next push.
- A false positive is dismissed in the Security tab with a reason, not worked around in the code.

## Git workflow

- Work happens on `main` (sole contributor); throwaway branches only for experiments.
- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`, `ci:`).
- Push at the end of every working session.
- Never commit secrets or invoice data: no KSeF token, access or refresh token, real NIP, real
  company or person name, bank account number, real invoice (XML, number or amounts taken from
  one), or Home Assistant URL. Machine-specific values and secrets go in `.env`.
- A few local working files of the author's tooling are git-ignored on purpose (see
  `.gitignore`); tracked documents never link to them.
