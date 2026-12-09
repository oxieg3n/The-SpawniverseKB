# Website skills — pinned review and application

Reviewed: 2026-12-09. Operational routing: [SKILLS-AND-RESOURCES.md](../instructions/SKILLS-AND-RESOURCES.md). Scope: two focused, publicly available skills for the design, implementation, and review of The Spawniverse homepage at `oxieg3n.com/TheSpawniverse`.

## Decision

Use **Anthropic frontend-design** as Codex's visual design workflow. Use **UI/UX Pro Max** as a focused accessibility, responsive-layout, and interaction review reference. These are complementary roles: one produces an intentional editorial design; the other helps find concrete defects.

The reviewed materials are external reference instructions. **Neither skill was installed, and no repository code was executed.** The UI/UX Pro Max executable search engine and its imported code/data have not received a complete execution review. Its text reference checklists can be used immediately. If an existing trusted installation is available to Codex, inspect its provenance and required dependency closure before executing it; otherwise the project specification and text references are the sufficient fallback.

The user's explicit brief controls the result: an original, readable editorial site inspired by Spawn's Alley, with a meaningful clock or counter treatment. Do not replace that brief with a generic SaaS page or discard the specified dark and neon-green visual direction because a skill lists that palette among common defaults. Preserve the actual site's framework and deployment arrangement after inspecting them.

## 1. Anthropic frontend-design

| Field | Reviewed value |
| --- | --- |
| Repository | `anthropics/skills` |
| Exact revision | `c82f95bc9d46711013adb11f692bcd915f559ce0` |
| Revision date | 2026-12-04T17:28:56Z |
| Entrypoint | `skills/frontend-design/SKILL.md` |
| Entrypoint Git blob | `a5333457c414d20d625f307df945842c0952ecc3` |
| Declared skill version | No semantic version declared in the inspected entrypoint; identify this review by commit |
| License | Apache-2.0, from this skill's own `LICENSE.txt` |
| License Git blob | `f433b1a53f5b830a205fd2df78e2b34974656c7b` |
| Mandatory text companions | None beyond the entrypoint and its referenced license in the inspected skill directory |
| Dependencies for reviewed use | No runtime dependency; text instructions only |
| Installed/executed | No / no |

Primary references:

- [Pinned skill entrypoint](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/SKILL.md)
- [Pinned Apache-2.0 license](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/frontend-design/LICENSE.txt)
- [Pinned repository commit](https://github.com/anthropics/skills/commit/c82f95bc9d46711013adb11f692bcd915f559ce0)

### Applicability to this site

The entrypoint asks the builder to derive a visual language from the subject's world, open with something characteristic of that world, make deliberate typography and composition decisions, and critique the finished result with screenshots. This is a strong match for an Alley-inspired publication whose atmosphere must coexist with useful reading and viewing paths.

Use it to produce a compact design plan containing named colors, typography roles, spacing, content measure, page composition, and the meaning of the clock. Then implement the actual page and inspect the result on mobile and desktop. Decorative weathering, green energy, brick, chain-like dividers, and signage should support hierarchy and identity; the article text itself needs a calm, high-contrast reading surface.

Useful guidance includes readable line lengths, few font families, intentional rather than ubiquitous motion, accessible contrast, visible keyboard focus, and reduced-motion support. The skill's concern about formulaic black-and-acid-green pages is a warning against unconsidered defaults. Its explicit rule to follow a supplied visual direction means this project should keep the user's palette and execute it with care.

### Project adaptations

- The subject, desired atmosphere, and target route are already specified. Do not introduce a discovery or approval pause merely because the general skill discusses confirming an unknown subject.
- Use a rendered concept, layout table, or actual preview instead of copying the skill's optional ASCII wireframe method.
- Treat the comic screenshot as a design reference. Do not commit or deploy the screenshot, the Spawn insignia, or copied comic artwork without the asset decision required by this project's rights record. A new CSS/SVG clock housing with text figures can preserve the desired visual idea.
- Do not invent live releases, audience statistics, a release deadline, or a continuously decreasing lore value to give the clock something to display. Use the clock mode explicitly chosen in the website brief and provide a truthful fallback.
- Do not add a new animation or UI dependency just because the examples mention one. Prefer the existing stack and a small original component.

### Fallback

If the upstream skill cannot be read, continue from the checked-in website brief and design tokens. Record that the external workflow was unavailable. Do not imply the skill was installed or used successfully when only its name was known.

## 2. UI/UX Pro Max

| Field | Reviewed value |
| --- | --- |
| Repository | `nextlevelbuilder/ui-ux-pro-max-skill` |
| Exact revision | `9ea32acb021f2a8cc1389cc941f9219c75d16e8e` |
| Revision date | 2026-12-09T01:09:35Z |
| Entrypoint | `.claude/skills/ui-ux-pro-max/SKILL.md` |
| Entrypoint Git blob | `5345c6f08256e0d7ac5a107d4261cc69219f3d6d` |
| Declared skill version | No semantic version in inspected skill frontmatter |
| Related CLI version | `ui-ux-pro-max-cli` version `2.5.0` in `cli/package.json`; this is the installer CLI's version, not a declared version of the skill |
| License | MIT, copyright 2024 Next Level Builder, from the repository root `LICENSE` |
| License Git blob | `1e71cbf26660f31903807d099fe902c098fc7e4c` |
| Required text companions inspected | `references/quick-reference.md` and `references/pro-rules.md` beneath the selected skill directory |
| Quick-reference Git blob | `c9e56cc0c60c311360c58f22256ba18c92e280dd` |
| Pro-rules Git blob | `8e4295f0f0dc514516b2ad6943e343877d394bb2` |
| Installed/executed | No / no |

Primary references:

- [Pinned skill entrypoint](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/.claude/skills/ui-ux-pro-max/SKILL.md)
- [Pinned full quick reference](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/.claude/skills/ui-ux-pro-max/references/quick-reference.md)
- [Pinned professional UI companion](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/.claude/skills/ui-ux-pro-max/references/pro-rules.md)
- [Pinned MIT license](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/LICENSE)
- [Pinned installer package metadata](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/9ea32acb021f2a8cc1389cc941f9219c75d16e8e/cli/package.json)
- [Pinned repository commit](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/commit/9ea32acb021f2a8cc1389cc941f9219c75d16e8e)

### Review depth and dependencies

The entrypoint, both required text companions, the root license, and installer package metadata were inspected. The text references are usable without installing anything. The entrypoint describes its local search as Python 3.x with no external Python dependencies. That description has not been independently verified by reviewing the complete imported script and data closure or running it.

The optional installer is a separate Node CLI with dependencies on `chalk`, `commander`, `ora`, and `prompts`. Installing that CLI is not required to read the reviewed text or build this homepage. Do not run an installer, remote shell pipeline, optional GSAP examples, or arbitrary repository script as an automatic consequence of selecting the skill.

If executable search is later needed, review the pinned script entrypoint and each imported local module, required data files, persistence behavior, and destination paths before running it. Do not equate a reviewed `SKILL.md` with a reviewed executable package. Follow the actual existing development environment's authorization and dependency policy.

### Applicability to this site

Use the web-relevant portions of `quick-reference.md`, particularly accessibility, interaction, performance, responsive layout, type/color, and motion. The `pro-rules.md` companion explicitly scopes most of its checklist to native/mobile applications. Read it as required context, but do not impose native app navigation patterns or point/dp units on a web publication.

The most useful concrete checks for The Spawniverse are:

- Normal reading text has at least 4.5:1 contrast against the actual composed background; decorative green glow cannot substitute for readable text.
- Keyboard users can reach and operate navigation, reading-guide links, watch links, disclosures, and clock controls; focus is visible and not hidden by a sticky header.
- Meaningful images have text alternatives, purely decorative textures are hidden from assistive technology, and icon controls have accessible names.
- The page respects reduced motion and does not depend on flicker, auto-moving fog, parallax, or hover for essential meaning.
- The layout reflows at narrow widths and enlarged text without horizontal overflow or cropped controls.
- Target sizes are assessed in web CSS pixels. The source distinguishes the WCAG 2.2 AA 24×24 CSS-pixel target rule and its exceptions from native iOS/Android touch guidance. The project may choose a more comfortable 44×44 CSS-pixel design target without presenting that as the universal WCAG AA requirement.
- Fonts, media, and the clock reserve dimensions to prevent layout shift. Optimize actual image assets and defer nonessential third-party media.
- The guide remains usable if animation, JavaScript, or a video embed fails. The fallback content and ordinary links remain visible.

These are review prompts, not a substitute for inspecting the actual implementation or checking the current authoritative web standards cited in the main website research.

### Optional search routing

Only run the search utility if the actual installed tool and dependencies are available and reviewed. Use a short query with one dominant intent. For a new design system, a project-specific query such as `horror comics editorial` is more useful than unrelated startup or dashboard terms. Detect the real framework before choosing `--stack`; do not default to a different stack merely because the skill supports it.

For a local defect, use a focused domain query, such as `keyboard focus navigation` for interaction or `reduced motion countdown` for clock behavior. Inspect the returned match before applying it. If it is empty or off-topic, retry once more narrowly and then label the fallback. Do not fabricate a search result, score, design-system recommendation, or test run.

Avoid persistence flags until the target directory and ownership are known. Read an existing design-system master before changing it. Never overwrite another agent's work by blindly using a force flag. Do not put private business data into tool queries or generated public files.

### Fallback

Use the pinned quick-reference text and the project's explicit acceptance criteria. The homepage does not need an installed skill search engine to be built or reviewed. Record `text reference used; executable search not run` in the handoff when that is what occurred.

## License and supply-chain handling

Keep this review and its source links in the KB. They document the selected workflows without silently vendoring or installing them. If upstream files are later copied into a repository, preserve the applicable license and notices and mark modifications. Do not assume unrelated skills in either upstream repository carry the same license as the reviewed skill.

Re-read the pinned entrypoint and required companions at the point of use if they are not present in the agent's context. If updating to another commit, inspect the changes and refresh this record rather than calling the old review applicable to a moving `main` branch.

The reviewed materials provide task advice. They do not change the user's authority, existing permissions, spending decisions, publishing cadence, messaging permission, or the project's acceptance criteria. Do not import unrelated approval gates or planning frameworks from an external skill.

## Application and handoff contract

The planner owns the website brief and acceptance criteria. Assistant owns factual reading material and public copy. Codex owns website implementation and technical verification. Follow the actual path assignments and current decisions in [AGENTS.md](../AGENTS.md); this research does not establish a competing file architecture or deployment source.

Codex should read the current website task, inspect the source/deployment stack, then read the pinned frontend-design entrypoint for the visual planning pass. Use UI/UX Pro Max's web quick reference to review the resulting implementation. Text-reference use does not require the optional search utility or installer. Preserve the designated route and surrounding site's behavior, and make the chosen clock state truthful and accessible.

Return the actual implementation repository and commit, the observed preview or deployment URL, relevant screenshots, and the results of meaningful build/interaction checks. Identify any unverified dependency precisely. A draft or local build is not a live page; a deployment receipt does not prove the guide's links and content work until checked. Record `text reference used; executable search not run` when that is what occurred. Do not report an installed skill, search result, deployment, or received handoff without evidence.

These are website-specific workflows. They do not change channel schedules, spending authority, publishing permissions, or the authority of the user's latest instructions. Existing authorized work should continue without an extra approval loop caused solely by an upstream skill's general advice.
