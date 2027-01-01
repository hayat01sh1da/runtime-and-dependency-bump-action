# Runtime and Dependency Bump

[![CI - Action](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action/workflows/CI%20-%20Action/badge.svg)](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action/actions/workflows/ci--action.yml)
[![Daily README Update](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action/workflows/Daily%20README%20Update/badge.svg)](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action/actions?query=workflow%3A%22Daily%20README%20Update%22)
[![Daily Runtime Update - Action](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action/workflows/Daily%20Runtime%20Update%20-%20Action/badge.svg)](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action/actions?query=workflow%3A%22Daily%20Runtime%20Update%20-%20Action%22)
[![Release - Action](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action/workflows/Release%20-%20Action/badge.svg)](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action/actions?query=workflow%3A%22Release%20-%20Action%22)

Keep the Python, Ruby or Node.js version of a repository, and its pip libraries, gems or npm packages, up to date from a scheduled workflow.  
Each update opens a pull request that explains what changed, with release notes and a dependency graph.  
This action is a thin adapter over `spreen-bump`, published [on PyPI](https://pypi.org/project/spreen-bump/) for Python, [on RubyGems](https://rubygems.org/gems/spreen-bump) for Ruby and [on npm](https://www.npmjs.com/package/spreen-bump) for Node.js.  
Its source code is in the repository [hayat01sh1da/spreen-bump](https://github.com/hayat01sh1da/spreen-bump).

## 1. Usage

Update the pinned Ruby version every day:

```yaml
name: Daily Runtime Update - Ruby

on:
  schedule:
    - cron: "0 15 * * *" # 0:00 JST every day
  workflow_dispatch:

permissions:
  contents: write # required to push the branch
  pull-requests: write # required to open the pull request

jobs:
  update:
    timeout-minutes: 30
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: hayat01sh1da/runtime-and-dependency-bump-action@v1
        with:
          language: ruby
          command: runtime
          pull-request: 'true'
```

To update the packages, use the same workflow under the name `Daily Dependencies Update - Ruby` with `command: packages`.  
Keep the two in separate workflows, so that a new language version and routine package updates are reviewed separately.

|`language` |`command: runtime` |`command: packages` |
|:-|:-|:-|
|`python` |The version in `.python-version`, and every documented copy of it |pip and the libraries of `requirements.txt` / `requirements.lock`, major versions included |
|`ruby` |The version in `.ruby-version`, and every documented copy of it |RubyGems, Bundler and the gems of `Gemfile` / `Gemfile.lock`, within their major versions |
|`nodejs` |The version in `.node-version` or `.nvmrc`, and every documented copy of it |pnpm and the packages of `package.json` / `pnpm-lock.yaml`, within the ranges of `package.json` |

The [spreen-bump README](https://github.com/hayat01sh1da/spreen-bump#3-what-each-command-does) describes both commands in detail.  
Of the package managers for Node.js, only pnpm is supported.

## 2. Requirements

- **Runner**: Linux. The action is tested on `ubuntu-latest`; Python updates need `pipx`, which GitHub's own runners include.
- **`runtime`**: a full version such as `4.1.0` in the version file at the repository root, or in the `python-version` / `ruby-version` / `node-version` input of an `action.yml` there.
- **`packages`**: runs on the version in `<directory>/.python-version`, `<directory>/.ruby-version`, or `<directory>/.node-version` or `.nvmrc`, then on the one at the repository root.  
  Without a version file it uses the Python, Ruby or Node.js already on `PATH`. The gem needs Ruby 3.4 or later, the npm package Node.js 22.18 or later.  
  For Node.js, the action installs the pnpm version pinned as `packageManager` in `package.json`, or the latest one.
  The runner must be able to install the pinned version: newer runner images offer only the latest patch release of each older Ruby series.
- **Native libraries**: install the system packages your gems or pip libraries compile against in an earlier step.

## 3. Inputs

|Input |Default |Description |
|:-|:-|:-|
|`language` |(required) |`python`, `ruby` or `nodejs`. |
|`command` |(required) |`runtime` or `packages`. |
|`directory` |`.` |`packages` only: directory that holds the `requirements.txt`, the `Gemfile` or the `package.json`. |
|`skip-toolchain` |`false` |`packages` only: leave pip, RubyGems and Bundler, or pnpm at their installed versions. |
|`label` |`Python` / `Ruby` / `Node.js` |Ending of the workflow name quoted in the description: `Daily Runtime Update - <label>` or `Daily Dependencies Update - <label>`. |
|`pull-request` |`false` |Open or update a pull request. Otherwise the changes stay in the working tree for your own steps. |
|`token` |`github.token` |Token used to open the pull request. See § 5. |
|`branch` |`bump/<language>-<command>` |Branch to push. For `packages` in a subdirectory, the directory is appended. |
|`title-prefix` |(none) |Text put before the title and the commit message, such as `"[Daily][Ruby] "`. The title does not name the directory, so use this to tell several projects apart. |
|`reviewers` |(none) |Comma-separated usernames to request a review from. |
|`assignees` |(none) |Comma-separated usernames to assign. |

## 4. Outputs

|Output |Description |
|:-|:-|
|`changed` |`'true'` when the run changed files. |
|`old` / `new` |`runtime` only: the version before and after the run. |
|`body-path` |File that holds the pull request description when `changed` is `'true'`. |
|`pull-request-number` / `pull-request-url` |The pull request, empty when none was opened or updated. |

## 5. Token & Permissions

- The built-in `GITHUB_TOKEN` is enough when the job grants `contents: write` and `pull-requests: write`, and **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests** is switched on.
- Pull requests opened with `GITHUB_TOKEN` hold their CI runs until someone with write access approves them. A GitHub App token or a personal access token in `token` avoids that; keep it in a secret.
- Without `pull-request: 'true'`, `contents: read` is enough.
- `packages` installs the newest releases of your dependencies, which can run code of their own during installation. The job's `GITHUB_TOKEN` is available to that step, so grant only the permissions above. A custom `token` is not passed to it.

## 6. Versioning

- `@v1` receives fixes and new features automatically; breaking changes come with a new major version. For a fixed version, pin the exact tag (`@v1.1.0`) or a commit SHA.
- Each action release pins an exact `spreen-bump` version, so existing tags keep their behaviour; package upgrades arrive via new action releases.

## 7. Development

The updates themselves live in [hayat01sh1da/spreen-bump](https://github.com/hayat01sh1da/spreen-bump) — file behaviour issues there, and action-specific issues here.  
`CI - Action` runs the action against an outdated sample repository for every language and both commands.  
Pushing a tag `vX.Y.Z` runs `Release - Action`, which publishes the GitHub Release from `CHANGELOG.md` and moves the floating major tag.

## 8. License

[MIT](./LICENSE.txt)
