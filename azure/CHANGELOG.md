# Changelog

All notable changes to the `azure` plugin are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). Each release is tagged
`azure--vX.Y.Z`.

## [3.0.0] - Unreleased

### Added

- `azure-pr-environments` skill: per-PR environments on Azure, once
  `environments-choose-shape` has chosen full or partial. A full environment
  gets its own resource group and its own state key, destroyed on close before
  the key is deleted. A partial one is a Container Apps revision labelled
  `pr<NUMBER>`, or an App Service or Functions slot per pull request, with the
  slot limit of each tier and what happens when open pull requests outnumber
  slots. Static Web Apps previews run end-to-end tests against the preview URL,
  say how a preview finds its backend, and warn that preview URLs are public and
  capped at 3 on the Free plan and 10 on Standard. A daily sweep deletes per-PR
  resources whose pull request is closed, and fails closed.
- Environment value `pr<NUMBER>`, such as `pr123`, for the resources of one pull
  request, with the tags `ephemeral=true` and `pullrequest=<NUMBER>` on per-PR
  resources only. In a partial per-PR environment, only the copies made for the
  pull request carry them; shared services stay `dev`. Estate vocabulary, the
  naming length budgets (counted for the longest value, `pr12345`, at seven
  characters) and both skills' Bicep snippets follow.

### Changed

- **BREAKING:** `release` is no longer an environment value. It's the definition
  `stg` and `prod` are both built from, such as the module each calls with its
  own values, and holds no resources, so nothing is named or tagged `release`. A
  project that named resources `...-release-...` under 2.0.x keeps working by
  writing `release` into its own convention (the Precedence rule), but the
  skills no longer propose it. The naming length budgets are recounted without
  the `release` column.

## [2.0.1] - 2026-12-19

### Changed

- `azure-resource-naming` takes the `<type>` abbreviation only from the live CAF
  abbreviation table, fetched with the Learn MCP (`microsoft_docs_fetch`) before
  any name is proposed, for every resource type in the change. It never comes
  from memory or from the skill's examples. The output quotes the table row
  (resource, provider namespace, abbreviation) next to each name, and the checks
  list the read as a step. The gotchas note that abbreviations change: `pgsql`,
  not `psql`, for PostgreSQL flexible server, and `pep`, not `pe`, for private
  endpoint. When reviewing existing names, every prefix that doesn't match the
  current table is reported as a deviation.

## [2.0.0] - 2026-10-25

### Changed

- **BREAKING:** `azure-resource-naming` uses
  `<type>-<app>-<domain>-<env>-<region>[-<##>]` instead of
  `<type>-<workload>-<env>-<region>[-<###>]`. The workload splits into the
  product and the part of it a resource serves, with `shared` for common
  infrastructure. `app`, `domain` and `env` are closed lists written once in
  IaC, and the tags take the same values. A missing domain is a blocker the
  agent asks about, never one it invents.
- **BREAKING:** environments take their values from `dev`, `dev01` to `dev99`,
  `stg`, `prod`, `release` (what `stg` and `prod` share) and `global`. A product
  uses the subset its team size and application scale call for. `dev` is the dev
  environment while there's only one, and what the numbered ones share once they
  exist. `azure-resource-naming` and `azure-resource-tagging` follow this rule.
- **BREAKING:** instance numbers have two digits, from `01`.
- `azure-resource-naming` length budgets are counted for `dev01` and `release`.
- **BREAKING:** `azure-resource-tagging` proposes a new greenfield tag set:
  `environment`, `app`, `domain` and `region`, with the values in the resource's
  name; `businessunit`; `opsteam`, never on resource groups; `owner`;
  `managedby`, the repository whose IaC manages the resource; and `webdomain`,
  only on resources that answer on a custom hostname. Every tag but `owner`,
  `managedby`, `webdomain` and `vmuser` has a closed value list in IaC, built
  from the same variables as the name.
- `reference/conventions/vocabulary.md` holds the environment set, region codes
  and closed value lists that names and tags share. `azure-resource-naming` and
  `azure-resource-tagging` both point to it.
- **BREAKING:** tag keys are lowercase letters with no separator, so `vm-user`
  is now `vmuser`. An estate already tagged `vm-user` keeps it: a tag set the
  project defines wins.

### Removed

- **BREAKING:** `test` from the environment set; `stg` covers it.
- **BREAKING:** the `businessname` tag, since the name, `app` and `domain`
  already say what a resource is, and `solutionname`, replaced by `managedby`.
- **BREAKING:** the `team` tag, replaced by `opsteam`.

To keep the 1.x naming convention or tag set, write it into your project's
`AGENTS.md`, docs or IaC: both skills follow what the project defines over their
own.

## [1.0.0] - 2026-10-22

### Added

- Plugin manifest (`.claude-plugin/plugin.json`).
- MCP configuration (`.mcp.json`): the Azure MCP server (`@azure/mcp`), pinned
  to an exact stable release and started with `--read-only`, and the Microsoft
  Learn MCP server.
- `azure-propose-only` skill: the read-only rule, the plan format every
  `azure-*` skill shares, commands that look read-only but aren't, and the steps
  that can't be rolled back. When discovery can't run, or the resource group,
  subscription or image is missing, it still gives the plan, with each gap as a
  blocker.
- `PreToolUse` hook (`hooks/`): denies Bash commands that change Azure or print
  secrets, across `az`, `az rest`, `azd`, Terraform and Az PowerShell, and
  points the agent to `azure-propose-only`. It fails closed on commands that
  mention `az` in a form it can't parse. It also denies flags the policy names
  on a read command, such as `az advisor recommendation list --refresh`, which
  regenerates Advisor's recommendations. A guard, not a sandbox.
- `azure-resource-naming` skill: a naming convention on top of the Cloud
  Adoption Framework, region codes, deployment slot naming, and length and
  name-reuse traps.
- `azure-resource-tagging` skill: a required tag set, a `vm-user` tag recording
  the login account on virtual machines, and the traps that break cost reports.
  It never fills in a person's address for `owner` itself.
- `azure-fault-triage` skill: a triage order that rules out the platform and
  recent changes before the app, first checks for App Service, Functions and
  Container Apps, and a propose-only fix with its verification. It covers
  Resource Health in Resource Graph covering VMs only, platform restarts missing
  from the activity log, and the CLI's default query windows.
- Reference files (`reference/`): host ID collisions for Azure Functions, and
  Azure Monitor query windows and workspace GUIDs, shared by
  `azure-resource-naming`, `azure-cost-review` and `azure-fault-triage`.
- `azure-blue-green-deploy` skill: releases through deployment slots, Container
  Apps revisions or two stacks, in a fixed order with the abort command written
  above every slot cut-over and a separate rollback for the window after it. A
  first Container Apps release pins and labels the live revision before
  deploying. Covers settings that swap by default, a sticky list that must be
  written in full, warm-up that treats a 500 as ready, queue triggers running in
  a slot, the `latestRevision` trap, Container Apps labels read as live and
  candidate rather than fixed colors, a warm-up gate that checks dependencies,
  mounted storage in the sticky list, apps in Labels mode left for the human, a
  pin made in IaC when IaC declares the traffic block, Functions swaps that
  aren't zero-downtime, and migrations that make a swap-back impossible.
- `azure-cost-review` skill: a review order from spend to orphans, oversized
  SKUs, non-prod running 24/7, Log Analytics and commitments, with thresholds
  for each finding and a ranked plan priced from actual cost. Covers spend
  pulled with `az consumption` while no `az` command wraps the Cost Management
  Query API, cost jumps compared over closed windows with open data called an
  estimate, Advisor savings priced at retail, metrics read over one hour by
  default, apps stopped on a plan that still bills, NAT gateways on private
  subnets, downgrades that drop a feature or data, and commitments that can't be
  undone.
