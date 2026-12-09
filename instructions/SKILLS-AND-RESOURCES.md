# The Spawniverse — Skills and Resources

Updated: December 9, 2026. Read with [AGENTS.md](../AGENTS.md). This register preserves the previous project skill selection and adds two scoped website workflows. Detailed website provenance and review depth are in [WEBSITE-SKILLS.md](../research/WEBSITE-SKILLS.md).

## Recommended selection

Use the existing vidIQ workflows for YouTube discovery, authorized analytics, packaging, and supported publishing. Use the three selected open-source text workflows: content-strategy, copywriting, and humanizer. Keep yt-audience-insights as a supplied-data fallback. Use the working production stack; FFmpeg/ffprobe and local transcription fill concrete media-processing gaps.

The distinction matters: an agent skill is a package of instructions, a connector exposes service operations, and software such as FFmpeg performs work in an execution environment. Listing any of them in AGENTS.md does not install it, authenticate an account, make it free, or prove that the Assistant can use it. See the [Agent Skills specification](https://agentskills.io/specification).

The earlier project research and the website-skill extension were read-only. Selected source files, relevant companions, and license evidence were inspected; no repository code, installers, publishing operations, or paid generation were executed for that research. Runtime compatibility with the operating Assistant and Codex remains untested. Prior source-digest evidence remains a research record, not an activation receipt or security certification. Pins below identify the reviewed source revision; a moving main branch is not the same reviewed package.

## Task routing and stage ownership

Use a skill because the task needs its workflow. Loading a website skill does not apply its conventions to channel operations, and selecting a channel skill does not make it the website deployment authority. The actual file owners and authorization remain those in AGENTS.md and the current task.

| Stage or task | Lead | Selected workflow | Required result and boundary |
| --- | --- | --- | --- |
| Channel positioning, audience questions, backlog | Planner / Assistant | content-strategy; vidIQ evidence where available | A feasible, source-grounded backlog; ratios and scores remain hypotheses. |
| Script, description, and reading-material drafting | Assistant | copywriting when useful; existing editorial workflow | Factual, original copy with working intended destinations and documented sources. |
| Final prose edit after factual review | Assistant | humanizer | Preserve evidence, uncertainty, and the channel's deliberate dramatic voice. |
| Audience and performance analysis | Assistant | Existing vidIQ workflows; yt-audience-insights supplied-data fallback | State data scope and sampling limits; keep private exports out of the public KB. |
| Media production and delivery | Assistant | Existing working stack, approved narration workflow, FFmpeg/ffprobe when available | Editorial playback and rights evidence as well as technical checks; no new runtime implied. |
| Homepage visual concept and implementation | Codex | frontend-design | Implement the supplied Alley/clock brief in the actual existing stack; provide a real preview. |
| Website responsive, accessibility, and interaction review | Codex | UI/UX Pro Max web quick reference | Inspect the built page; text checklist use is valid without an installed search engine. |
| Public guide factual review and content maintenance | Assistant; Codex handles implementation | copywriting, humanizer; current website contract | Verify the guide's content, then its live URL and navigation. A Markdown draft alone does not establish a live guide. |
| Domain routing, build, preview, deployment | Codex | Existing deployment instructions and relevant official documentation | Verify actual source/deployment state. A skill entrypoint does not grant access or deploy a site. |

The selected skills do not introduce new approvals, spending allowances, cadences, or communications authority. Continue work already authorized by the user. If a specific action is blocked, name the actual blocker and finish independent work.

## 1. Open-source skills selected for task routing

### Content strategy

- Identity: coreyhaines31/marketingskills:content-strategy.
- Pin: 911ac974ec2f6891e99622f6fa4b5233fde86878.
- [Entrypoint](https://github.com/coreyhaines31/marketingskills/blob/911ac974ec2f6891e99622f6fa4b5233fde86878/skills/content-strategy/SKILL.md), version 2.1.8.
- [MIT license](https://github.com/coreyhaines31/marketingskills/blob/911ac974ec2f6891e99622f6fa4b5233fde86878/LICENSE).
- Assignment: channel positioning, provisional pillars, audience questions, and a feasible content backlog with a distribution purpose.
- Inspected companions: [content-distribution.md](https://github.com/coreyhaines31/marketingskills/blob/911ac974ec2f6891e99622f6fa4b5233fde86878/skills/content-strategy/references/content-distribution.md) and [headless-cms.md](https://github.com/coreyhaines31/marketingskills/blob/911ac974ec2f6891e99622f6fa4b5233fde86878/skills/content-strategy/references/headless-cms.md). The CMS branch is optional and its downstream integrations were not audited.
- Adaptation: use the channel profile for business context. Translate customer/product language into the audience and revenue model. Proposed ratios are test ideas, not platform requirements.
- Readiness: selected text workflow inspected; instruction-only adaptation. No executable dependencies are needed for prose planning. No installation or runtime test performed.

### Copywriting

- Identity: coreyhaines31/marketingskills:copywriting.
- Pin: 911ac974ec2f6891e99622f6fa4b5233fde86878.
- [Entrypoint](https://github.com/coreyhaines31/marketingskills/blob/911ac974ec2f6891e99622f6fa4b5233fde86878/skills/copywriting/SKILL.md), version 2.4.1; same pinned MIT license.
- Assignment: public resource pages, buying/reading guides, honest comparisons, and useful calls to action.
- Inspected companions: [ai-tells.md](https://github.com/coreyhaines31/marketingskills/blob/911ac974ec2f6891e99622f6fa4b5233fde86878/skills/copywriting/references/ai-tells.md), [copy-frameworks.md](https://github.com/coreyhaines31/marketingskills/blob/911ac974ec2f6891e99622f6fa4b5233fde86878/skills/copywriting/references/copy-frameworks.md), and [natural-transitions.md](https://github.com/coreyhaines31/marketingskills/blob/911ac974ec2f6891e99622f6fa4b5233fde86878/skills/copywriting/references/natural-transitions.md).
- Adaptation: preserve exact product evidence and the channel's voice. Examples of conversion improvements do not forecast this channel's outcome. Do not fabricate testimonials, personal experience, scarcity, or product use.
- Readiness: selected text companions inspected. Website implementation, CMS publication, and third-party integrations are separate tasks.

### Humanizer

- Identity: blader/humanizer:humanizer.
- Pin: a32f24407364c74c812b43c15926d638bee1e072.
- [Entrypoint](https://github.com/blader/humanizer/blob/a32f24407364c74c812b43c15926d638bee1e072/SKILL.md), version 4.0.0.
- [MIT license](https://github.com/blader/humanizer/blob/a32f24407364c74c812b43c15926d638bee1e072/LICENSE).
- Assignment: an embedded final edit of scripts, descriptions, and public guides after factual review.
- Package scope: entrypoint and license inspected; no required executable companion. This assessment does not activate the repository's optional plugin or scripts.
- Adaptation: supply a channel writing sample; keep evidence and uncertainty intact. Preserve deliberate dramatic delivery. Do not use editing as a claim that AI was absent or that the channel passes monetization review.
- Readiness: text package inspected; not installed.

### YouTube audience insights — optional fallback

- Identity: sergebulaev/youtube-skills:yt-audience-insights.
- Pin: ace74da11c417d112fe787c68d7982f525cf048e.
- [Entrypoint](https://github.com/sergebulaev/youtube-skills/blob/ace74da11c417d112fe787c68d7982f525cf048e/skills/yt-audience-insights/SKILL.md).
- [MIT license](https://github.com/sergebulaev/youtube-skills/blob/ace74da11c417d112fe787c68d7982f525cf048e/LICENSE).
- Assignment: analyze pasted/exported comments when vidIQ is unavailable or supplied data already answers the question.
- Inspected context: [root SKILL.md](https://github.com/sergebulaev/youtube-skills/blob/ace74da11c417d112fe787c68d7982f525cf048e/SKILL.md); [voice-rules.md](https://github.com/sergebulaev/youtube-skills/blob/ace74da11c417d112fe787c68d7982f525cf048e/references/voice-rules.md), [operating-rules.md](https://github.com/sergebulaev/youtube-skills/blob/ace74da11c417d112fe787c68d7982f525cf048e/references/operating-rules.md), [untrusted-content.md](https://github.com/sergebulaev/youtube-skills/blob/ace74da11c417d112fe787c68d7982f525cf048e/references/untrusted-content.md), [source-grounding.md](https://github.com/sergebulaev/youtube-skills/blob/ace74da11c417d112fe787c68d7982f525cf048e/references/source-grounding.md), and [memory.md](https://github.com/sergebulaev/youtube-skills/blob/ace74da11c417d112fe787c68d7982f525cf048e/references/memory.md).
- Excluded from this review: Python client, dependency installation, credential handling, Publora integration, and uploader execution.
- Adaptation: deidentify findings, describe sampling bias, and distinguish repeat commenters from returning viewers. Its general algorithm formula is not a verified account-specific explanation. Use the existing channel voice and authority.
- Readiness: supplied-data text workflow inspected; API/publishing branches not approved by this assessment.

### Frontend design — website stage only

- Identity: `anthropics/skills:frontend-design`.
- Pin: `c82f95bc9d46711013adb11f692bcd915f559ce0`.
- [Entrypoint: skills/frontend-design/SKILL.md](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/SKILL.md). No semantic version is declared; use the commit as the version identifier.
- [Apache-2.0 license](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/LICENSE.txt), from the selected skill's own directory.
- Assignment: Codex's homepage concept, design tokens, composition, implementation, and screenshot critique.
- Inspected closure: entrypoint and license. No mandatory companion text or runtime dependency for the reviewed instruction-only use.
- Adaptation: the user's Alley setting and dark/neon-green direction take precedence over generic warnings about common palettes. Produce an original clock component according to the website brief; do not infer permission to redistribute the reference screenshot or comic artwork. Detect and keep the actual existing stack.
- Readiness: text workflow inspected; not installed or runtime-tested. Fallback is the checked-in website specification and design system. Full evidence is in [WEBSITE-SKILLS.md](../research/WEBSITE-SKILLS.md).

### UI/UX Pro Max — website review stage only

- Identity: `nextlevelbuilder/ui-ux-pro-max-skill:ui-ux-pro-max`.
- Pin: `9ea32acb021f2a8cc1389cc941f9219c75d16e8e`.
- [Entrypoint: .claude/skills/ui-ux-pro-max/SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/.claude/skills/ui-ux-pro-max/SKILL.md). No semantic version is declared in skill frontmatter. The separate installer CLI is `2.5.0`; that is not a skill version claim.
- [MIT license](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/LICENSE).
- Assignment: Codex's responsive, keyboard, accessibility, motion, performance, and interaction review of the actual rendered website.
- Inspected companions: [references/quick-reference.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/.claude/skills/ui-ux-pro-max/references/quick-reference.md) and [references/pro-rules.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/.claude/skills/ui-ux-pro-max/references/pro-rules.md). The latter targets native/mobile apps; use the web quick reference for this site and do not copy native navigation or point/dp units into web requirements.
- Dependencies: text use needs none. The entrypoint describes optional local search as Python 3.x with no external Python dependencies; its executable/import/data closure has not been independently reviewed or run. The optional Node installer has `chalk`, `commander`, `ora`, and `prompts` dependencies; installation is unnecessary for text review. See [pinned package metadata](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/cli/package.json).
- Adaptation: any search must be task-specific and use the detected stack. Read existing design-system files before a persistence operation; never overwrite another owner's work. Treat query results as recommendations, preserve the explicit project brief, and keep private data out of queries.
- Readiness: text references inspected; not installed, executed, or runtime-tested. Use the web text checklist and project acceptance criteria when executable search is unavailable. Do not fabricate a search result or test receipt. Full provenance and fallback are in [WEBSITE-SKILLS.md](../research/WEBSITE-SKILLS.md).

## 2. Existing task skills

The following entrypoints were read from the current skill catalog. Consult their full instructions and mandatory live-surface references when executing. The names below are selectors, not invented API methods.

| Skill | Best use | Important boundary |
| --- | --- | --- |
| vidiq-get-started | Account/channel/capability readiness | Available tools do not prove an authorized channel. |
| vidiq-video-ideas | Original concepts from outlier and audience evidence | Discovery evidence is not a traffic prediction. |
| vidiq-next-video-planner | Rank the channel's next production | Requires appropriate own-channel evidence; unknown rows remain unknown. |
| vidiq-video-breakdown | Study a public competitor video | Public evidence cannot reveal actual private revenue or retention. |
| vidiq-comment-insights | Questions, objections, and audience language | State sampling limits and protect identities. |
| vidiq-packaging-studio | Titles, thumbnail concepts, and requested scripting | Scoring and media generation may consume credits; inspect rendered images. |
| vidiq-youtube-seo | Search-demand research and metadata drafting | Text drafting does not apply metadata changes. |
| vidiq-publishing | Adaptation, supported upload/scheduling, delivery | Reuse standing authority within its scope and verify final state. |
| vidiq-video-metadata | Existing-video changes | Check ownership, snapshot, concurrent state, active tests, and readback. |
| vidiq-new-upload-review | Early performance triage | Compare equivalent publication ages and formats. |
| vidiq-retention-analysis | Diagnose observed retention zones | Untimed transcripts do not establish exact scene timestamps. |
| elevenlabs:text-to-speech | Approved narration | Preserve the approved voice; record actual usage and listen to the result. |

These are available service workflows, not a claim that vidIQ or ElevenLabs is open-source or free. No account balance was queried and no credit-consuming operation was used for this research. Do not carry a historical credit balance into a new task as though it were current.

The existing poweredby-editorial-research, poweredby-seo-drafting, poweredby-voice-audit, and poweredby-social-repurpose skills target the Powered By website/blog workflow. Use their applicable instructions when operating that actual site or its source repository. Do not automatically import its repository-specific publishing requirements into every YouTube task. Likewise, frontend-design and UI/UX Pro Max apply to website design/review, not routine channel publishing.

## 3. Open-source production resources

| Resource and primary source | Use | License/dependency notes | Selection |
| --- | --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) and [ffprobe](https://ffmpeg.org/ffprobe.html) | Assemble, mix, resize, export, inspect streams and duration | [LGPL 2.1+ generally; optional GPL components change the build's license](https://ffmpeg.org/legal.html). Needs a working executable. | Core utility when already available. |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Draft timed captions and narration transcripts | MIT; Python, CTranslate2/PyAV, separately acquired models, optional compatible GPU stack. | Optional local speech-to-text. It does not generate the approved narration voice. |
| [OBS Studio](https://github.com/obsproject/obs-studio) | Original demonstrations and capture | GPL v2 or later; requires a desktop/capture environment. | Optional for capture-based niches. |
| [Google API Python client](https://github.com/googleapis/google-api-python-client) | Implement a needed data-export integration | Apache 2.0, officially supported in maintenance mode; Python and suitable OAuth/API access. | Use only when existing connectors/exports are insufficient. |
| [YouTube Analytics/Reporting docs](https://developers.google.com/youtube/analytics) | Define reports, dimensions, and owner authorization | Official hosted APIs; the service itself is not open-source. | Authoritative integration reference, not a substitute for Earn. |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Permitted retrieval of owned/authorized source media | Unlicense source; bundled executables can have different component licenses. Additional FFmpeg and JavaScript support may be needed. | Conditional acquisition utility. |
| [Shotcut](https://github.com/mltframework/shotcut) | Optional timeline editing or editable handoff | GPLv3, desktop application built on MLT/Qt/FFmpeg. | Alternative editor; no need to replace an approved workflow. |

Software availability does not establish permission to reuse an asset. A technically valid MP4 still needs editorial and audiovisual review. Keep captions as an editable source and check transcription against the approved script.

## 4. Conditional candidates and exclusions

### Remotion: useful for a specific graphics need

Inspected remotion-dev/skills commit 95b307d6c8b2de01548b5c8f8a1e396c18c83bbd, skill version 4.0.549:

- [remotion-create](https://github.com/remotion-dev/skills/blob/95b307d6c8b2de01548b5c8f8a1e396c18c83bbd/skills/remotion-create/SKILL.md): entrypoint and video-layout.md inspected. Remaining sibling-skill dependencies and dynamic scaffolding are unresolved.
- [remotion-captions](https://github.com/remotion-dev/skills/blob/95b307d6c8b2de01548b5c8f8a1e396c18c83bbd/skills/remotion-captions/SKILL.md): entrypoint plus transcribe-captions.md, display-captions.md, and import-srt-captions.md inspected. Models, Elements, and package downloads remain external dependencies.
- [remotion-render](https://github.com/remotion-dev/skills/blob/95b307d6c8b2de01548b5c8f8a1e396c18c83bbd/skills/remotion-render/SKILL.md): entrypoint and licensing skill inspected. Needs a working project/runtime; browser downloads and telemetry are relevant.

The [runtime license](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md) is custom and distinguishes free and company eligibility. The standalone skills repository had no root license file in the inspected tree; do not assume the runtime terms resolve every skill redistribution question. These are linked references with incomplete dependency/license readiness, not bundled or activated defaults.

### TubeLab research: optional, not a new mandatory service

Inspected TubeLabHQ/youtube-research-skills at a8a674681e5297ce700ba9393e11cff451f2768a, including [niche-validator](https://github.com/TubeLabHQ/youtube-research-skills/blob/a8a674681e5297ce700ba9393e11cff451f2768a/skills/niche-validator/SKILL.md), [audit-channel-risk](https://github.com/TubeLabHQ/youtube-research-skills/blob/a8a674681e5297ce700ba9393e11cff451f2768a/skills/audit-channel-risk/SKILL.md), and its MIT license. The workflows need TubeLab MCP, whose service dependency was not connected or audited. Modeled revenue and numerical risk rubrics are heuristics. Use only if a future task establishes a concrete benefit over existing vidIQ access.

### Other findings

- [AgriciDaniel/claude-youtube](https://github.com/AgriciDaniel/claude-youtube), pin 84c3fa6805200632fadb4fe2795ef265511271c7: MIT; entrypoint, script workflow, retention reference, and niche-authority template inspected. Not selected as a default because rigid duration/cadence templates and unsupported quantitative claims could override the channel's tested voice and workload. Complete package closure was not reviewed.
- coreyhaines31/marketingskills: social, at the marketing pin above: inspected entrypoint and selected companions; useful drafting patterns, but stale platform limits and prescriptive routines make it unsuitable as the governing YouTube policy. Not selected. Old collection listings may use renamed leaves such as social-content; use exact current paths.
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills), pin be2a406907dbc61b73e6827ded415c96139d13a2: content-research-writer/SKILL.md inspected. A useful alternative, but the README's licensing statement allows leaf differences and the inspected tree had no applicable license file in that leaf. Not bundled or selected.
- [youtube/api-samples](https://github.com/youtube/api-samples): useful example code. Prefer current API documentation and supported client libraries for new integrations; inspect any selected sample, its license, and its dependencies before reuse.

## 5. Policy and measurement reference shelf

These are official resources, not open-source skill packages. Refresh the applicable page when creating a task that depends on it. Use the current dated policy record for eligibility decisions; avoid copying thresholds into many independent files.

| Decision | Primary reference |
| --- | --- |
| Current advertising eligibility | [YouTube Partner Program overview](https://support.google.com/youtube/answer/72851?hl=en) |
| Earlier fan-funding/Shopping access | [Expanded YPP](https://support.google.com/youtube/answer/13429240?hl=en) |
| Effective-date changes and transition notices | [Announced YPP changes](https://support.google.com/youtube/answer/12843009?hl=en) |
| Originality and reused/inauthentic content | [Channel monetization policies](https://support.google.com/youtube/answer/1311392?hl=en) |
| Advertiser suitability | [Advertiser-friendly guidelines](https://support.google.com/youtube/answer/6162278?hl=en) |
| AI disclosure | [Disclosure requirements](https://support.google.com/youtube/answer/14328491?hl=en) |
| Copyright and use of excerpts | [YouTube fair-use guidance](https://support.google.com/youtube/answer/9783148?hl=en) |
| Metric definitions | [Content performance](https://support.google.com/youtube/answer/12220281?hl=en) |
| Retention interpretation | [Key moments for retention](https://support.google.com/youtube/answer/9314415?hl=en) |
| Packaging experiments | [Title and thumbnail A/B testing](https://support.google.com/youtube/answer/16391400?hl=en) |
| Shorts next-watch destination | [Related Video](https://support.google.com/youtube/answer/14075157?hl=en) |
| Affiliate and sponsorship disclosure | [FTC Disclosures 101](https://www.ftc.gov/business-guidance/resources/disclosures-101-social-media-influencers) |

## 6. Using this selection

Start with the skill already available for the task. Load the selected GitHub text only when it adds value, together with its required companions at the recorded revision. A text-only fallback may use supplied data and current tools; record that mode. Installing executable dependencies or enabling an external service requires its own compatibility and permission assessment within the owner's existing authority.

For an update, compare the proposed revision's entrypoint, companions, licenses, dependencies, and permission behavior with the recorded one. Keep the working version when there is no material benefit. Never run a copied installer or fetch a moving latest dependency merely to inspect a skill. Public popularity and repository stars are not validation.
