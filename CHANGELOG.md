# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2027-01-02

### 1. Changed

- Bumped the pinned [`spreen-bump`](https://github.com/hayat01sh1da/spreen-bump) version 1.0.0 -> 2.0.0 for all three languages. Only its library interface has breaking changes: the commands that this action runs, and the inputs and outputs, are the same.

## [1.1.0] - 2027-01-01

### 1. Changed

- Pull request titles and commit messages for `packages` read `Update pip Library Dependencies`, `Update Gem Dependencies` and `Update npm Package Dependencies`.
- They no longer end with `in <directory>`, which repeated what `title-prefix` says. Use `title-prefix` to tell several projects in one repository apart.

## [1.0.0] - 2027-01-01

The first stable release. The inputs and outputs are the same as in 0.2.0, and breaking changes come with a new major version only.

### 1. Added

- The floating tag `v1` always points at the latest 1.x release.

### 2. Changed

- Bumped the pinned [`spreen-bump`](https://github.com/hayat01sh1da/spreen-bump) version 0.1.1 -> 1.0.0 for Python and Ruby. All three languages now use the same version.
- `README.md` links to the repository of the package and uses `@v1` in the examples.

## [0.2.0] - 2026-12-31

### 1. Added

- `language: nodejs` runs the pinned `spreen-bump` 1.0.0 from [npm](https://www.npmjs.com/package/spreen-bump): `runtime` bumps the version in `.node-version` or `.nvmrc`, and `packages` updates pnpm and the packages of a `package.json`.

Python and Ruby work as before.

## [0.1.0] - 2026-12-31

### 1. Added

- Initial composite action **Runtime and Dependency Bump**: runs the pinned `spreen-bump` 0.1.1, from [PyPI](https://pypi.org/project/spreen-bump/) for Python and from [RubyGems](https://rubygems.org/gems/spreen-bump) for Ruby.
- `language` (`python` / `ruby`) and `command` (`runtime` / `packages`) select the update; `directory`, `skip-toolchain` and `label` mirror the CLI options.
- `pull-request: 'true'` opens or updates a signed pull request, with `token`, `branch`, `title-prefix`, `reviewers` and `assignees` to shape it. By default the changes stay in the working tree.
- Outputs `changed`, `old`, `new`, `body-path`, `pull-request-number` and `pull-request-url`.
