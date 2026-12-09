# The Spawniverse website build specification

Version: 1.0 · December 9, 2026 · Audience: Assistant and Codex

## Outcome

Create an independent fan-media home at **https://oxieg3n.com/TheSpawniverse** and a useful beginner guide at **https://oxieg3n.com/TheSpawniverse/reading-guide/**. A visitor should understand the channel, watch a strong public story, and find a clear reading starting point. The visual identity is an original interpretation of a dark urban alley, with a green clock inspired by the supplied reference.

This is an implementation specification. It does not assert that a page is already live or that its layout will produce a particular conversion or revenue result. See [research](../research/HOMEPAGE-RESEARCH.md) for evidence and limits.

## Read and assign ownership

Assistant owns approved editorial copy, source verification, public video selection, approved assets, and the final content review. Codex owns implementation, working preview, technical verification, and the actual production integration. Read the current repository instructions and deployment handoff before starting.

Use [CLOCK-SPEC.md](CLOCK-SPEC.md), [CONTENT-MODEL.md](CONTENT-MODEL.md), and [ACCEPTANCE.md](ACCEPTANCE.md) as companion contracts. Do not improvise a different clock meaning, publish unverified video cards, or treat a successful build as public delivery.

## Existing stack and file layout

Extend the existing static HTML, CSS, native JavaScript, and Cloudflare workflow. No frontend framework migration, package installation, new paid service, account system, or database is required for this scope. Use installed dependencies and the production repository's established commands. Keep website implementation in the production site repository; this knowledge repository stores its public-safe instructions and approved editorial sources.

Use this public file shape unless the current production instructions provide an equivalent verified convention:

```text
TheSpawniverse.html
TheSpawniverse/
  assets/
    site.css
    site.js
    clock.js
    images/
    fonts/
  reading-guide/
    index.html
```

The extensionless homepage canonical is `/TheSpawniverse`, without a trailing slash. Do not also create `TheSpawniverse/index.html`. The guide uses a directory index and its canonical ends in `/`. Scope all styles to the page and all first-party assets to `/TheSpawniverse/`.

From the no-slash homepage, `assets/site.css` resolves to the wrong directory. Use explicit paths such as `/TheSpawniverse/assets/site.css`. Do not add a broad domain route to compensate for incorrect asset paths. The requested apex URL also needs the existing hosting workflow's scoped route; adding files alone does not establish that URL. Follow the deployment handoff for routing and preserve unrelated site behavior.

## Page structure and exact copy

Use semantic `header`, `nav`, `main`, `section`, and `footer` elements. One H1. Place a visible-on-focus “Skip to content” link before the header. Render essential copy and navigation in HTML so they work without JavaScript.

### 1. Header

Show the approved channel wordmark or a readable text treatment: **THE SPAWNIVERSE**. Navigation labels:

- **Watch** — `#watch`.
- **Start reading** — `/TheSpawniverse/reading-guide/`.
- **About** — `#about`.
- **YouTube** — the verified official channel URL.

Add **Origins** only after it has a useful real destination. A small catalog does not need search, an empty mega-menu, or a page for every character. The mobile menu must be an ordinary accessible menu of links, with a labeled toggle, correct expanded state, Escape handling, and focus return.

### 2. Hero

Use this copy as the initial proposed design text; Assistant must correct any unsupported factual claim before publication:

> **THE SPAWNIVERSE**
>
> # Every origin has a price.
>
> Explore the characters, bargains, and betrayals behind Spawn—with sourced video essays and clear reading guides.
>
> **Watch a story**
>
> **Start reading Spawn**
>
> Independent fan project.

The first action is the filled green primary button and goes to `#watch`. The secondary action links to the live guide. Keep both visible within the first useful mobile screen or immediately below the headline; do not let a huge decorative scene push them far down the page.

Desktop composition: text occupies approximately seven columns and the clock/art composition five columns within a 12-column layout. Let the original alley scene recede behind them. The mobile order is identity, headline, description, actions, clock, then the featured story. The hero does not contain an autoplay background video.

### 3. Featured story (`id="watch"`)

Heading: **Start with a story.**

Show one video that Assistant has verified is publicly available on the channel. Use its real title, an editorial summary of one or two sentences, an approved poster, and its verified runtime when available. The poster button label is **Play: [actual video title]**. Include **Watch on YouTube** as a direct fallback link.

The featured card must come from the approved content record. Omit unavailable metadata rather than guessing. Never invent ratings, view counts, subscriber counts, release dates, endorsements, or testimonials. Do not render an unpublished item as playable.

If no valid featured record is available at launch, use the approved verified-channel text-link fallback from CONTENT-MODEL.md. Label it **Explore The Spawniverse on YouTube**, omit the player/poster, and report the limited catalog honestly.

Use an aspect-ratio box and a lightweight clickable poster; load the iframe only after the visitor chooses play. The supported YouTube embedded-player documentation governs parameters and minimum player size. At the narrowest widths, ensure both iframe dimensions meet that minimum or offer the ordinary watch link. See [YouTube documentation](https://developers.google.com/youtube/player_parameters).

### 4. Beginner reading panel

Use this exact initial copy:

> ## New to Spawn? Start here.
>
> Try the first issue, understand the main reading routes, and choose an edition that fits how you read.
>
> **Open the reading guide**

Link to `/TheSpawniverse/reading-guide/`. Integrate the approved guide's actual text and sources. Preserve the free official reading route, exact edition names, format distinctions, relevant limitations, and checked destination links. Do not call a curated recommendation the publisher's official reading order without supporting evidence.

The guide is the readable utility page: an introduction, a compact choice summary, the recommended routes, edition details, direct source links, and a useful next-watch link. Its navigation should include a clear return to The Spawniverse. Do not gate the basic guide behind email signup or an account.

### 5. More from the channel

Heading: **More from the channel.**

Show up to three cards at launch, expanding to six only when enough useful public content exists. Do not duplicate the featured video. If no additional verified public records are available, omit this section. Each card needs a real title, descriptive link, approved thumbnail or text-only treatment, and a short summary. Use topic labels only when they help navigation; do not manufacture separate empty category pages.

### 6. About (`id="about"`)

Suggested copy:

> ## Stories worth tracing back.
>
> The Spawniverse explores the origins, turning points, and reading paths of the Spawn universe. Our aim is to make the stories easier to follow and give every explanation a clear trail back to its sources.
>
> We are an independent fan project. The Spawniverse is not affiliated with or endorsed by the creators or publishers of Spawn.

Assistant must ensure the editorial-practice statement accurately reflects the work. Add a verified business contact or corrections destination only when it exists. Do not invent an email address or ship a form without a working submission destination and confirmation behavior.

### 7. Footer

Include the channel link, reading guide, relevant privacy/disclosure pages already in use, and **A Powered By Oxieg3n project.** Use only actual destinations. The independence statement may also appear here. Do not add blank social icons, fictitious partners, unavailable products, or a shop/membership button without a working approved offering.

## Visual system

### Environment

Create an original alley composition: dark brick, wet asphalt, diagonal fire-escape shadows, pipes, restrained steam, scraps of paper, and reflected green light. Use inked edges or controlled halftone texture for a comic atmosphere. A small deep-red accent may appear in the environment. Concentrate detail around the hero and outer edges; keep content surfaces quiet.

Use original or approved assets with recorded provenance. Do not publish the reference screenshot, use a comic scan as a full-page wallpaper, or introduce a third-party character mark without approval. A simple original CSS/SVG environment is a valid first version if image assets are not ready.

### Tokens

Use these starting values and verify actual rendered contrast; the table is a design proposal, not a completed contrast audit.

```css
.spawniverse {
  --sp-bg: #080b0a;
  --sp-surface: #151b18;
  --sp-surface-raised: #202922;
  --sp-text: #f0f1e8;
  --sp-muted: #b6c0b4;
  --sp-energy: #b6f34a;
  --sp-green-shadow: #43652c;
  --sp-red: #9d2a31;
  --sp-border: #3a493e;
  --sp-content-max: 80rem;
  --sp-reading-max: 70ch;
  --sp-radius: 0.375rem;
}
```

Use near-black text on the green primary button. Use red and deep green primarily as decoration, not small text on charcoal. Body links need a non-color affordance such as an underline. Visible keyboard focus should have a strong outline and sufficient contrast from adjacent colors.

### Type and spacing

Use a licensed condensed display face for short headings and a readable system or licensed self-hosted body face. Record font licenses. Start body copy at `1.125rem` with `line-height: 1.6`. Reading columns should stay near 65–72 characters. Use `clamp(2.25rem, 5vw, 5.5rem)` as a starting hero scale and test actual line breaks.

Use an 8px spacing rhythm, small corner radii, restrained borders, and clear section separation. Avoid filling the page with visually identical cards. Give buttons and mobile menu controls a project target of at least 44 by 44 CSS pixels. Text links in paragraphs retain natural typography and adequate spacing.

### Responsive behavior

- **320–639px:** one column; side padding at least 16px; stacked actions if they would crowd; full-width clock with legible digits; cards stacked.
- **640–959px:** one or two content columns when natural; comfortable margins; reading text remains constrained.
- **960px and above:** asymmetric hero; two or three cards; maximum content width around 1,280px; no unbounded text lines.

Background layers are decorative and may crop freely. Foreground text, controls, clock digits, and video posters may not clip. Use `min-width: 0` on grid children and robust wrapping for long titles and links.

## Build sequence

1. Inspect the current production branch, local changes, existing instructions, assets, routing, and release workflow. Work on an isolated branch and preserve unrelated changes.
2. Have Assistant supply the approved content record and public assets. Verify the guide's canonical destination and each external link. Implement an honest text-only fallback for missing optional artwork.
3. Create the static homepage and guide with working links, readable copy, and semantic structure before adding decorative effects.
4. Add scoped CSS, responsive layouts, original environment, and the clock defined in [CLOCK-SPEC.md](CLOCK-SPEC.md).
5. Add the click-to-load player enhancement and minimal navigation code. Essential links and guide content must remain usable without JavaScript.
6. Set the homepage title to **The Spawniverse | Spawn Origins & Reading Guides**. Suggested description: **Explore Spawn character origins, sourced video essays, and beginner reading guides from The Spawniverse, an independent fan project.** Use unique guide metadata and the exact canonical URLs above.
7. Prepare an original approved social image. Set real Open Graph URLs and image dimensions. Do not add structured data with invented dates, runtime, ratings, or authorship.
8. Follow [ACCEPTANCE.md](ACCEPTANCE.md), provide desktop/mobile previews, and fix substantive failures. Follow the existing deployment handoff for the scoped domain route and release procedure.
9. After deployment, verify the real public page and guide separately. Record exact URLs and observed results. A commit, screenshot, preview, or dry-run build is not proof of a working public destination.

## Later improvements

Add dedicated watch pages only when there is enough original summary, source context, or a useful transcript to justify each page. Add topic indexes when they contain real material. Add an optional newsletter only after its service, consent, content promise, and delivery are working. Commercial links require actual approved arrangements and relevant disclosure; a visually complete homepage does not establish those arrangements.

The initial page must remain useful without these later features.
