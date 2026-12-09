# Homepage research and design decisions

Researched December 9, 2026. Scope: an independent Spawn fan-media home and reading-guide destination. This document contains public references and design reasoning only.

## Main recommendation

The first release should help a visitor do two things: watch a strong public story and choose where to start reading. An original Alley environment and distinctive green clock make the page recognizable; a small number of real content paths makes it usable.

This is a reasoned design proposal. The research does not establish a causal conversion uplift, a revenue forecast, a channel-specific audience preference, or a guaranteed search result. Measure the actual page after launch and adjust from observed behavior.

## Observed examples and transferable patterns

| Public reference | What was observed | Proposed application |
|---|---|---|
| [Critical Role](https://critrole.com/) | Clear routes into named shows and dated programming/editorial content | Make content paths and freshness understandable; use actual published information |
| [Nerdist](https://nerdist.com/) | A prominent lead story, editorial categories, and identifiable article cards | Give one featured story clear priority and use a modest supporting library |

These are observations from retrieved page content, not a rendered visual audit, conversion study, or endorsement of every feature on those sites. Their scale does not justify adding a store, subscription, or many categories to a smaller catalog. Do not imitate their commercial footprint without a real offering and evidence of need.

## Source-backed constraints and design implications

### The Alley theme

Image Comics' official descriptions for [Spawn #11](https://imagecomics.com/comics/releases/spawn-11) and [Spawn #17](https://imagecomics.com/comics/releases/spawn-17) place action in the alley. This supports the broad setting association. It does not grant permission to reproduce comic artwork or establish the exact architecture of every depiction.

The proposed dark brick, wet asphalt, fire-escape shadows, pipes, restrained steam, and green reflected light form an original environmental interpretation. Use licensed or original assets. Keep clear reading surfaces and ordinary navigation within the theme.

### Clock reference

The supplied reference suggests a black chamber, green energy border, circular medallion, and segmented digit treatment. Its source and use rights were not established by this research. It is a private visual reference, not a production asset.

The recommended first-release behavior is actual New York `HH:MM` time with an explicit label. The component therefore has a truthful function and does not imply a canon energy value, release deadline, or monetization progress. Detailed canonical energy-counter mechanics were not verified from a primary prose source; the build instructions do not rely on such claims. See [CLOCK-SPEC.md](../website/CLOCK-SPEC.md).

### Readability and control

W3C's [Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) describes the 4.5:1 normal-text and 3:1 large-text thresholds. Apply them to the real rendered foreground/background combinations, including controls and image overlays where relevant.

W3C's [Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) defines a 24 CSS-pixel minimum criterion with exceptions. The project's 44-pixel button/control target is a usability choice above that floor, not a statement that every link must be a 44-pixel box to meet AA.

W3C's [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) addresses applicable automatic motion and updating information. The clock gets pause/resume, and the initial environment can be static. Respect the user's reduced-motion preference; [MDN's documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion) describes the relevant media feature.

These sources support practical constraints. A design specification or automated score alone is not a complete accessibility conformance assessment.

### Video loading and player behavior

[web.dev's video-loading guidance](https://web.dev/articles/lazy-loading-video) explains media loading and poster approaches and recommends leaving control over autoplay with the visitor. For this site, use a lightweight poster and intentional play action rather than a heavy background video.

[YouTube's embedded-player documentation](https://developers.google.com/youtube/player_parameters) governs supported embed parameters and player sizing. Older examples may contain deprecated controls such as `modestbranding`; do not promise that such parameters hide branding or remove all recommendations. Include a normal YouTube link as a resilient fallback.

### Performance measurement

[web.dev's Web Vitals guidance](https://web.dev/articles/vitals) gives good thresholds of LCP ≤2.5 seconds, INP ≤200 milliseconds, and CLS ≤0.1, assessed at the 75th percentile. Optimize first-load images, reserve media dimensions, keep new script small, and load the player on demand.

Lab tests help detect problems before launch, but they do not establish the site's real-user field distribution. Report tool, conditions, and limits. The project-specific image and JavaScript targets in the acceptance file are implementation choices, not externally mandated thresholds.

### Search and editorial structure

[Google Search Central's video guidance](https://developers.google.com/search/docs/appearance/video) distinguishes dedicated watch pages, where viewing a video is the main purpose, from pages with different purposes. The homepage helps people navigate; later individual watch pages can offer the video with meaningful original explanation, sources, and accurate metadata.

Use descriptive titles, real public URLs, stable approved thumbnails, and source-backed metadata. Do not create thin pages for every keyword or add fabricated fields solely to satisfy structured-data validation. Neither embedding a YouTube video nor adding schema guarantees a search feature.

## Design choices derived from those findings

1. **Two main actions:** “Watch a story” and “Start reading Spawn.” Keep the visitor's immediate choices understandable.
2. **One featured public story:** avoid an undifferentiated grid and avoid presenting unavailable material as watchable.
3. **An open beginner guide:** deliver useful editorial material and a free official starting route before any optional commercial recommendation.
4. **Original Alley art with calm reading panels:** achieve the requested atmosphere while preserving legibility.
5. **A truthful clock:** actual New York time, optional pause, no invented countdown or progress signal.
6. **Progressive enhancement:** static content and navigation first; the clock and video interaction enhance a working page.
7. **Existing stack:** native HTML/CSS/JavaScript is enough for the present scope; avoid an unnecessary migration.
8. **Observed outcomes:** assess working paths and actual actions after launch, without equating a click with a subscriber, counted view, or sale.

These are project recommendations based on the evidence and current scope, not experimentally proven conversion findings.

## Implementation references

- [Build specification](../website/BUILD-SPEC.md): exact copy, hierarchy, file structure, visual tokens, responsive behavior, and sequence.
- [Clock specification](../website/CLOCK-SPEC.md): semantics, code guidance, time-zone behavior, states, and accessibility.
- [Content model](../website/CONTENT-MODEL.md): public editorial fields, validation, and update procedure.
- [Acceptance](../website/ACCEPTANCE.md): concrete checks, performance/search limits, and release evidence.

Additional primary technical reference for implementation: [MDN Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat). Host-specific routing and deployment instructions live in the production integration handoff; this research does not claim those changes have already been made.
