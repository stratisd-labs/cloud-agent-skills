---
name: environments-choose-shape
description:
  Environments for a product, on any cloud. Use when deciding which environments
  a product needs, when setting up environments for a new product, when a team
  grows and asks whether it needs staging or more dev environments, or when
  checking that an existing layout fits the team. For building the layout on a
  cloud, use that cloud's plugin.
---

# Choose a product's environments

Propose the environments a product needs; never create anything. Output the
layout as described in the Output section, in neutral terms, and let the human
or a cloud plugin build it.

Microsoft Learn already covers the baseline, so this skill doesn't restate it:

- [Optimize environment costs][waf-co08]: what development, testing, staging and
  production are for, and how closely preproduction should match production.

This skill adds which environments a team of a given size needs, who deploys
production at each size, and what changes when the team grows. Building the
layout on a cloud is covered by that cloud's plugin.

## Precedence

1. A layout the project already defines wins. Look in its `AGENTS.md`, docs, IaC
   and CI configuration.
2. If none is written down, infer it from the environments the product already
   has, and compare them with the tier below for the team's size. Report a
   mismatch; don't change it.
3. Only for a new product, or when asked to redesign, use the tiers below.

## The input: team size

Count the people who deploy or change the product's infrastructure and code, not
everyone in the organization. If the task doesn't say, ask. Never assume a size
to pick a tier.

Application scale and compliance will change the shape too, but this skill
decides by team size alone for now. Name them as open questions when the task
mentions them, and don't let them move the tier.

## Tiers

| Team | Environments           | Shared scopes   |
| ---- | ---------------------- | --------------- |
| 1    | `dev`, `prod`          | `global`        |
| 2-5  | `dev`, `stg`, `prod`   | `global`        |
| 6-15 | `devNN`, `stg`, `prod` | `dev`, `global` |
| 16+  | Beyond this skill: ask |                 |

`devNN` is `dev01`, `dev02` and so on, one per dev environment.

At every size, production is deployed only by its pipeline, end to end. Nobody
deploys it by hand, not even a single developer: automation is what makes a
deployment repeatable, and a manual step is where it drifts.

What each environment is for:

- **`dev`, `dev01`…**: where people try changes. Cheap and disposable. With one
  dev environment it's `dev`; with several, they're numbered, and `dev` becomes
  what they share.
- **`stg`**: where a release is rehearsed before production, from the same
  definition as production.
- **`prod`**: what users see.
- **Shared scopes**: `global` holds what every environment uses, such as IaC
  state and pipeline identities. `dev` holds what the numbered dev environments
  share.
- **`release`** isn't an environment and holds no resources. It's the definition
  `stg` and `prod` are both built from, such as one IaC module they each call
  with their own values, so staging can't drift from production.

### Why these tiers

- **1 person:** nobody else's change can surprise production, so a staging copy
  rehearses nothing that `dev` doesn't. It only doubles the cost.
- **2 to 5:** a second person's change can now reach production, so staging
  earns its place.
- **6 to 15:** several features are in test at once, and people queue for a
  single dev environment. One dev environment per work stream that tests at the
  same time, at least two, all from one definition. Numbered dev environments
  stay the default. When the IaC is fast and isolated enough, also offer per-PR
  environments; see Per-PR environments below, which picks the option.
- **More than 15, or tens of services:** the shape depends on how the teams and
  services are split, which this skill doesn't model yet. Say so, and ask how
  the teams and services divide before proposing anything.

## Per-PR environments

A per-PR environment is created for one pull request and destroyed with it, so
it can't drift and costs nothing between changes. It sits beside the numbered
dev environments and never replaces `stg` or `prod`. Offer one of three options,
chosen by what limits it, never by a count of services:

- **Full:** a fresh environment can be created in 15 minutes or less, and every
  dependency (data, identity, messaging) can be created or seeded for each PR.
- **Partial:** a full copy is too slow or costly, but services deploy on their
  own, traffic can be routed to a PR's copy by header or by service discovery,
  and test data can be kept apart. Only the services the PR changes are
  deployed; the rest stay in `dev`.
- **None:** services can't deploy on their own, or shared state (data, identity,
  messaging) can't be isolated per PR. Numbered dev environments stay the
  default for 6 to 15 people.

The 15 minutes is the limit a full environment has to meet: past it, people stop
waiting for it and merge without it. Always say which limit ruled the other
options out, so the human can fix that limit, not argue with the option.

For all three:

- **Lifecycle:** created when the PR opens or is marked ready, updated on every
  push, destroyed when it closes or merges. A daily sweep removes what a failed
  destroy left behind: anything per-PR whose PR is closed.
- **What stays shared:** IaC state and pipeline identities in `global`, and the
  services every per-PR environment uses in `dev`, as the numbered environments
  do today.
- **Data:** synthetic, seeded data only, never a copy of production. A partial
  environment that uses `dev`'s shared database never runs migrations on it: a
  change with a migration needs a full environment, or waits for `dev`.
- **Security:** a per-PR environment never gets production secrets or
  identities, and nothing in it connects to real data, because a preview can be
  public.

## Gotchas

- **Don't separate environments by size.** Dev, test and prod as three sizes of
  the same thing rehearse nothing. Each environment has a purpose; `test` isn't
  one of them, because `stg` covers it.
- **Don't add staging for one person.** It's the most common over-build: a solo
  developer pays for an environment nobody else deploys to.
- **Moving from `dev` to `dev01` renames the dev environment.** Cloud resource
  names usually can't change, so the cloud plugin plans it as new resources and
  a data move. Say so when a team crosses from 5 to 6.
- **Never deploy production by hand.** Not for a solo developer, not for an
  urgent fix. The pipeline is the only path, so every deployment is the same.
- **Don't offer a full copy because the product is small on paper.** What
  decides it is how long a fresh environment takes and whether each dependency
  can be created per PR, not the number of services. A small product with a
  database that can't be seeded per PR gets partial or none.
- **Count deployers, not headcount.** A company of fifty with three people on
  the product is a team of 3.

## Output

Give, in order:

1. **Team size** used, and where it came from. If it's missing, stop and ask.
2. **Tier**, and the environments and shared scopes, as a table. Say that
   production is deployed only by its pipeline.
3. **For 6 to 15:** the number of numbered dev environments, from the work
   streams that test at once, and the reason. Offer per-PR environments when the
   Per-PR environments section allows one.
4. **Per-PR option**, when it was offered or asked for: full, partial or none,
   and the limit that picked it. For none, say what blocks it. State the
   lifecycle, the data rule and that the sweep exists.
5. **What changes next:** which tier the team moves to as it grows, and what
   moving costs, such as renaming `dev` to `dev01`.
6. **Next step:** point to the cloud plugin that builds the layout. Don't name
   cloud resources, tiers or commands here.

Flag these as blockers, not notes: no team size, a team of more than 15, and an
existing layout that the project defines and the task would contradict.

Last verified: 2026-12-19

[waf-co08]:
  https://learn.microsoft.com/azure/well-architected/cost-optimization/optimize-environment-costs
