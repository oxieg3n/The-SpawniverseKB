# YouTube Projects — Assistant Task Template and Starter Assignments

Use these instructions with ../AGENTS.md and the latest private project state. This file creates handoffs; it does not dispatch messages, create automations, or schedule uploads.

## Reusable task contract

### Task: [ID — concrete outcome]

**Channel:** [name, canonical ID, URL].

**Objective and priority:** [The viewer/business problem and why resolving it is the next useful step].

**Starting evidence:** [Metric/source, exact reporting dates, observation time, relevant completed work, and remaining uncertainty].

**Hypothesis or decision:** [One question the work can resolve].

**Inputs:** [Exact file links/paths, approved assets, prior decisions, dependency IDs]. Retrieve existing files; do not expect attachments that were not supplied.

**Skills:** [Exact names from the routing table]. Read their instructions and required companions. State whether each is available, instruction-only, or unavailable. Use the specified fallback without pretending the missing skill ran.

**Execution:** [A short ordered sequence that produces the requested outputs].

**Deliverables:** [Named artifacts, exports, links, registers, or applied changes].

**Acceptance:** [Observable completeness and quality requirements]. Separate these from an experiment's desired result.

**Authority and budget:** [Reference existing channel/action authority; maximum approved incremental spend, credits, and time when established]. Reuse existing approval. If no new spend is authorized, prepare with current resources and surface only a concrete additional cost that is necessary.

**Timing:** [Explicit dates, channel timezone, dependencies, and intended review checkpoints]. A planned date is not confirmation that a scheduler exists.

**Measurement:** [Metric definitions, source, baseline/comparable set, observation windows, and limits].

**Next decision:** [What evidence would justify continue, change, stop, or more observation].

**Completion report:** [Outputs with links; actual skill/tool use; actual hours/credits/costs; confirmed publication state and IDs if applicable; evidence; blockers; next action].

## Starter assignment 1 — Reconcile the channel and choose the next three tasks

**Use when:** Beginning a channel's work in this project or returning after a substantial gap. Reuse valid existing profiles and reports.

**Skills:** vidiq-get-started only for an identity/capability gap; vidiq-next-video-planner for a decision using owned analytics; content-strategy for the planning structure.

**Instruction to Assistant:**

> Read the channel's latest directives, approvals, assets, current queue, and performance reports. Confirm the target channel. Produce an updated profile and a concise reconciliation of completed, approved, scheduled, public, and outstanding work. Reuse existing evidence with its actual date. At the next normal account check, capture current Studio Earn counters and relevant format-separated analytics if authorized access is available; otherwise identify that specific missing evidence and continue planning. Select up to three tasks for the next seven days, each with the complete task contract. Preserve the existing publishing experiment, approved creative direction, tools, and spending boundaries. Do not regenerate a completed package to make the project appear newly started.

**Acceptance:** Each task has a real input, output, relevant skill, feasible workload, measurable next decision, and authority reference. Unverified baseline fields remain explicitly unknown. No new recurring schedule is created by this reconciliation.

## Starter assignment 2 — Produce the next outstanding approved video package

**Use when:** A specific concept or pilot has already been selected. Resolve the exact concept and current completion state from the queue first.

**Skills:** vidiq-packaging-studio, humanizer, vidiq-youtube-seo; established narration workflow; FFmpeg/ffprobe and faster-whisper where available; vidiq-publishing only for authorized delivery.

**Instruction to Assistant:**

> Continue the next outstanding approved production from its latest saved state. Complete its factual source register, full script, storyboard, measured narration, and finished export. Prepare the requested companion Short as a complete observation with its own payoff, and preserve the channel's duration and voice requirements. Deliver the applicable thumbnail, title, description, captions, credits, and checked next-watch/resource links. Inspect the complete exports, fix supported defects, and log actual work time and tool usage, including retries. Use existing publication authority and verify delivery when publication is in scope. If a final action falls outside that authority, finish the package and identify only that remaining decision.

**Acceptance:** Playable assets exist; factual claims have locators; duration is measured; audiovisual review is recorded honestly; metadata matches the video; actual costs are distinguished from estimates. A script alone does not complete a production task.

**Spawniverse application:** Read the current two-pilot directive and later approvals. Its companion target is 30–45 seconds. Keep the approved slow narration and actual timing; do not replace it with a generic rapid-read formula. Reconcile the already approved pilot before assigning remaining work.

## Starter assignment 3 — Test one useful reading/resource route

**Use when:** A video gives viewers a natural reason to consult a guide or product comparison.

**Skills:** copywriting, humanizer; primary publisher/manufacturer sources; current merchant and FTC guidance. Use website-specific skills only if the task includes editing that website.

**Instruction to Assistant:**

> Prepare one public guide and one private revenue-readiness checklist for the selected viewer question. Verify exact editions or products, meaningful differences and overlap, a useful free alternative, and live destination links. In the private checklist, record actual program approval, allowed placements, tracking, and commercial terms. Keep unknowns explicit and use ordinary links until commission-bearing use is ready within existing authority. Propose one measurable experiment connecting the relevant video to the guide. Report visits, outbound actions, orders, reversals, and net commissions only from available evidence. Prepare any new enrollment or contractual decision concretely before asking for it.

**Acceptance:** Public and private information are separate; recommendations are useful without a purchase; product claims and links are checked; disclosures are included where applicable; revenue is not inferred from clicks.

## Starter assignment 4 — Review a completed experiment and write its follow-up

**Use when:** A published video or resource has reached an appropriate observation point.

**Skills:** vidiq-new-upload-review for early triage; vidiq-retention-analysis for a supported retention question; vidiq-comment-insights for audience questions; vidiq-next-video-planner for the next production decision.

**Instruction to Assistant:**

> Review the named experiment at its actual publication age. Preserve exact dates, source metrics, and missing data. Compare with a small, explicitly identified set of similarly aged videos in the same format. Examine the evidence needed to distinguish demand, packaging, opening, structure, and distribution explanations. Record actual production costs and any attributable revenue. Recommend hold, investigate, continue, change, or stop, with the strongest counterevidence. Write one follow-up task with a specific hypothesis. Do not alter an active packaging test or make a metadata change outside the task's authority.

**Acceptance:** Findings distinguish observation from inference; no fabricated historical checkpoint; no unsupported universal CTR or retention threshold; the follow-up is executable and proportionate to the evidence.

## Example requests the owner can use in this project

- “Using our AGENTS.md, generate the next seven days of tasks for The Spawniverse. Start from the latest approved work and preserve the daily experiment.”
- “Compare three possible niches, then give the Assistant a bounded validation task for the strongest candidate. Label revenue assumptions.”
- “Review this completed package against its assignment and write only the remaining work.”
- “Use the latest 28-day evidence to choose the next three videos and one suitable revenue experiment.”
- “Turn this viewer question into a complete production assignment with exact skills, source requirements, outputs, and review criteria.”

Use the owner's chosen horizon and count when supplied. These examples are prompts, not automatic assignments or new approvals.
