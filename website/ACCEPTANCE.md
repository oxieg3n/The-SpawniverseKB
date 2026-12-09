# Website acceptance and release evidence

Version: 1.0 · December 9, 2026

## Definition of complete

The home and reading guide are complete when their approved content is readable, their actions work, the visual direction is implemented accessibly, and both canonical public URLs have been verified after the established deployment workflow. A source commit, accepted build, screenshot, or local preview alone does not establish public delivery.

Use a concise result for each category: **passed**, **failed**, or **not verified**, with evidence and the next action for any unresolved result. Do not declare a complete WCAG audit or real-user performance pass based solely on one automated scan.

### Guide-first release scope

A guide-only release may pass the applicable guide content, links, route/assets, accessibility, public-output and deployment checks while homepage-specific checks remain **not yet implemented**. Verify the guide's canonical public URL and rendered content, then tell Assistant it is live. Keep the homepage explicitly incomplete until its own checks pass. Do not let missing optional homepage artwork or the clock delay a fully working guide, and do not call the entire website finished after a partial release.

## 1. Content and identity

- Homepage title, description, channel name, and independent fan-project identity match [BUILD-SPEC.md](BUILD-SPEC.md).
- The featured story resolves to the intended verified public video. If no valid featured record is available, the approved verified-channel text-link fallback from CONTENT-MODEL.md is allowed, with no false play affordance; record this limitation. Additional cards are real, available, and not duplicates of the featured item.
- All runtime, title, issue, edition, and publication information displayed is sourced. Unknown optional fields are omitted.
- No fabricated audience statistics, testimonials, ratings, sponsor relationships, release claims, or commercial availability appear.
- The guide matches the reviewed editorial source, includes the checked free starting option, and uses exact edition/format descriptions.
- Every first-party action and external destination is tested. Forms, subscriptions, shop links, and contact addresses appear only if real and functional.
- Artwork, fonts, thumbnails, and marks have an approved use basis and required public credits. The private screenshot is absent from deployed assets.

## 2. Layout and responsive review

Capture meaningful screenshots at 320, 390, 768, 1280, and 1440 CSS-pixel widths. The aim is to resolve actual layout risk, not to create an excessive screenshot archive.

Check the hero, clock, featured video, reading guide panel, and footer. Confirm no horizontal overflow, overlapping controls, hidden words, clipped digits, unreadable poster labels, or image distortion. Verify long real video titles rather than testing only short placeholders.

Text should sit on readable surfaces. Environment art may crop; content may not. The first actions remain easy to find on mobile. The guide maintains comfortable line length and heading hierarchy. Confirm that the no-slash homepage does not break relative asset paths.

## 3. Keyboard, reading, and motion

- Tab through the page in a sensible order. The skip link works; all actionable elements have visible focus and useful accessible names.
- If a menu exists, its expanded state is accurate, Escape closes it, focus returns to the toggle, and no keyboard trap exists.
- Use semantic landmarks, one H1, and a logical heading order. Native buttons perform actions; links navigate.
- Check the actual text/background combinations against WCAG 2.2 AA: at least 4.5:1 for normal text and 3:1 for large text. Check controls and visible focus separately; a text-contrast score does not establish all interface contrast requirements.
- Buttons and menu controls meet the project design target of 44 by 44 CSS pixels. W3C's 24-pixel minimum criterion has exceptions; do not mislabel 44 pixels as the universal AA minimum.
- Check text at 200% zoom and reflow at a 320 CSS-pixel viewport. Do not disable user scaling.
- Test reduced-motion settings. No autoplay audio, strobe, or uncontrolled moving background is present. Any automatic motion or updating information has appropriate controls.
- Review meaningful alt text and decorative-image treatment with the actual content. Confirm the clock does not announce every minute through a live region.

References: [Contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [Target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html), [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html).

## 4. Clock behavior

Follow [CLOCK-SPEC.md](CLOCK-SPEC.md). Verify:

- Actual New York time and clear 24-hour labeling.
- Midnight formatting, minute rollover, and appropriate winter/summer offsets.
- Controlled dates around a daylight-saving transition without changing the user's system clock.
- Pause freezes the digits and labels the display paused; resume immediately catches up to actual time.
- Hidden-tab return refreshes correctly; there is no backlog animation or accumulating timer.
- No-JavaScript and formatting-error states are honest and do not break other page functions.
- Decorative separators and digit cells have a coherent accessible `HH:MM` reading.
- Reduced motion, keyboard focus, 320px fit, and stable reserved dimensions.

Use a small deterministic component check for time/state behavior and a browser check for presentation. Do not add a broad test suite merely to mirror every CSS rule.

## 5. Video and loading

The page loads a lightweight poster first. The iframe is created after an intentional play action. Confirm the actual player has an accessible title, valid supported parameters, and dimensions meeting [YouTube's requirements](https://developers.google.com/youtube/player_parameters). Where the smallest layout cannot accommodate the player, keep a clear direct watch link.

The player area reserves its space before loading. There is no full-resolution autoplay background video, unexpected sound, broken play affordance, or promise to hide branding using obsolete parameters. Verify the direct YouTube fallback and no-JavaScript path.

When using the approved channel-link-only fallback, mark iframe-specific checks not applicable, verify the actual channel link, and leave no empty poster or pretend player.

Optimize first-load imagery and fonts. Suggested implementation targets: new page-specific JavaScript around 25KB gzip or less, excluding the player loaded on demand, and initial image transfers around 500KB or less where visual quality permits. These are project targets, not external requirements; document material exceptions rather than hiding them.

Run a mobile-oriented lab performance check with the tool/version and test conditions recorded. The good Core Web Vitals thresholds are LCP ≤2.5 seconds, INP ≤200 milliseconds, and CLS ≤0.1 at the 75th percentile. Report field measurements as unavailable until real-user data exists. A lab score does not prove field INP or a site-wide pass. Reference: [web.dev Web Vitals](https://web.dev/articles/vitals).

## 6. URLs, assets, and existing-site compatibility

Check actual HTTP behavior and rendered pages, not only source-file existence:

| Request | Expected result |
|---|---|
| `https://oxieg3n.com/TheSpawniverse` | Correct home and exact canonical URL |
| Home with `?utm_source=youtube&utm_medium=video` | Same correct content; intended attribution parameters survive redirects |
| Homepage slash and `.html` variants | Consistent normalization without loops or duplicate preferred URLs |
| `/TheSpawniverse/reading-guide/` | Correct guide and trailing-slash canonical |
| Guide without trailing slash | Consistent redirect or equivalent verified normalization |
| `/TheSpawniverse/assets/...` | Intended files load at their real paths |
| `/TheSpawniverse/nonexistent` | Honest missing-page behavior |
| `/TheSpawniverseOther` | Does not incorrectly render the homepage |

If old guide aliases are configured, verify them on their actual original host and confirm they arrive at the intended canonical guide. Do not claim an alias works because a redirect line was added. Confirm there are no missing images/fonts, console errors, mixed-content requests, or root-relative asset mistakes.

Run focused smoke checks on existing neighboring site routes identified by the deployment handoff. Preserve their behavior. Do not exercise live contact submissions or other external communications solely to test this page.

## 7. Public output and privacy

Inspect the files that the hosting workflow will expose. Website output contains only intended public HTML, styles, scripts, approved images/fonts, and public content. No account exports, private release records, credentials, internal task notes, reference screenshots, private source URLs, or signed download links should be reachable.

Use the site's existing privacy and consent behavior for any embedded services or analytics. Do not add a new tracker just to populate a dashboard. If approved measurement exists, collect only necessary events such as guide opens, video opens, and channel-link clicks. A click is not proof of a counted YouTube view, a subscription, a sale, or revenue.

## 8. Search and sharing

- Distinct accurate homepage and guide titles/descriptions, exact canonical URLs, and working social-preview image.
- Public links are crawlable and meaningful. Include only live public routes in the appropriate sitemap/indexing workflow for the apex host.
- Preview/staging destinations are not accidentally treated as production canonicals or included in the production sitemap.
- Any structured data reflects visible real content and validates without fabricated values.
- Future watch pages make the video their main purpose and include useful original context. The homepage is not described as a guaranteed video-search landing page.

Reference: [Google Search Central video guidance](https://developers.google.com/search/docs/appearance/video).

## 9. Release report

Provide a compact report containing:

1. What changed and the exact reviewed content and website revisions.
2. Preview link and representative mobile/desktop screenshots.
3. Verification results, including unverified items and their practical effect.
4. Build/deployment evidence from the existing workflow.
5. Actual public home and guide URLs with their observed post-deploy state.
6. Any narrowly scoped remaining routing or content work.
7. The established rollback procedure for this change, preserving unrelated newer work.

Keep public reports free of private account or commercial records. Complete the already authorized work and follow the current approval scope; this checklist does not create a new permission requirement.
