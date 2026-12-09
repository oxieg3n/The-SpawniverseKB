# Public website content model

Version: 1.0 · December 9, 2026

## Purpose and boundaries

Give Assistant a small editable source of public editorial content and give Codex an unambiguous rendering contract. Public website records contain only information approved for publication. Keep private operations, account exports, credentials, unpublished release details, internal commentary, and raw evidence outside public website data and outside this public repository.

Use an existing content system if the production site already has an appropriate one. Otherwise use reviewed JSON or an equivalent simple structured file. Do not add a database or CMS for a handful of pages. Content may be rendered into static HTML through the existing workflow; essential text and links must not depend on a runtime fetch succeeding.

## Canonical identity and routes

| Field | Value or rule |
|---|---|
| `name` | `The Spawniverse` |
| `canonicalHome` | `https://oxieg3n.com/TheSpawniverse` |
| `guideUrl` | `https://oxieg3n.com/TheSpawniverse/reading-guide/` |
| `channelUrl` | Assistant verifies the actual public channel URL before promotion |
| `clockTimeZone` | `America/New_York` |
| `clockLabel` | `ALLEY TIME · NEW YORK` |
| `featuredVideoId` | A record identifier present in the approved public videos list |

Example initial container, deliberately without a pretend public video:

```json
{
  "schemaVersion": 1,
  "name": "The Spawniverse",
  "canonicalHome": "https://oxieg3n.com/TheSpawniverse",
  "guideUrl": "https://oxieg3n.com/TheSpawniverse/reading-guide/",
  "channelUrl": null,
  "featuredVideoId": null,
  "videos": [],
  "topics": []
}
```

This is a template, not launch-ready content. Assistant supplies verified records before the featured player is published. Codex must not fill unknown values with a plausible URL, date, runtime, or number.

## Video record

| Field | Type | Rule |
|---|---|---|
| `id` | String | Stable internal slug, unique in this content file |
| `youtubeId` | String | Actual video ID, validated against the verified public URL |
| `title` | String | Actual public title or an explicitly approved accurate display title |
| `summary` | String | Original concise explanation of what the visitor will learn |
| `watchUrl` | HTTPS URL | Verified public YouTube destination or real public watch page |
| `availability` | String | Only `public` records enter the deployed public list |
| `verifiedAt` | ISO timestamp | When public availability and destination were actually checked |
| `publishedAt` | ISO timestamp or null | Actual publication time if known; never file creation time |
| `durationSeconds` | Positive number or null | Verified duration, not a script estimate |
| `thumbnail` | Object or null | Approved public image URL, width, height, and useful alt treatment |
| `topics` | String array | Existing topic IDs only; omit if none |
| `sources` | Array | Public source URLs and useful issue/page references where relevant |
| `displayOrder` | Integer | Editorial ordering when date sorting would be misleading |

Store source details as useful public references, not as private authentication URLs or download tokens. Use real issue/edition references where the content relies on them. A reference field does not certify the underlying claims; Assistant must verify the copy.

### Selection rules

1. Resolve `featuredVideoId` against the approved public list. If missing or invalid, do not generate a playable empty card or substitute an arbitrary unrelated video. Fix the source before launch, or show an approved text link to the verified channel.
2. Do not infer public availability from an exported media file, a planned schedule, an uploaded thumbnail, or a successful upload request.
3. Confirm availability shortly before publication. If an existing item later becomes private, unavailable, or deleted, remove its player and card in the next content update. A graceful fallback link should remain useful in the meantime.
4. Additional cards exclude the featured record. Render at most three initially. An empty section is omitted rather than filled with placeholders.
5. Unknown dates and runtime are omitted. Do not convert unknown to zero or “today.” No audience or revenue metrics are required in this content model.

### Safe rendering

Treat content strings as text. Do not inject unsanitized HTML from a JSON field. Validate link schemes and permitted embed construction; build YouTube iframe URLs from a validated video ID, not arbitrary HTML. Avoid adding new dependencies if standard DOM methods and existing project utilities suffice.

Use descriptive link labels. A poster with its title immediately beside it may use empty image alt text when the enclosing accessible link already names the story, avoiding repetition. If the image conveys useful additional information, supply that information succinctly. Never put licensing notes or SEO keyword lists into alt text.

## Reading guide record

The canonical guide is a public editorial source with one maintained version. Keep the reviewed copy and public references together; promote that version into the site's HTML. Do not maintain two independently edited recommendations with different edition names or links.

Suggested fields:

- `title`, `summary`, `canonicalUrl`, and `updatedAt`, using the actual edit date.
- `intro` and `routes`, with clear reader goals and supported tradeoffs.
- `editions`, each with exact title, format, verified contents or coverage, known limitations, official source, and destination URL.
- `freeStartingPoint`, with a verified official reading destination.
- `sources`, with source title, URL, relevant locator, and checked date.
- `relatedVideoId`, only if it resolves to a verified public video.

Avoid unsupported “best” or “complete” claims. Do not confuse a collected volume with an entire series or assume every similarly named edition contains the same issues. Preserve the distinction between editorial recommendation and publisher-specified chronology.

Default outgoing links are ordinary non-affiliate links. A future affiliate link requires an actual approved arrangement and a clear relevant disclosure. Do not place account enrollment records, payout information, tracking secrets, or private commercial terms in this content source.

## Public assets

Keep only approved deployable files in the site's public asset directory. For each image/font/icon, maintain public-safe attribution or license information when required. Internal evidence of permission may remain in the existing private store; the website only needs the approved asset and any required credit.

Useful public asset fields: `id`, `path`, `kind`, `width`, `height`, `alt`, `creditText`, `creditUrl`, and `licenseUrl` where applicable. A field value alone is not approval. Do not expose signed download links, private source folders, personal contact information, or private reference screenshots in the public manifest.

The original clock uses approved channel initials or a mark. The private reference image is not an approved finished asset. Original environmental art should not contain fake publisher signatures or marks suggesting official endorsement.

## Assistant update procedure

1. Read the actual current public records and page before changing them.
2. Verify each new video or guide destination and its editorial claim. Record only the public-safe result here; keep internal review detail in its authorized private location.
3. Edit the smallest useful set of content fields. Preserve stable identifiers and live links unless the change requires replacing them.
4. Give Codex the reviewed content revision and approved assets. Codex previews the render and checks schema/links and public availability.
5. Promote through the existing website workflow. Confirm the deployed content matches the reviewed revision and the public destination works.
6. Record a public-safe change summary with the content revision and website revision. Do not describe a draft or preview as published.

## Search metadata

Give the homepage and guide distinct titles and descriptions and the exact canonical URLs above. Use an approved image with a real public URL for social sharing. Include only real public routes in the appropriate sitemap.

For future individual watch pages, use actual video title, description, publication time, duration, thumbnail, and embed URL when adding supported video structured data. Do not add missing values just to satisfy a validator. A valid schema result does not guarantee a search feature. Follow [Google's video-search guidance](https://developers.google.com/search/docs/appearance/video).
