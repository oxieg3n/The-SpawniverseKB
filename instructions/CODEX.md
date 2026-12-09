# Codex instructions: build The Spawniverse website

## Objective and current scope

Build the company's/channel's homepage at **https://oxieg3n.com/TheSpawniverse**, with a working reading guide at **https://oxieg3n.com/TheSpawniverse/reading-guide/**. Follow the approved Alley-themed design and original clock implementation defined in this KB.

This file is a handoff for the implementation phase. The instruction-and-backup turn that created it did **not** publish pages or change production hosting. Target URLs and proposed routes must not be reported as completed work.

The owner has requested this website. Use the existing authorization when it covers implementation and publication; do not request duplicate permission for already authorized work. Prepare and review the concrete build before any release. If a new action genuinely exceeds the authorization, explain the exact unresolved decision and its source instead of asking a generic confirmation question.

## Read before editing

1. [START-HERE.md](../START-HERE.md), [AGENTS.md](../AGENTS.md), [HANDOFF.md](../HANDOFF.md) and [next-phase tasks](../tasks/NEXT-PHASE.md).
2. [Architecture](../website/ARCHITECTURE.md), [build specification](../website/BUILD-SPEC.md), [clock specification](../website/CLOCK-SPEC.md), [content model](../website/CONTENT-MODEL.md) and [acceptance criteria](../website/ACCEPTANCE.md).
3. [Assistant instructions](ASSISTANT.md) and any relevant current private state referenced by `START-HERE.md`. Private operating facts are for coordination, not public copy.
4. The **current** production repository's README, AGENTS files if present, package scripts, Wrangler configuration, redirect rules, asset exclusions and relevant release instructions. Recheck these even if the KB describes an earlier inspection.

Use a fresh branch or isolated worktree from current production main. Inspect uncommitted changes and preserve them. The December 9 architecture review is evidence about an earlier state, not permission to overwrite newer work.

## Repository responsibilities

- **`oxieg3n/The-SpawniverseKB`:** project instructions, approved public-safe editorial sources, research and handoffs. Keep this public repository free of private analytics, credentials, account/deployment identifiers and private operational records.
- **Existing private `oxieg3n/poweredby`:** production website implementation and its existing Cloudflare Workers Builds pipeline.
- **Existing private project/media stores:** private status, rights details when sensitive, original/final large media and deployment evidence. Follow the locations identified in the project entry instructions.

Do not turn the KB into a second production site or copy its full tree into a public asset directory. Record the KB source revision used to build the guide, and the production revision that renders it.

## Build tasks

### 1. Confirm the integration point

Inspect the current production files and read-only live Cloudflare domain/route state. The December 9 inspection found static assets served from the root of the `poweredby` repository; `poweredby.oxieg3n.com` already points to that Worker, but no Spawniverse apex route existed.

Preserve the root homepage, StyleForge, blog/editor, existing API and form endpoints, unrelated project routes, secrets and Git integration. Do not introduce a framework or hosting migration.

### 2. Implement the public pages

Create the homepage as `TheSpawniverse.html`. Put its CSS, JavaScript, images, icons, fonts and downloads under `TheSpawniverse/assets/`; create the guide as `TheSpawniverse/reading-guide/index.html`.

Do not also create `TheSpawniverse/index.html`. Do not change global HTML-handling or asset-base-path behavior. The homepage must keep the exact no-slash canonical URL; the guide uses its stated trailing-slash canonical.

Use `/TheSpawniverse/assets/...` URLs or explicitly verified absolute URLs. Audit every resource request. Root `/assets/...` requests and naïve relative paths from the no-slash homepage can miss the scoped apex route. Include imported fonts, module dependencies, favicons and social images in this check.

Use semantic HTML, scoped styles and progressive enhancement. Reading content, navigation and video links must remain useful without JavaScript or clock animation. Follow the separate clock specification; do not simply publish the supplied reference screenshot or represent it as a licensed production asset.

### 3. Make the promised guide functional

Use the latest reviewed editorial source from Assistant. Check factual claims, reading-order references, links, spoiler labels and the companion video's promise. Do not invent missing issue references or link targets.

The first guide is a useful, non-affiliate public reading resource. A blank page, homepage section, unavailable download, email gate or “coming soon” message does not satisfy the video CTA. If the source is missing, build the shell and specify the exact missing material to Assistant without falsely marking the guide complete.

Use real verified video/channel links. Do not create simulated mailing-list success, account signup, purchase, donation or contact flows. Implement optional integrations only when the destination and underlying service are ready.

### 4. Prepare the scoped apex route

Prepare **`oxieg3n.com/TheSpawniverse*`** for the existing `poweredby` service. Preserve the current route inventory and custom domain. Do not add an apex catchall.

Pair the prefix route with pathname-boundary and missing-page behavior. The intended paths are `/TheSpawniverse`, its `.html` and slash aliases, and the `/TheSpawniverse/` subtree. `/TheSpawniverseOther` must not render the homepage. Unknown guide/assets paths need honest missing responses.

Inspect the existing Worker handler before inserting a narrow guard. Preserve asset-first behavior; do not set Worker-first execution globally. If route configuration is introduced into Wrangler, reconcile existing externally managed settings so future builds retain all domains and routes.

Verify a UTM-bearing homepage request. Cloudflare route matching includes queries, so an exact homepage route plus a slash-subtree route is insufficient. See [Workers Routes](https://developers.cloudflare.com/workers/configuration/routing/routes/).

### 5. Handle aliases and metadata

Set absolute canonical and social URLs to the apex destinations above. Validate the exact capitalization. Check how `.html`, slash, query, encoded and unknown-path variants behave.

After the new guide is public, add/test the earlier PoweredBy guide aliases described in [ARCHITECTURE.md](../website/ARCHITECTURE.md), when needed. Do not assume an alias rule binds a new hostname/path. Any redirect from the PoweredBy host must be restricted to Spawniverse pages; preserve the rest of that site.

Recheck privacy/consent and endpoint-origin assumptions when reusing existing shared scripts. Treat Search Console, sitemap submission and analytics as explicit integrations; the existing subdomain configuration does not automatically cover the apex.

## Preview and review the exact artifact

Use the repository's pinned tooling and package scripts. Local Wrangler is the appropriate check for Cloudflare routing; a plain static file server does not establish Worker or redirect behavior. Existing check scripts may test older features without exercising Spawniverse, so add only the targeted validation needed for this change.

Produce a preview of the exact candidate commit. Review the actual rendered homepage and guide at mobile and desktop sizes, with keyboard navigation and reduced-motion settings. Capture enough screenshots and behavior evidence to assess the final artifact. Follow [ACCEPTANCE.md](../website/ACCEPTANCE.md) rather than treating a successful build as visual approval.

At minimum verify:

- Homepage, guide and every included asset load at their intended prefix; no accidental root-origin requests or console errors.
- Homepage with `?utm_source=youtube&utm_medium=video&utm_campaign=launch` works and retains useful attribution through redirects.
- Canonical, slash and `.html` variants have no loops or conflicting public copies.
- Unknown `/TheSpawniverse/nonexistent` and `/TheSpawniverseOther` do not return a misleading 200 homepage.
- Reading/navigation content works without the decorative clock, with keyboard input and with reduced motion.
- Link destinations are real and the guide fulfills the video promise.
- Public asset output excludes KB instructions, private source drafts, configuration, credentials and operational files.
- Existing affected pages/endpoints retain their behavior through focused smoke checks. Do not send real test email or contact third parties without existing authorization for that action.

If production inputs are stored in new internal directories, check asset exclusions explicitly. The existing exclusions do not automatically protect every new `ops/` or `content/` path.

## Release and completion evidence

Apply the owner's existing release authority when it covers the reviewed work. Ask only about a concrete action outside that scope or an actual access/approval blocker, naming the source of the restriction. Do not use this file to manufacture another approval cycle.

Deploy through the existing production pipeline and apply the prepared scoped route using the reconciled configuration method. Then verify the exact public URL, query-bearing URL, guide, assets and aliases in live requests and rendered output. A Git commit, green build, preview screenshot or route configuration alone cannot establish the full result.

Record in the appropriate release log:

| Evidence | Required content |
|---|---|
| Source | KB content revision and production commit |
| Review | Exact preview/artifact, screenshots, rights/provenance review and relevant checks |
| Deployment | Successful pipeline result and deployed version evidence; sensitive identifiers stay private |
| Public verification | Exact final URLs, final status/redirect behavior, actual rendered checks and verification time |
| Remaining gaps | Specific unresolved limitation; no implied successful measurement or delivery |
| Rollback | Dedicated commits and prior scoped route state needed to undo this feature |

Tell Assistant the guide is live as soon as its actual canonical URL, content, links, assets and applicable release checks pass. A guide-first release is permitted; record the homepage as incomplete until its own checks pass. Website completion does not replace the pilot's separate final playback and rights checks. Assistant owns those publication gates and starts measurement from confirmed public video timestamps.

## Rollback

Revert the dedicated feature changes on current main, preserving later unrelated work. Restore only the changed Spawniverse route state if required. Do not reset the repository, replace DNS, remove the existing custom domain, roll back unrelated Workers or disturb the intake service.

## Primary technical references

- [Cloudflare HTML handling](https://developers.cloudflare.com/workers/static-assets/routing/advanced/html-handling/)
- [Cloudflare Workers Routes](https://developers.cloudflare.com/workers/configuration/routing/routes/)
- [Cloudflare Static Assets redirects](https://developers.cloudflare.com/workers/static-assets/redirects/)
- [Cloudflare Worker script routing](https://developers.cloudflare.com/workers/static-assets/routing/worker-script/)

The linked platform documents explain routing behavior. The production repository and read-only provider inspection establish this project's actual state. Revalidate both when implementation begins.
