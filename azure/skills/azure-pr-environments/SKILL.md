---
name: azure-pr-environments
description:
  Azure per-PR environments. Use when proposing an environment for each pull
  request on Azure, such as a full copy of the backend, a container app revision
  or deployment slot for one change, or a Static Web Apps preview with
  end-to-end tests, when a preview must find its backend, or when cleaning up
  per-PR resources. To choose between full, partial and no per-PR environments,
  use environments-choose-shape. For names, use azure-resource-naming; for tags,
  azure-resource-tagging.
---

# Azure per-PR environments

Propose the per-PR environment; never create, deploy or delete anything. Output
the proposal as described in the Output section and let the human apply it,
following `azure-propose-only`.

Learn already covers the baseline. Read these through the Learn MCP instead of
restating them:

- [Review pull requests in pre-production environments][swa-pr]: how a Static
  Web Apps preview is created and removed with a pull request.
- [Preview environments][swa-preview]: stable previews for branches and named
  environments.
- [Revisions in Azure Container Apps][aca-rev]: revision modes and labels.
- [Set up staging environments in App Service][as-slots]: deployment slots.
- [Azure Functions deployment slots][fn-slots]: slots per hosting plan.

This skill adds how those pieces become one environment per pull request, the
limits that decide whether it fits, and the sweep that keeps leftovers from
costing money. Whether a product gets per-PR environments at all, and whether
they are full or partial, is decided by `environments-choose-shape`.

## Precedence

1. A per-PR setup the user's project already defines wins. Look in its
   `AGENTS.md`, docs, IaC and pipelines.
2. If none is written down, infer it from the pull request workflows and from
   resources already tagged `ephemeral`. Report deviations; don't fix them.
3. Only on a greenfield estate, use the rules below.

## Before anything: the option

The option, full or partial, comes from `environments-choose-shape`. If nobody
has chosen one, stop and ask for that choice; don't pick it here. For "none", no
per-PR environment is built, and the numbered dev environments stay.

Names and tags come from the other two skills, never from here. A per-PR
resource is named and tagged with the environment value `pr<NUMBER>`, and also
carries `ephemeral` and `pullrequest`. In a partial environment only the copies
made for the pull request carry them; whatever they share stays `dev`.

## Full: a copy of the backend per pull request

- **Its own resource group**, created by the same IaC as `dev` and `prod`, with
  the pull request number as its only extra input.
- **Its own state key** in the same state store, so a destroy can never touch
  `dev`'s state. The state store and the pipeline identity live in `global`.
- **Lifecycle:** apply when the pull request opens or is marked ready, apply on
  every push, and when it closes or merges destroy first and delete the state
  key second. If the destroy fails, keep the key until the resource group is
  gone: the sweep deletes it then, see The sweep.
- **Data and secrets:** seeded synthetic data only, never a copy of production,
  and no production secret or identity. The pipeline identity that creates these
  groups needs a role wide enough to create a resource group, so it is its own
  identity with no access to production resources.

## Partial: only what the pull request changes

Only the changed service gets a copy. Everything else is the shared `dev` scope.
Never run a migration on `dev`'s database from a pull request.

### Container Apps

- The app must be in multiple revision mode. Deploy the pull request's image as
  a new revision and give it the label `pr<NUMBER>`. A label gives that revision
  its own URL; the rest of the app keeps serving `dev`.
- A label name takes lowercase letters, digits and dashes, starts with a letter
  and is at most 64 characters, so `pr123` is valid. A label sits on one
  revision at a time, and a revision holds one label.
- Pin traffic to the live revision before the first pull request revision is
  deployed, so a deploy never becomes a cut-over. That order, and the traps
  around labels, are in `azure-blue-green-deploy`; don't restate them.
- **On every push** the pipeline deploys a new revision with the suffix
  `pr<NUMBER>-<SHORT_SHA>` (`--revision-suffix`, the first 7 characters of the
  commit, since a full SHA overruns the revision name limit), moves the label to
  it with `revision label add` (see the trap in `azure-blue-green-deploy`), then
  deactivates the pull request's previous revision. Without that step every push
  leaves an active, unlabelled revision that keeps its replicas running and
  counts towards the revision limit.
- **On close:** remove the label, then deactivate every revision of the pull
  request, found by the `pr<NUMBER>-` suffix, not only the labelled one. A
  revision has no tags, so its label and its suffix are the only markers the
  sweep can match.

### App Service and Functions slots

- One deployment slot per pull request, named `pr<NUMBER>`. The slot has its own
  public host name; restrict access to it.
- **Slots are capped by plan tier, and the cap is the number of open pull
  requests the scheme can hold.** App Service: Basic and below none, Standard 5,
  Premium 20, Isolated 20. Functions: Consumption 2 including production,
  Premium 3 including production, Dedicated 1 to 20, Flex Consumption none, and
  Functions on Container Apps use revisions instead. Count the open pull
  requests against the free slots, and say what happens when they outnumber
  them.
- **When pull requests outnumber slots:** the pipeline must fail the check with
  a message saying no slot is free. It never deletes or reuses a slot of an open
  pull request, and it never falls back to deploying to production's slot. The
  human picks: a bigger tier, fewer concurrent pull requests, or a full
  environment.
- A slot shares its plan's instances with production, and its non-HTTP triggers
  consume what its settings point to. Both traps are in
  `azure-blue-green-deploy`. Give each slot its own sticky settings that point
  at `dev`, never at production.

## Frontend previews: Static Web Apps

- The GitHub Actions workflow creates a preview environment for each pull
  request and deletes it when the pull request closes: the deploy step runs on
  opened, synchronize and reopened, and a separate job runs the same action with
  `action: "close"` on closed. The URL is
  `https://<SUBDOMAIN-PULL_REQUEST_ID>.<AZURE_REGION>.azurestaticapps.net` and
  stays the same for the life of the pull request.
- **End-to-end tests** run in the same workflow, after the deploy step and
  before merge, against that URL. A failing test fails the check.
- **How the preview finds its backend:** the workflow decides at build time and
  passes the base URL as a build input. If the pull request has its own backend,
  a full environment's endpoint or a partial one's label or slot URL, the
  frontend gets that. Otherwise it gets the shared `dev` backend. The backend
  must accept the preview's origin. Never read the URL from a runtime guess, and
  never point a preview at production.
- **Previews are public.** Anyone with the URL can open them, even when the
  GitHub repository is private. Nothing sensitive goes in a preview, and it
  never connects to real data. On the Standard plan, password protection can
  cover the pre-production environments only; it is a light barrier, not a
  reason to connect a preview to real data.
- **The Free plan allows 3 preview environments, Standard 10.** More open pull
  requests than that fail to deploy a preview. Count them and flag it.
- **Only GitHub Actions deployments get a preview per pull request.** With Azure
  Pipelines, use named preview environments set up by hand: names take letters
  and digits, at most 16 characters, and they are stable, not per pull request.
- **Custom domains don't work with previews.**

## The sweep

A destroy that fails, a closed event that never fires, or a deleted branch
leaves per-PR resources billing. Propose a scheduled job, run daily, with these
steps:

1. List every resource and resource group tagged `ephemeral=true`, with its
   `pullrequest` tag, and the labels and revisions with the suffix `pr<NUMBER>-`
   on Container Apps, and the slots named `pr<NUMBER>`, since revisions carry no
   tags.
2. List the open pull requests of the repository in `managedby`.
3. Propose deleting everything whose pull request is not open, resource groups
   first, and deactivating every revision of a closed pull request.
4. Delete the pull request's state key once its resource group is gone, never
   before: without the group's resources the key can no longer be used to
   destroy them.

Make it fail closed: if the pull request list can't be read, or comes back empty
because of an error, it deletes nothing. A resource is only a candidate when its
`environment` tag is `pr<NUMBER>` for the same number as its `pullrequest` tag,
so a mis-tagged shared resource is never swept. Run it in report mode first.

## Gotchas

- **A preview's URL is public, whatever the repository's visibility.** The
  warning belongs in the proposal, not only in the skill.
- **Tags can't mark a revision or a label.** Only resources carry them, so a
  partial Container Apps environment is swept by label name.
- **Destroy before deleting the state key.** The other order leaves resources
  nothing can destroy.
- **The slot count includes more than pull requests.** A blue-green slot such as
  `preprod` uses one too. Count the free slots, not the cap.
- **A per-PR environment on a shared database must not run migrations there.** A
  change with a migration needs a full environment, or waits for `dev`.

## Checks before proposing

All read-only. Run the ones that apply:

```bash
# Per-PR resources that exist now, and the pull request each belongs to
az resource list --tag ephemeral=true \
  --query "[].{id: id, env: tags.environment, pr: tags.pullrequest}"
az group list --tag ephemeral=true --query "[].{name: name, pr: tags.pullrequest}"

# Open pull requests of the repository (GitHub CLI)
gh pr list --repo <ORG>/<REPO> --state open --json number --jq '.[].number'

# App Service plan tier, and the slots already on the app
az appservice plan show --resource-group <RG> --name <PLAN> --query sku.tier
az webapp deployment slot list --resource-group <RG> --name <APP> \
  --query "[].name"

# Container app: revision mode, and the labels on each revision
az containerapp show --resource-group <RG> --name <APP> \
  --query properties.configuration.activeRevisionsMode
az containerapp ingress traffic show --resource-group <RG> --name <APP>

# Static Web Apps: the preview environments that exist now
az staticwebapp environment list --resource-group <RG> --name <APP> \
  --query "[].{name: name, status: status}"
```

## Output

For the product, give:

1. The option, full or partial, and where it came from. If it wasn't chosen, say
   so and stop.
2. For each component, the per-PR resources with their names and tags, taken
   from `azure-resource-naming` and `azure-resource-tagging`.
3. The lifecycle as the pipeline steps: what runs on open or ready, on push and
   on close, in order. For Static Web Apps, the workflow with the close job.
4. The limits that apply: open pull requests against free slots, against the
   preview cap, and what happens when they are exceeded.
5. How the preview finds its backend, and what the end-to-end tests run against.
6. The sweep, as a job, with its fail-closed rule.
7. Which checks ran and what they returned, or why a check was skipped.

Flag these as blockers, not notes: no option chosen, more open pull requests
than slots or previews, a per-PR environment that touches production data,
secrets or identities, and a migration planned against a shared database.

Last verified: 2026-12-19

[swa-pr]:
  https://learn.microsoft.com/azure/static-web-apps/review-publish-pull-requests
[swa-preview]:
  https://learn.microsoft.com/azure/static-web-apps/preview-environments
[aca-rev]: https://learn.microsoft.com/azure/container-apps/revisions
[as-slots]: https://learn.microsoft.com/azure/app-service/deploy-staging-slots
[fn-slots]:
  https://learn.microsoft.com/azure/azure-functions/functions-deployment-slots
