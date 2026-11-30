# keytra-action

Official GitHub Action (`keytra-app/keytra-action@1`) for [Keytra](https://github.com/keytra-app/keytra): push source JSON, pull translations and enforce localization gates in CI/CD. Native Node 24 `fetch`, no external HTTP dependencies, the API key is masked in logs, and every run writes a Job Summary.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fkeytra-app%2Fkeytra-action%2Fmaster%2Fpackage.json&query=%24.version&label=version&color=141416)](https://github.com/keytra-app/keytra-action/releases)
[![Marketplace](https://img.shields.io/badge/marketplace-keytra--i18n--sync-2088FF?logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/keytra-i18n-sync)
[![CI](https://github.com/keytra-app/keytra-action/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/keytra-app/keytra-action/actions/workflows/ci.yml)

## Setup

1. Create a project API key (`ktr_…`) in Keytra (**API & CI/CD** tab). Store it as the repository secret `KEYTRA_API_KEY`.
2. Store your instance's base URL as the repository variable `KEYTRA_URL`. Runners must reach it; use HTTPS.
3. Replace `my-project` below with your project slug.

## Quick usage

### 1. Push source strings on push to `main`

```yaml
name: Keytra push

on:
  push:
    branches: [main]
    paths: ['locales/en.json']
  workflow_dispatch:

permissions:
  contents: read

concurrency: keytra-push

jobs:
  push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: keytra-app/keytra-action@1
        with:
          url: ${{ vars.KEYTRA_URL }}
          api-key: ${{ secrets.KEYTRA_API_KEY }}
          project: my-project
          mode: push
          source-path: locales/en.json
```

For one file per namespace, use `source-path: locales/en/*.json` (and `paths: ['locales/en/*.json']`).

> [!IMPORTANT]
> If `source-path` matches **several files**, each file name without `.json` is its namespace. If it matches **exactly one file**, even through a directory or glob, the `namespace` input applies (`default` if unset).

> [!WARNING]
> `prune: true` deletes keys missing from the pushed file, **including their translations**.

Add `translate: true` to fill new keys right away with the default AI/DeepL provider of your Keytra instance (1.1+). Missing translations beyond 500 per namespace stay missing until the next run.

### 2. Pull translations and open a pull request

Enable **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests** first.

```yaml
name: Keytra pull

on:
  schedule:
    - cron: '0 6 * * 1-5'
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

concurrency: keytra-pull

jobs:
  pull:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - id: keytra
        uses: keytra-app/keytra-action@1
        with:
          url: ${{ vars.KEYTRA_URL }}
          api-key: ${{ secrets.KEYTRA_API_KEY }}
          project: my-project
          mode: pull
          path-template: locales/{locale}.json

      - if: steps.keytra.outputs.has-changes == 'true'
        uses: peter-evans/create-pull-request@v7
        with:
          branch: keytra/translations
          add-paths: locales
          commit-message: 'chore(i18n): update translations'
          title: 'chore(i18n): update translations'
          body: |
            Translations pulled from Keytra.

            Changed files: ${{ steps.keytra.outputs.changed-files }}
```

Remove the `if:` line to also run the step without changes; it then closes an obsolete pull request. Pull requests opened with the default `GITHUB_TOKEN` do not trigger other workflows. Pass a personal access token or GitHub App token as `token` if checks must run on them.

### 3. CI status check

Fails the job if a target locale has missing or outdated translations.

```yaml
name: Keytra status

on:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  status:
    runs-on: ubuntu-latest
    steps:
      - uses: keytra-app/keytra-action@1
        with:
          url: ${{ vars.KEYTRA_URL }}
          api-key: ${{ secrets.KEYTRA_API_KEY }}
          project: my-project
          mode: status
          fail-on-incomplete: true
```

Pull requests from forks have no access to secrets, so this check cannot run there.

## Inputs

| Input                | Modes      | Required | Default                                                                                 | Description                                                                                                                                 |
| -------------------- | ---------- | -------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `url`                | all        | yes      |                                                                                         | Base URL of your Keytra instance. Trailing slashes are trimmed. Redirects are not followed.                                                 |
| `api-key`            | all        | yes      |                                                                                         | Project API key (`ktr_…`). Masked in logs.                                                                                                  |
| `project`            | all        | yes      |                                                                                         | Project slug.                                                                                                                               |
| `mode`               | all        | yes      |                                                                                         | `push`, `pull` or `status`.                                                                                                                 |
| `source-path`        | push       | for push |                                                                                         | JSON file, directory (its direct `*.json` files) or glob. With several matches, each file name (without `.json`) is its namespace.          |
| `namespace`          | push, pull | no       | `default`                                                                               | Namespace for a single-file push, or for pull.                                                                                              |
| `namespaces`         | pull       | no       |                                                                                         | Comma-separated namespaces. Overrides `namespace`. Pulled in one request per locale on Keytra 1.1+.                                         |
| `prune`              | push       | no       | `false`                                                                                 | Remove keys that are no longer in the source file.                                                                                          |
| `translate`          | push       | no       | `false`                                                                                 | Machine-translate keys still missing in a target locale with the instance's default provider (Keytra 1.1+, max. 500 per namespace and run). |
| `locales`            | pull       | no       | all target locales                                                                      | Comma-separated locales, e.g. `de,fr,pl`.                                                                                                   |
| `path-template`      | pull       | no       | `locales/{locale}.json`, or `locales/{locale}/{namespace}.json` with several namespaces | Output path with `{locale}` and `{namespace}`.                                                                                              |
| `format`             | pull       | no       | `nested`                                                                                | `nested` or `flat`.                                                                                                                         |
| `fallback`           | pull       | no       | `source`                                                                                | Value for missing translations: `source` or `empty`.                                                                                        |
| `indent`             | pull       | no       | `2`                                                                                     | JSON indentation in spaces (0-10).                                                                                                          |
| `fail-on-incomplete` | status     | no       | `false`                                                                                 | Fail the step if any target locale has missing or outdated translations.                                                                    |

## Outputs

| Output          | Modes | Description                                                        |
| --------------- | ----- | ------------------------------------------------------------------ |
| `summary-json`  | all   | Compact JSON summary of the run.                                   |
| `changed-files` | pull  | Comma-separated list of created or modified files.                 |
| `has-changes`   | pull  | `'true'` if any file was created or modified, otherwise `'false'`. |

Requests time out after 30 seconds.

## Versioning

Releases use plain SemVer tags without a `v` prefix.

| Reference                        | Behavior                                                                                      |
| -------------------------------- | --------------------------------------------------------------------------------------------- |
| `keytra-app/keytra-action@1`     | Recommended. The major tag moves with every stable `1.x.y` release (minor and patch updates). |
| `keytra-app/keytra-action@1.0.0` | Pinned to this exact release. Pin a commit SHA for fully immutable workflows.                 |

## Development

Requires Node.js 24 and pnpm.

```bash
pnpm install
```

```bash
pnpm typecheck && pnpm test && pnpm build
```

GitHub runs `dist/index.js` straight from the repository, so commit the rebuilt `dist/` with every source change.

---

[Keytra](https://github.com/keytra-app/keytra) · [@keytra/react](https://github.com/keytra-app/keytra-react) · [Discussions](https://github.com/keytra-app/keytra/discussions) · [MIT License](LICENSE)
