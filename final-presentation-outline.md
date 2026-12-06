# Technical Credit Background Agent — Final Presentation Outline

Draft for the CS6510 project delivery presentation, 4 December 2026. This is a slide plan, not final slide copy. The talk should emphasize the completed product, how it works, its verification, and what another team can build on. Sprint 1's scheduler and mock foundation get a brief recap only.

**Revision note (5 December):** The [Slidev deck](final-slides.md) incorporates presentation feedback and is now the current version: 18 slides, two F5 demo outline pages (single-file and multi-file), fewer code crops with fuller explanations, and a corrected description of Sprint 1 as a single-file background agent with a mock detector and no imported-file context. The numbered plan below records the earlier draft.

## Delivered scope to state clearly

- **Interactive background analysis:** The background path reuses the existing detector and labeling UI. Java file activity produces passive, current suggestions that the engineer can Preview, Accept, or Dismiss. Real background calls require explicit enablement and remain bounded. The manual command remains available.
- **One-hop import context:** The delivered code adds bounded summaries of direct workspace imports as context for the target file. Dependency-aware caching, rescheduling, and stale-result guards keep suggestions current. The target file remains the only annotation location.
- **Visible provenance:** The inserted TC comment and hint title report whether the result used `single-file`, `multi-file`, or `single-file (no usable imports)` analysis ([PR #31](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/31)).
- **Completed verification:** All 29 cards on the [TechnicalCredit Task Board](https://trello.com/b/5c1ZvcoP/technicalcredit-task-board-sprint-1) are Done. The one-hop end-to-end tests, Extension Host demo record, and capped real-mode run from [PR #32](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/32) are merged. Cite test counts as the recorded results of their respective runs; rerun the final merged commit before claiming one aggregate suite total.

## Suggested slide sequence

The first six slides establish the delivered user workflow. Throughout the talk, **target file** means the Java file receiving a suggestion; **imported dependency** means a workspace file directly imported by that target and used only as context. Slide 7 fixes the component order for the technical walkthrough. Slides 8–16 follow that order; a component may take more than one slide. Each deep-dive slide should show **two or three small crops of actual source** (roughly 4–12 lines each), with one highlighted decision per crop. The paths and methods below are the crop plan, not a request to paste whole files onto slides.

### Product and comprehensive real-detector demo (slides 1–6)

| # | Slide | What to show and say |
| - | - | - |
| 1 | **Title and delivery claim** | “Technical Credit while editing: current, reviewable VS Code suggestions with optional direct-import context.” Name the team and final source commit. |
| 2 | **User problem and value proposition** | In one brief comparison, manual cursor-triggered analysis versus suggestions that arrive during Java editing. The motivation and mock foundation were covered in Sprint 1. |
| 3 | **Delivered capabilities** | Define the two roles once: the **target file** receives suggestions; an **imported dependency** supplies direct-import context. Then show automatic real analysis, passive Preview / Accept / Dismiss, opt-in bounded calls, one-hop context, cache reuse, stale-result protection, and visible `single-file` / `multi-file` mode labels. |
| 4 | **Live demo 1: edit → real suggestion** | In an Extension Development Host with `real` detector enabled, open a clean copy of `src/test/measurement/fixtures/OneA.java`. Show the quiet wait, the actual real-detector run, the status/output, and a passive CodeLens hint. State that findings are model output, not deterministic fixtures. |
| 5 | **Live demo 2: review, Accept, Dismiss** | Click a real hint to Preview; demonstrate Accept and Dismiss with prepared findings / separate clean copies. Point out the mode in the hint and inserted comment. Make a stale edit before another click to show an obsolete hint cannot open. Mention that the original manual command still works, then move on. |
| 6 | **Live demo 3: real one-hop analysis** | Use clean copies of `src/test/measurement/fixtures/onehop/Checkout.java` (target file) and `Cart.java` (imported dependency), the pair used in the recorded real run. Choose “Current file and its direct imports”; show Checkout's `multi-file` result, edit Cart without editing Checkout, show Checkout's old hint hide and a new result arrive. Cart contributes context; findings stay in Checkout. |

### Architecture map (slide 7)

**Slide 7 — Component relationship diagram.** Use the 16:9 vector below as the slide image. It has one left-to-right product flow: **Observe → Schedule → Reuse → Analyze → Review**. The lower green route shows a cache hit bypassing paid analysis; the dependency-change strip shows why the target file is rechecked after an imported dependency changes. The manual path stays a quiet footnote. Components 1–7 are numbered in the exact order used by slides 8–16. Keep the image full width in Slidev rather than relying on Mermaid's automatic layout.

![Slide-ready Technical Credit architecture](final-architecture.svg)

### Technical deep dive in diagram order (slides 8–16)

**Slide 8 — 1. Event capture and fan-out.** Show that open, activation, meaningful edit, save, close, and startup events become one snapshot contract. A save with unchanged text is an observation, not another paid call. The monitor forwards to the scheduler and index; it does not run analysis.

- Code crop 1: [`startFileEventMonitor`](../TechnicalCredit/src/background/events/fileEventMonitor.ts), the VS Code listeners.
- Code crop 2: [`FileEventHandler.changed` / `saved`](../TechnicalCredit/src/background/events/fileEvents.ts), especially `contentChangeCount === 0` and forwarding save without deciding analysis.
- Code crop 3: [`fanOutSink([scheduler, importIndex])`](../TechnicalCredit/src/background/backgroundAgent.ts), the two downstream consumers.

**Slide 9 — 2. Import index and bounded context selection.** The index resolves only direct, explicit workspace imports and reports what changed. `selectDependencies` chooses readable candidates from that index, omits unsupported or unresolved imports, and computes the selected fingerprint. Explain the bound: at most **8 imported files**, **1,500 characters per summary**, **6,000 characters total**. An imported dependency provides context; only the target file receives findings.

- Code crop 1: [`WorkspaceIndex.apply` / `reportDependents`](../TechnicalCredit/src/background/imports/workspaceIndex.ts), which reports importers before and after an imported dependency changes, plus changed resolutions.
- Code crop 2: [`selectDependencies`](../TechnicalCredit/src/context/dependencyContext/select.ts), the `resolved` filter, `maxFiles` check, and `analysisFingerprint` return.
- Code crop 3: [`DEFAULT_CONTEXT_LIMITS`](../TechnicalCredit/src/context/dependencyContext/limits.ts), with the three numeric bounds.

**Slide 10 — 3. Scheduler: one file, one active request, latest pending work.** Briefly recap the Sprint 1 state machine, then explain the measured timing decision. The scheduler starts a miss at `max(last meaningful edit + 3 s, last completion + 10 s)`; a cache hit needs no cooldown. The real latency sample measured **8.57–22.54 s per file across four fixtures**. Replays plus a live edit trace supported reducing cooldown from 30 s to 10 s while keeping the 3 s quiet period. On the recorded trace, 10 s returned current results about **11.1–11.6 s** after pauses versus **31.8–34.4 s** for two pauses at 30 s, with the same 24 requests. The team's AI-coding observation is a separate rationale: generated edits often arrive in bursts followed by reading time, making freshness after the burst especially valuable; the study did not independently establish how common that pattern is.

- Code crop 1: [`Scheduler.submit`](../TechnicalCredit/src/background/scheduler/scheduler.ts), same-content suppression and active-versus-pending choice.
- Code crop 2: [`quietDeadline` / `cooldownDeadline` / `eligibleAt`](../TechnicalCredit/src/background/scheduler/scheduler.ts), the `Math.max(...)` rule.
- Code crop 3: [`DEFAULT_QUIET_MS` / `DEFAULT_COOLDOWN_MS`](../TechnicalCredit/src/background/scheduler/scheduler.ts), alongside one small figure from [`ba-15a-latency.md`](../TechnicalCredit/measurements/ba-15a-latency.md).

**Slide 11 — 3. Scheduler: exactly when a dependency change re-analyses the target.** Walk through an imported dependency changing while the target file stays open. The index names affected open target files; under **one-hop scope only**, the scheduler considers one relevant if its current analysis fingerprint differs from its latest work's key. An existing pending target moves its quiet deadline; otherwise, a relevant target becomes pending. At most **4** open target files are scheduled for one change, with the rest marked for a fresh decision on their next report. A running request is not duplicated; cache, quiet period, cooldown, global slots, and live budget still apply. Under current-file scope, for a closed target, an unrelated or unchanged dependency, or an unchanged fingerprint, no new target analysis starts. The suggestion store hides an obsolete one-hop hint immediately, before the replacement finishes.

- Code crop 1: [`WorkspaceIndex.reportDependents`](../TechnicalCredit/src/background/imports/workspaceIndex.ts), only open, affected importers.
- Code crop 2: [`Scheduler.dependenciesChanged`](../TechnicalCredit/src/background/scheduler/scheduler.ts), `currentKey(...) !== latest`, pending handling, `maxFanOut`, and `freshLook`.
- Code crop 3: [`assembleBackground` dependency listener](../TechnicalCredit/src/background/assembly.ts), `suggestions.dependenciesChanged(...)` followed by scope-gated `scheduler.dependenciesChanged(...)`.

**Slide 12 — 4. Persistent cache: resolve the Sprint 1 blocker.** Start with the Sprint 1 failure case: a result for the current revision was cached, then an older in-flight analysis completed late and replaced that entry. Returning to the previously cached revision caused another paid analysis despite a reusable result. The selected fix keeps **four results per workspace/file/detector version**, protects the current and pending identities against a late stale store, and evicts an unprotected least-recently-used entry. For one-hop analysis the identity includes target content and selected dependency snapshots; changing a dependency misses, while returning to its earlier content can hit. This explicitly closes the Sprint 1 stale-result cache decision and avoids needless paid requests.

- Code crop 1: [`CACHE_CAPACITY` and `ResultCache.lookup`](../TechnicalCredit/src/background/cache/resultCache.ts), the four-result scope and pre-call lookup.
- Code crop 2: [`ResultCache.write`](../TechnicalCredit/src/background/cache/resultCache.ts), protected entries and `leastRecentlyUsed(...)` victim selection.
- Code crop 3: [`Scheduler.protectedKeys` / `identityOf`](../TechnicalCredit/src/background/scheduler/scheduler.ts), protection of current/pending hashes and one-hop fingerprints.

**Slide 13 — 5. Live gate and 24-hour budgets.** Explain each limit with its unit. Real background analysis is **off by default** and explicitly enabled per workspace. Across all extension windows on one machine, a rolling **24-hour** ledger allows at most **400 paid analysis attempts** (a job that sends its first request) and separately **3,200 Claude requests** (individual API calls). A cache hit or pre-request skip uses neither. Admission atomically reserves worst-case room before a job starts; a missing key, exhausted budget, rate limit, or unreadable ledger closes or pauses calls. Distinguish this production ledger from a separately approved demo-run budget.

- Code crop 1: [`enableLiveAnalysis` / `disableLiveAnalysis`](../TechnicalCredit/src/background/backgroundAgent.ts), the explicit user command and immediate gate change.
- Code crop 2: [`DEFAULT_ATTEMPT_LIMIT` / `DEFAULT_REQUEST_LIMIT` / `USAGE_WINDOW_MS`](../TechnicalCredit/src/background/live/quotaLedger.ts), with units annotated on the slide.
- Code crop 3: [`LiveController.begin`](../TechnicalCredit/src/background/live/liveController.ts), admission and release if the gate closes while waiting.

**Slide 14 — 5. Per-analysis caps and concurrency.** A **type** means a top-level Java class, interface, or enum selected for detection; it is not a method, import, or one heuristic. A live file with **more than 3 types** is skipped before a request. Each admitted type normally sends **8 heuristic requests**, with possible ADR matching; the budget reserves up to **16 requests per type**, or **48 per 3-type analysis**, then releases unused room. The scheduler runs at most **2 file analyses concurrently**; this does not mean only two heuristic HTTP requests. The **4-importer fan-out** is a separate cap on how many open target files one dependency change can schedule immediately. Use an annotated limits table rather than one crowded number row.

- Code crop 1: [`RealDetector.run`](../TechnicalCredit/src/background/detector/realDetector.ts), `constructs.length > this.maxTypes` → `too-many-types` before calls.
- Code crop 2: [`MAX_LIVE_TYPES` / `MAX_REQUESTS_PER_TYPE` / `RESERVE_PER_ANALYSIS`](../TechnicalCredit/src/background/live/liveController.ts), 3 × 16 = 48.
- Code crop 3: [`DEFAULT_MAX_CONCURRENT` / `DEFAULT_MAX_FAN_OUT`](../TechnicalCredit/src/background/scheduler/scheduler.ts), 2 running analyses versus 4 importers scheduled per change.

**Slide 15 — 6. Real detector and shared detection, briefly.** These are largely reused components, so focus on the integration boundary: Tree-sitter enumerates the file's top-level types without a cursor; the real adapter builds optional dependency context, checks that inputs are still current before the first paid request, then calls the same `detectTechnicalCredit` service as the manual command. Show the code link; avoid repeating the eight TC categories and prompt details from the older project.

- Code crop 1: [`enumerateConstructs`](../TechnicalCredit/src/context/enumerateConstructs.ts), top-level type selection.
- Code crop 2: [`RealDetector.run`](../TechnicalCredit/src/background/detector/realDetector.ts), `guard.current()` / `inputs-changed` and the call to `detectTechnicalCredit(...)`.
- Code crop 3: [`detectTechnicalCredit`](../TechnicalCredit/src/detection/detectTechnicalCredit.ts), shared heuristic calls; mention that the manual command calls the same service.

**Slide 16 — 7. Suggestions and existing labeling UI, briefly.** Fresh and cached results reach one store. It shows a hint only while the target file's content, detector version, scope, and (for one-hop) dependency fingerprint remain current; it checks again on click. The existing preview/Accept/Dismiss interaction is reused. The hint and inserted comment record the analysis mode actually used, including the no-usable-imports fallback.

- Code crop 1: [`SuggestionStore.current` / `forPreview`](../TechnicalCredit/src/background/suggestions/suggestionStore.ts), current-result and click-time checks.
- Code crop 2: [`SuggestionPresenter.preview`](../TechnicalCredit/src/background/suggestions/suggestionPresenter.ts), formatting then the existing `previewAll` handoff.
- Code crop 3: [`modeOfResult`](../TechnicalCredit/src/comment/analysisMode.ts), `multi-file` versus single-file fallback.

### Evidence, reflection, and handoff (slides 17–19)

| # | Slide | What to show and say |
| - | - | - |
| 17 | **Testing and acceptance evidence** | Map claims to offline fake-clock and end-to-end tests, manual-path regression, F5 verification, and separately approved capped real calls. The merged MFTC-24 PR recorded 86 suites / 1,294 tests / 227 snapshots on its branch and a 16-of-16-request real one-hop run; MFTC-25 separately recorded 88 suites / 1,315 tests / 227 snapshots on its branch. Use a new run for a combined final-commit total. |
| 18 | **Team reflection** | **What worked:** once the goal and each Trello card's scope / acceptance criteria were explicit, Spec Kit was effective at assisting implementation and review. **What was difficult:** most cards depended strongly on prior cards, so the two members could not work on many tasks in parallel and repeatedly coordinated sequencing and handoffs. Give one concrete example from scheduler → cache → detector/UI or index → context → cache → stale guard. |
| 19 | **Artifacts, open-source handoff, future projects** | Hand off source, architecture notes, tests/fixtures, measurements, board/PR traceability. The immediate remaining work is updating README and preparing the repository for open-source use: accurate install, configuration, demo, test, limitations, and contribution instructions. For the rubric's follow-up-project question, name possible community extensions such as Java-valid annotations and support for more languages as opportunities, not this team's committed next cards. Close on the developer benefit. |

## Real-detector demo run of show and fallback

1. **Rehearse on the merged commit:** set `technicalcredit.background.detector` to `real`, enable live background analysis explicitly, use a valid credential, and check remaining usage / any separately approved demo budget. Use disposable copies of the fixtures so edits, Accept, and Undo cannot change the repository examples or create accidental cache hits. Disable live analysis after rehearsal or presentation.
2. **Single-file path:** show file event → 3 s quiet wait → real detector → hint → Preview → Accept / Dismiss. Real findings can vary, so check the chosen fixture shortly before class and prepare separate clean copies for the two decisions. Reset after Accept: the current annotation text is a known Java-syntax limitation and may affect later real analysis of that file.
3. **One-hop path:** `Checkout.java` is the target and imports `Cart.java` as a dependency. Edit Cart while Checkout stays open. Show the old Checkout hint hide immediately and a new result arrive after the scheduler's timing rules. The recorded MFTC-24 real run establishes that Cart's context was sent in both steps, but its exact finding text is not a promise for the live demo.
4. **If the live service is slow or unavailable:** play a short recording of a **real-detector** rehearsal of the same three flows and show the separately recorded capped real runs plus offline E2E evidence. Keep the mock-mode Sprint 1 material out of these three final demos.

## Checks before slide export

- Choose the exact merged source commit and demo checkout; rehearse all three real-detector flows and the mode label on that commit. Record a real-detector backup for presentation reliability.
- Rerun the offline suite on the final merged commit if the slides will state one combined test total. Keep the capped live-run records separate from offline tests.
- Confirm the precise sequencing example and Spec Kit wording with both team members.
- Confirm the class time limit. If it is short, keep slides 8–16 in the stated component order and shorten the spoken explanation / move lower-priority code crops to backup slides. The final PDF must be submitted to Canvas.

## Source map

- Assessment rubric: [Final Presentation Requirement.txt](Final%20Presentation%20Requirement.txt).
- Sprint 1 material to compress: [slides.md](slides.md), [speaker-script.md](speaker-script.md).
- Project board: [TechnicalCredit Task Board](https://trello.com/b/5c1ZvcoP/technicalcredit-task-board-sprint-1), especially BA-11–18 and MFTC-19–25.
- Source and handoff: [`../TechnicalCredit/README.md`](../TechnicalCredit/README.md), [`../TechnicalCredit/ARCHITECTURE.md`](../TechnicalCredit/ARCHITECTURE.md), and `src/background/`, `src/detection/`, `src/context/`, `src/comment/`.
- PR evidence: [#18 real detector](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/18), [#21 live controls](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/21), [#22 labeling UI](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/22), [#23 end-to-end integration](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/23), [#26 import index](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/26), [#27 context](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/27), [#28 cache identity](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/28), [#29 rescheduling](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/29), [#30 stale guard](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/30), [#31 mode labels](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/31), [#32 one-hop E2E](https://github.com/XiaoyuZhou000/TechnicalCredit/pull/32).
- Recorded evidence: [`../TechnicalCredit/measurements/ba-15a-latency.md`](../TechnicalCredit/measurements/ba-15a-latency.md), [`../TechnicalCredit/measurements/ba-18-live-smoke.md`](../TechnicalCredit/measurements/ba-18-live-smoke.md), [`../TechnicalCredit/measurements/mftc-24-live-one-hop.md`](../TechnicalCredit/measurements/mftc-24-live-one-hop.md).
