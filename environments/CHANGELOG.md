# Changelog

All notable changes to the `environments` plugin are recorded here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/). Each release is tagged
`environments--vX.Y.Z`.

## [1.0.0] - Unreleased

### Added

- Plugin manifest (`.claude-plugin/plugin.json`). The plugin is cross-cloud: no
  MCP server and no hook, since it never reads or changes a cloud.
- `environments-choose-shape` skill: which environments a product needs, chosen
  by team size. A single developer gets `dev`, `prod` and `global`; a team of 2
  to 5 adds `stg`; a team of 6 to 15 gets numbered dev environments, plus `stg`,
  `prod` and the shared scopes `dev` and `global`. `release` is the definition
  `stg` and `prod` share, not a place for resources. Production is deployed only
  by its pipeline, at every size. Larger teams are beyond the skill, and it
  asks.
- Per-PR environments in `environments-choose-shape`, offered as full, partial
  or none and chosen by what limits them, not by a service count. Full needs a
  fresh environment in 15 minutes or less and every dependency created or seeded
  per PR. Partial deploys only the services a PR changes and keeps the rest in
  `dev`. None keeps the numbered dev environments, with the reason. Lifecycle
  (created on open or ready, updated on push, destroyed on close or merge, with
  a daily sweep), what stays shared in `global` and `dev`, synthetic data only
  with no migrations on `dev`'s shared database, and no production secrets or
  identities are stated as rules.
