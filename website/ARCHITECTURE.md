# Website architecture and integration plan

Status: **planning instructions, not a production release**. Architecture inspected December 9, 2026. Recheck the live repository and hosting configuration before implementation.

## Decision

Use [The-SpawniverseKB](https://github.com/oxieg3n/The-SpawniverseKB) for project instructions, public-safe editorial sources, research and handoffs. Implement the public website in the existing **private `oxieg3n/poweredby` production repository**, using its existing static HTML, CSS, native JavaScript and Cloudflare Workers Builds pipeline. Do not deploy this knowledge-base repository wholesale.

The requested homepage is **https://oxieg3n.com/TheSpawniverse**, preserving capitalization and the extensionless, no-slash URL. The reading guide's intended canonical destination is **https://oxieg3n.com/TheSpawniverse/reading-guide/**.

These are target URLs. This document does not certify either page as live.

## What was inspected

The December 9 read-only inspection covered the production repository's root documentation, complete file tree, package configuration, Wrangler configuration, redirects, public-asset exclusions, release documentation and build-check metadata. Cloudflare domain and route configuration was also read. No production, repository, DNS or route changes were made during that inspection.

| Observed state | Consequence for this work |
|---|---|
| The production project uses static HTML/CSS/native JavaScript | Extend that stack; a frontend framework migration is unnecessary |
| The `poweredby` Worker serves static assets from the production repository root | Place only deployable public files in the new public subtree |
| Existing Worker-first routes support the blog editor and an existing API | Preserve those routes and their authentication/integration behavior |
| `poweredby.oxieg3n.com` is a production custom domain for `poweredby` | That subdomain already reaches the production site service |
| No Spawniverse route or whole-apex binding to `poweredby` was found | Adding files alone will not establish the requested apex URL |
| The apex already has scoped routes for other projects | Add only the required Spawniverse route; preserve the existing route inventory |
| Current root configuration does not declare the existing custom domain/routes | Reconcile live settings before introducing configuration-managed routes |
| The inspected production commit had a successful Workers Builds check | Existing deployment infrastructure is available; new-page delivery is still unverified |
| Public HTTP checks were blocked by an intermediary in the review environment | Do not interpret that result as a public outage or successful page publication |

The private production repository is the evidence source for its implementation details. Do not copy private source, account identifiers, credentials or internal operational records into this public KB.

## File and URL layout

Recommended public production files:

```text
TheSpawniverse.html
TheSpawniverse/assets/site.css
TheSpawniverse/assets/site.js
TheSpawniverse/assets/[approved-public-images-fonts-icons]
TheSpawniverse/reading-guide/index.html
TheSpawniverse/[future-approved-public-guides]
```

Cloudflare's default HTML handling serves a file such as `TheSpawniverse.html` at `/TheSpawniverse`; directory index files use trailing-slash URLs. Preserve that existing global behavior. Do not also create `TheSpawniverse/index.html`, and do not change the whole site's `assets.html_handling` or `assets.base_path` to accommodate this microsite. See [Cloudflare HTML handling](https://developers.cloudflare.com/workers/static-assets/routing/advanced/html-handling/).

Use `/TheSpawniverse/assets/...` for first-party asset references. Both `/assets/site.css` and a relative `assets/site.css` from the no-slash homepage can resolve outside the new apex route. Fonts, favicons, JavaScript imports, social images, downloads and image URLs need the same review.

If an existing shared public asset is reused, verify its license and either copy the required asset into the prefix or use a deliberate, verified absolute URL. Inspect reused script assumptions, endpoint origins and privacy behavior. Do not add broad apex routes just to fix asset paths.

## Cloudflare route and path boundary

Prepare the scoped route **`oxieg3n.com/TheSpawniverse*`** to the existing `poweredby` service, with a pathname guard and correct missing-page behavior. Cloudflare's route matching includes query strings: a rule for exactly `/TheSpawniverse` misses `/TheSpawniverse?utm_source=...`; a trailing wildcard covers these links. Paths are case-sensitive. See [Cloudflare Workers Routes](https://developers.cloudflare.com/workers/configuration/routing/routes/).

The wildcard also matches unwanted suffixes, so routing alone is insufficient. The intended pathname set is:

- `/TheSpawniverse` — canonical homepage.
- `/TheSpawniverse.html` — compatibility alias that resolves to the canonical homepage.
- `/TheSpawniverse/` — slash alias that resolves consistently to the canonical homepage.
- `/TheSpawniverse/...` — valid public pages and assets; unknown paths return an honest 404.

`/TheSpawniverseOther` and similar suffixes must not become extra homepage URLs. Inspect the existing Worker handler before adding a narrow guard. Preserve asset-first behavior where possible; do not switch the entire Worker to Worker-first processing. Cloudflare may send missing assets to the existing handler, so verify that handler's response rather than assuming a 404. See [Worker script routing](https://developers.cloudflare.com/workers/static-assets/routing/worker-script/).

Confirm encoded paths, repeated slashes and queries behave consistently. Test the homepage with real UTM-shaped queries. Canonical metadata excludes tracking queries; useful attribution parameters should survive intended redirects.

Keep the existing custom domain, unrelated apex/subdomain routes, form service, editor endpoints, secrets and Git integration. Do not add a whole-apex catchall or replace the zone configuration. If routes move into Wrangler configuration, first reconcile the current external route/domain state so later deployments preserve it.

## Canonical URLs and the earlier guide proposal

Use these canonical and social URLs:

| Page | Canonical URL |
|---|---|
| Homepage | `https://oxieg3n.com/TheSpawniverse` |
| Reading guide | `https://oxieg3n.com/TheSpawniverse/reading-guide/` |

The earlier `https://poweredby.oxieg3n.com/spawniverse/reading-guide/` address was a proposal, not a verified published destination. After the new guide is public and checked, reserve these old path aliases if needed:

```text
/spawniverse/reading-guide https://oxieg3n.com/TheSpawniverse/reading-guide/ 301
/spawniverse/reading-guide/ https://oxieg3n.com/TheSpawniverse/reading-guide/ 301
```

Test these rules on the old PoweredBy host, which reaches the existing service. An asset redirect rule does not bind an otherwise unserved apex path.

New files may also be accessible on the existing PoweredBy custom domain. Give them the apex canonical. A later hostname-specific redirect must be restricted to Spawniverse pages, preserve queries and avoid redirecting the rest of PoweredBy. Static Assets `_redirects` has limitations on domain-level source rules; consult [Cloudflare redirects](https://developers.cloudflare.com/workers/static-assets/redirects/) before choosing the mechanism.

The existing subdomain sitemap and analytics setup do not automatically apply to the apex. Verify the relevant property and indexing configuration when implementing them; a sitemap or newsletter integration is not required to make the promised reading guide available.

## Source-of-truth contract

| Material | Authoritative home | Responsibility |
|---|---|---|
| Public-safe instructions, approved editorial sources and research | This KB | Assistant maintains; Codex reads |
| Private operating state and account-specific records | Existing private project store identified by `START-HERE.md` | Assistant maintains; do not copy into public KB or website |
| Public HTML/CSS/JavaScript and approved web assets | Existing private `poweredby` production repository | Codex implements and reviews |
| Large source media and final exports | Approved durable media storage | Assistant records stable references/manifests in the appropriate private store |
| Credentials and service secrets | Existing provider secret management | Never committed to either repository |

Record which KB content revision produced each public page and which production commit deployed it. Promote reviewed editorial content into the website; avoid independently maintained guide copies and automatic publication from operational status edits.

The production asset root is broad. Existing asset exclusions cover specific internal paths, not every future operations/content folder. Keep KB instructions and drafts out of the deployment. If implementation adds private build inputs or operations documents to the production repository, explicitly exclude them and verify they cannot be downloaded.

## Release evidence and rollback

Before reporting completion, record the reviewed production commit, KB content revision, preview/screenshots, relevant checks, deployed build/version evidence, exact final URLs and actual post-deployment HTTP/rendered results. Keep account IDs and private deployment details in the private release record; public handoffs may state the outcome and public URLs.

A successful commit or build is not proof that the apex route, assets or guide are public. The guide must contain the material promised by the companion video. See [ACCEPTANCE.md](ACCEPTANCE.md) and [Codex instructions](../instructions/CODEX.md).

Rollback should revert the dedicated website change on current main and restore the prior scoped route state. Preserve later unrelated commits, the existing custom domain, other project routes and the intake service. Do not reset the entire repository or replace DNS to undo this feature.

## Implementation references

- [Build specification](BUILD-SPEC.md)
- [Clock specification](CLOCK-SPEC.md)
- [Content model](CONTENT-MODEL.md)
- [Acceptance criteria](ACCEPTANCE.md)
- [Homepage research](../research/HOMEPAGE-RESEARCH.md)
- [Codex instructions](../instructions/CODEX.md)
- [Assistant instructions](../instructions/ASSISTANT.md)
- [Next phase tasks](../tasks/NEXT-PHASE.md)

The file layout, route strategy and release sequence are project recommendations based on the inspected state. Recheck them against current production configuration before changing it.
