---
theme: default
title: Technical Credit Background Agent — Final Delivery
info: CS6510 final project delivery presentation
author: Technical Credit team
aspectRatio: 16/9
canvasWidth: 980
transition: fade
class: final-cover
fonts:
  sans: Segoe UI
  mono: Consolas
---

<div class="final-kicker">CS6510 · Final project delivery</div>

# Technical Credit<br><span class="teal">Background Agent</span>

<p class="final-cover-sub">Current, reviewable VS Code suggestions<br>with optional direct-import context</p>

<div class="final-cover-terminal"><span>EDIT JAVA</span><b>→</b><span>REAL ANALYSIS</span><b>→</b><span>REVIEW A HINT</span></div>

<div class="final-cover-meta">Technical Credit team · December 2026</div>

<!--
Start with the delivered product, not the Sprint 1 implementation history. Replace the team label with members' names before presenting if desired. The source checkout used for this draft is 18fc2570; confirm the merged demo commit before class.
-->

---
class: final-slide
---

<div class="final-kicker">01 · User value</div>

# From a mock background agent to real guidance

<div class="final-compare">
  <div><small>SPRINT 1 · BACKGROUND + MOCK</small><h2>Single-file background flow</h2><p>Java open and edit events triggered scheduled mock analysis, with a persistent cache and status view. It did not use imported files as context.</p></div>
  <div><small>FINAL DELIVERY · REAL + CONTEXT</small><h2>Usable suggestions</h2><p>The background path calls the real detector, adds direct-import context, and offers passive hints for Preview, Accept, or Dismiss.</p></div>
</div>

<div class="final-callout">We completed the path from background scheduling to real, reviewable findings while keeping calls bounded and results up to date.</div>

<!--
The sprint-1-integration branch wires MockDetector into startBackgroundAgent and has no import index or dependency-context component. Sprint 1 delivered automatic single-file background analysis with mock results, plus event capture, scheduler, persistent cache, and status view. The manual command existed before our background project; it is not the Sprint 1 delivery. Spend under a minute here. Preview temporarily inserts a proposed comment; only Accept keeps it.
-->

---
class: final-slide
---

<div class="final-kicker">02 · Delivered scope</div>

# What the extension delivers now

<div class="final-roles"><div><b>Target file</b><span>Java file that receives a suggestion</span><code>Checkout.java</code></div><div><b>Imported dependency</b><span>Direct workspace import used as context</span><code>Cart.java</code></div></div>

<div class="final-four">
  <div><b>01</b><span>Real background analysis<br>with an explicit live gate</span></div>
  <div><b>02</b><span>Passive hints with<br>Preview / Accept / Dismiss</span></div>
  <div><b>03</b><span>Bounded direct-import context<br>and reusable results</span></div>
  <div><b>04</b><span>Stale-result guards and<br>visible analysis-mode labels</span></div>
</div>

<div class="final-bottom">Throughout this talk, “dependency” means a direct workspace import of the target file. Findings stay in the target file.</div>

<!--
Use these names throughout; avoid letter placeholders. Analysis modes in the UI and inserted comment are single-file, multi-file, and single-file (no usable imports).
-->

---
class: final-slide
---

<div class="final-kicker">03 · Live demo · real detector</div>

# Single-file workflow · live in F5

<div class="final-live-outline"><div><b>01</b><strong>Open a Java file</strong><span>Opening it triggers background analysis automatically after the quiet period.</span></div><div><b>02</b><strong>Edit the same file</strong><span>The latest content is analysed; an earlier hint disappears if it no longer matches.</span></div><div><b>03</b><strong>Review the result</strong><span>Show the clickable CodeLens hint above the Java type, then Preview and explicitly Accept or Dismiss.</span></div></div>

<div class="final-bottom">We will demonstrate these steps in the Extension Development Host with the real detector enabled. The slides outline the flow; the editor shows the result.</div>

<!--
Rehearse on the merged commit with a valid credential and remaining budget. Set technicalcredit.background.detector to real, then run the explicit enable command. Use a clean disposable Java example. Open it and then edit it to show both triggers. Model findings vary; prepare a real-detector recording as backup.
-->

---
class: final-slide
---

<div class="final-kicker">04 · Live demo · real detector</div>

# Multi-file workflow · live in F5

<div class="final-import-demo"><div><small>TARGET FILE</small><h2>Checkout.java</h2><p>Imports <code>Cart</code>; receives the hint</p></div><i>imports →</i><div><small>IMPORTED DEPENDENCY</small><h2>Cart.java</h2><p>Contributes context; receives no Checkout finding</p></div></div>

<div class="final-demo-steps horizontal"><div><b>1</b><span>Select “Current file and its direct imports”; open Checkout.</span></div><div><b>2</b><span>Show automatic analysis with Cart as context; click the <code>multi-file</code> hint to Preview.</span></div><div><b>3</b><span>Edit Cart while Preview is open. The existing Preview stays; Dismiss it, then show new analysis using Cart's update.</span></div></div>

<div class="final-bottom">An open Preview pauses Checkout's background analysis so its temporary comment is not analysed as source code. Cart supplies context; Checkout receives the finding.</div>

<!--
Use clean disposable copies of Checkout.java and Cart.java from the one-hop sample files. Keep Checkout open. Exact model findings vary; the recorded real one-hop run verifies that Cart context was sent. Explain the two CodeLens states: the passive "TC suggestion available" hint opens Preview; Preview inserts temporary text with Accept / Dismiss controls. If Cart changes while Preview is open, the preview remains and target analysis is held (oneHopStaleGuard US6.3). Dismiss it before showing an updated hint. For a reliable live sequence, make a small Checkout edit after Dismiss if needed; do not claim a target edit is required by design. If the service is slow, play a short recording from a rehearsed real detector run. The original manual command still works but needs only a sentence here.
-->

---
class: final-slide final-architecture-page
---

<div class="final-kicker">05 · Component map</div>

# One product flow, seven components

<img class="final-architecture-image" src="./final-architecture.svg" alt="Technical Credit component relationship diagram" />

<!--
Read left to right: Observe → Schedule → Reuse → Analyze → Review. The lower green route is a cache hit that bypasses paid analysis. The dependency-change strip shows the path that rechecks an open target. The next nine slides follow component numbers 1–7 in this diagram exactly.
-->

---
class: final-slide
---

<div class="final-kicker">Component 1 · Observe</div>

# VS Code events become one file snapshot

<div class="final-explain-layout"><div class="final-code-card"><small>fileEvents.ts · meaningful change</small><pre><code>changed(doc, contentChangeCount) {
  if (contentChangeCount === 0) {
    return;
  }
  this.forward(doc, 'edit');
}
saved(doc) {
  this.forward(doc, 'save');
}</code></pre><p>A file event is observed here; no detector call starts in this handler.</p></div><div class="final-explain-list"><div><b>1 · Observe</b><span>VS Code reports when a Java file opens, its text changes, or it is saved. </span></div><div><b>2 · Ignore noise</b><span>An edit notification with zero text changes is skipped. Save is forwarded, but unchanged content does not create another paid analysis.</span></div><div><b>3 · Hand off</b><span>One snapshot carries file path, text, version, trigger, and time to the scheduler and import map. Those components make the analysis decision.</span></div></div></div>

<!--
Source: src/background/events/fileEvents.ts. The code shows that the event handler reports rather than decides. The composition root sends snapshots to the scheduler and workspace import map. Mention activation, close, and startup briefly. Sprint 1 already delivered this foundation with a mock detector.
-->

---
class: final-slide
---

<div class="final-kicker">Component 2 · Select context</div>

# The import map selects direct imported context

<div class="final-explain-layout"><div class="final-code-card"><small>select.ts · selectDependencies</small><pre><code>for (const resolution
     of view.resolutions) {
  if (resolution.outcome !==
      'resolved' ||
      resolution.target === null) {
    continue;
  }
  if (seen.has(resolution.target)) {
    continue;
  }
  seen.add(resolution.target);</code></pre><p>This crop keeps only locally resolved imports and removes duplicate files.</p></div><div class="final-explain-list"><div><b>1 · Build the map</b><span>Read explicit Java import statements and map them to files in the open workspace. For Checkout, that map can resolve <code>Cart</code>.</span></div><div><b>2 · Select context</b><span>The target uses direct imports only. External libraries, unresolved names, and imports of Cart itself are left out.</span></div><div><b>3 · Remember what was used</b><span>The selected files' content becomes an analysis fingerprint, so changes can invalidate a result or cache entry.</span></div></div></div>

<div class="final-bound-strip"><b>Bounded context</b><span>≤ 8 imported files</span><span>≤ 1,500 characters per summary</span><span>≤ 6,000 characters total</span></div>

<!--
Source: src/background/imports/workspaceIndex.ts and src/context/dependencyContext/select.ts / limits.ts. The index is an in-memory workspace import map, not the content of a single file. The displayed crop is formatted to fit; the omitted branch records why unresolved imports were skipped. Emphasize direct imports and the three context bounds.
-->

---
class: final-slide
---

<div class="final-kicker">Component 3 · Schedule</div>

# Why the timing is 3 seconds + 10 seconds

<div class="final-timing-decision"><div><small>KEEP · QUIET PERIOD</small><b>3 s</b><p>Wait until editing stops. Replays showed shorter waits can start analysis inside a typing burst, making the result obsolete before it arrives.</p></div><div><small>CHANGE · COOLDOWN</small><b>30 → 10 s</b><p>After a detector call finishes, wait only 10 seconds before another paid call on the same file. A cache hit can return sooner.</p></div></div>

<div class="final-trace-table"><div><b>Same F5 edit trace</b><span>Wait to updated result · pause 1 / 2 / 3</span><strong>Total requests</strong></div><div><b>10 s cooldown</b><span>11.6 s · 11.1 s · 11.5 s</span><strong>24</strong></div><div><b>30 s cooldown</b><span>12.4 s · 31.8 s · 34.4 s</span><strong>24</strong></div></div>

<div class="final-bottom">Each number is seconds from the last edit in a pause to a finished analysis of that version. The first pause has no prior call to cool down from. Each run made 3 analyses × 8 Claude requests = 24; 30 s cooldown added 20–23 s of waiting after pauses 2 and 3.</div>

<!--
Source: measurements/ba-15a-latency.md, especially the live sample and live trace tables. This was one recorded F5 edit pattern on OneA.java, a single-type file: three pauses over 55 seconds, repeated with 10-second and 30-second cooldowns. A pause means no further edit for at least 10 seconds or the end of the trace. The wait begins at the last edit of that pause and ends when a result for that content is ready. The first pause is similarly timed under both cooldowns because no earlier detector call had completed. Each run made three analyses times eight heuristic requests, giving 24. Across four sample Java files, detector processing alone took 8.57–22.54 seconds per file, excluding quiet-period and cooldown waits. AI-assisted editing often comes in bursts followed by reading time, which motivated freshness, but this study did not measure how common that pattern is.
-->

---
class: final-slide
---

<div class="final-kicker">Component 3 · Schedule · dependency trigger</div>

# Exactly when does a dependency edit re-analyse a target?

<div class="final-explain-layout"><div class="final-code-card"><small>scheduler.ts · changed analysis identity</small><pre><code>if (latest === undefined ||
    this.currentKey(state,
      state.latestHash) !== latest) {
  relevant.push(state);
}
const scheduled =
  relevant.slice(0,
    this.maxFanOut);</code></pre><p><code>relevant</code> holds affected open targets with no pending job whose analysis key is new or changed. The key includes target and selected dependency content; <code>slice</code> takes at most four.</p></div><div class="final-explain-list"><div><b>1 · Find affected targets</b><span>In direct-import mode, the map names open files that import the changed dependency.</span></div><div><b>2 · Compare inputs</b><span>Only a target whose selected context now differs from its last analysis needs new work. Existing pending work just gets a new quiet deadline.</span></div><div><b>3 · Protect the UI first</b><span>An obsolete passive hint hides. If Preview is open, it stays for review and target analysis waits until it is resolved.</span></div></div></div>

<!--
Source: Scheduler.dependenciesChanged in src/background/scheduler/scheduler.ts and the listener in src/background/assembly.ts. Closed targets, unrelated imports, and unchanged fingerprints start no new analysis. The fan-out remainder is marked freshLook and reconsidered at its next report; a running request is not duplicated.
-->

---
class: final-slide
---

<div class="final-kicker">Component 4 · Reuse</div>

# Keep earlier results without losing the latest one

<div class="final-cache-story"><div><small>SPRINT 1 BLOCKER</small><p>With a single result slot, a late older analysis could replace a useful cached result. Returning to the earlier file state then caused another paid call.</p></div><div><small>DELIVERED RULE</small><p>Keep up to four results for each workspace, file, and detector version. Current and pending identities are protected when an older result finishes.</p></div></div>

<div class="final-cache-logic"><div><b>1 · Identify</b><span>Key = target text + selected dependency text + detector version.</span></div><div><b>2 · Reuse</b><span>If the same inputs were analysed before, return the stored result without a Claude call.</span></div><div><b>3 · Store</b><span>Keep four versions; when full, remove the least recently used entry that is not protected.</span></div></div>

<div class="final-bottom">If Cart changes, Checkout gets a new cache identity. Undoing Cart back to an earlier state can hit the old Checkout result again.</div>

<!--
Source: src/background/cache/resultCache.ts, especially lookup and write, and Scheduler.protectedKeys. The four-result scope is workspace/file/detector id and version. This slide explains the decision rather than displaying the counter and eviction implementation.
-->

---
class: final-slide
---

<div class="final-kicker">Component 5 · Admit live calls</div>

# Real background calls require an explicit gate

<div class="final-limits"><div><b>OFF</b><span>by default; the engineer enables real background calls for a workspace</span></div><div><b>400</b><span>maximum paid file analyses in a rolling 24-hour window</span></div><div><b>3,200</b><span>maximum individual Claude requests in the same window</span></div></div>

<div class="final-gate-flow"><div><b>Enable</b><span>Explicit command + valid credential</span></div><i>→</i><div><b>Reserve</b><span>Check both budgets before work starts</span></div><i>→</i><div><b>Record</b><span>Count actual calls across extension windows</span></div></div>

<div class="final-limit-explain"><b>Why 3,200?</b><span>The baseline is 400 analyses × 8 Technical Credit detection directions. The request ceiling is enforced separately because a file can contain multiple top-level types.</span></div>

<div class="final-bottom">A cache hit or a skip before the first request consumes neither budget. Missing credentials, exhausted budget, or an unreadable usage record block paid calls.</div>

<!--
Sources: src/background/backgroundAgent.ts, src/background/live/quotaLedger.ts and liveController.ts. Explain that 3,200 is the chosen global cap derived from 400 × 8, not a guarantee that every file uses exactly eight requests. Each top-level type may invoke the eight detection directions. Admission reserves worst-case room atomically and releases unused room. Rate limits pause calls; a separately approved demo-run budget is distinct from the production ledger.
-->

---
class: final-slide
---

<div class="final-kicker">Component 5 · Admit live calls · distinct units</div>

# Four limits count four different things

<div class="final-unit-grid"><div><b>3 types / file</b><span>A type is a top-level Java class, interface, or enum. Larger files skip live analysis before a request.</span></div><div><b>8 directions / type</b><span>The shared detector checks eight Technical Credit categories for each selected type.</span></div><div><b>2 files at once</b><span>The scheduler runs no more than two file analyses simultaneously.</span></div><div><b>4 target files</b><span>One changed dependency can immediately schedule at most four open files that import it.</span></div></div>

<div class="final-cap-example"><b>Example · Cart.java changes</b><span>If five open files import Cart directly, up to four target files are scheduled now. The fifth gets a fresh decision on its next file report. This is a limit on affected <em>targets</em>, not on the number of dependencies.</span></div>

<div class="final-code-card final-cap-code"><small>realDetector.ts · reject an oversized file before calling Claude</small><pre><code>if (this.maxTypes !== undefined &amp;&amp;
    constructs.length > this.maxTypes) {
  return { ok: false,
    failure: { kind: 'skipped',
      reason: 'too-many-types' } };
}</code></pre></div>

<!--
Sources: src/background/detector/realDetector.ts, src/background/live/liveController.ts and src/background/scheduler/scheduler.ts. The older 16-request reservation is an internal worst-case admission bound; it is not a user-facing detection direction and need not be discussed here. Two file analyses does not mean two HTTP requests. Four is the fan-out per dependency event, not a cap on imported dependencies.
-->

---
class: final-slide
---

<div class="final-kicker">Component 6 · Analyze</div>

# Check inputs before the first paid request

<div class="final-explain-layout"><div class="final-code-card"><small>realDetector.ts · last pre-call check</small><pre><code>if (guard !== undefined &amp;&amp;
    input.dependencies !== undefined &amp;&amp;
    ((built?.changed ?? 0) > 0 ||
      !guard.current())) {
  return { ok: false,
    failure: { kind: 'skipped',
      reason: 'inputs-changed' } };
}</code></pre><p>The adapter stops here, before sending any Claude request, if either check finds obsolete inputs.</p></div><div class="final-explain-list"><div><b>1 · Read the selected imports</b><span><code>built.changed &gt; 0</code> means an imported file's actual text differs from the version selected for this Checkout analysis. For example, Cart changes while Checkout's context is prepared.</span></div><div><b>2 · Check the target and task</b><span><code>guard.current()</code> is false if Checkout closed or changed, its analysis task was replaced by newer work, the scheduler stopped, or the detector version changed.</span></div><div><b>3 · Check dependency selection</b><span>It is also false if selected import content changed, or that selection vanished after a scope change or imports stopped resolving.</span></div></div></div>

<div class="final-bottom">Tree-sitter first finds top-level Java types without a cursor. With fresh inputs, the adapter calls the same <code>detectTechnicalCredit</code> service as the manual command for each type; findings stay in the target file.</div>

<!--
Sources: src/context/enumerateConstructs.ts, src/background/detector/realDetector.ts, src/context/dependencyContext/build.ts, and Scheduler.inputsCurrent in src/background/scheduler/scheduler.ts. The code crop is from realDetector.ts. Here an analysis task means one scheduler attempt to analyse the target file using a specific target version, detector version, and selected dependency snapshot. The guard exists for one-hop analyses: built.changed counts dependency files whose actual content hash differs from the snapshot selected earlier. The scheduler supplies guard.current() through inputsCurrent(): this file-analysis task must still be active, the scheduler must be running, the target must be open with unchanged content, the detector version must match, selected dependency fingerprints must match, and the selected context must still exist. A scope switch or imports no longer resolving can remove the selection. The adapter skips with inputs-changed before the first paid request if either check fails. When there are no usable imports, the prompt uses the single-file path and provenance remains explicit.
-->

---
class: final-slide
---

<div class="final-kicker">Component 7 · Review</div>

# Show a hint only while its inputs still match

<div class="final-explain-layout"><div class="final-code-card"><small>suggestionStore.ts · reject an obsolete result</small><pre><code>if (stored.withContext &amp;&amp;
    this.currentFingerprint !==
      undefined &amp;&amp;
    (stored.fingerprint ===
      undefined ||
      stored.fingerprint !==
        this.currentFingerprint(
          query.fileUri,
          query.contentHash))) {
  return undefined;
}</code></pre><p>The outer <code>&amp;&amp;</code> applies this check only when import context and a fingerprint function exist. The inner <code>||</code> rejects a missing or mismatched saved fingerprint.</p></div><div class="final-explain-list"><div><b>1 · Was import context used?</b><span><code>stored.withContext</code> means this result used selected imports. Its saved <code>fingerprint</code> identifies the target text and dependency versions used for analysis.</span></div><div><b>2 · What are the inputs now?</b><span><code>currentFingerprint(...)</code> recomputes that identity using the target's current text and the imports currently selected from the workspace.</span></div><div><b>3 · Should the hint appear?</b><span>If the saved fingerprint is missing or differs from the current one, <code>return undefined</code> hides the old passive hint. The same check runs again when it is clicked.</span></div></div></div>

<!--
Sources: suggestionStore.ts, suggestionPresenter.ts, comment/pendingAnnotation.ts, and background/assembly.ts. The code crop comes from current(). Just before it, current() rejects mismatched target content hashes, detector versions, and analysis scope. The crop then rejects stale contextual results: withContext identifies a result using imports; stored.fingerprint records its original analysis identity; currentFingerprint rebuilds the identity from the target hash and current selected import metadata. A missing or different fingerprint hides the hint without deleting the stored result, so restoring the dependency can make it visible again. forPreview() calls suggestionsFor(), which runs the same currency check at click time. Once Preview inserts temporary text, PendingAnnotation owns that review state and the scheduler holds the target until Accept or Dismiss. The single-file-no-imports fallback is also labeled, but need only be mentioned aloud if it occurs in the demo.
-->

---
class: final-slide
---

<div class="final-kicker">Verification · completed work</div>

# Real-detector check of one-hop analysis

<div class="final-evidence-head">All <b>29 Trello cards</b> are Done. Earlier offline and F5 checks covered the mock scheduler; new end-to-end tests covered import selection, cache reuse, stale hints, and review actions.</div>

<div class="final-real-steps"><div><small>REAL ANALYSIS 1</small><b>Open Checkout.java</b><span>Checkout imports Cart. The detector sends a summary of Cart as context and makes eight Claude requests for Checkout's one top-level type.</span></div><div><small>REAL ANALYSIS 2</small><b>Edit Cart.java</b><span>Checkout's text stays the same, but its imported context changes. The detector re-analyses Checkout and sends the updated Cart summary in eight more requests.</span></div></div>

<div class="final-bottom"><b>16 real requests across two analyses.</b> Cart supplied context; Checkout remained the only target for findings. The recorded real run completes the verification story.</div>

<!--
Source: completed Trello board, merged PR #31 and PR #32 descriptions, measurements/mftc-24-live-one-hop.md and ba-18-live-smoke.md. Make clear that 16 counts individual API requests, not analyses or findings; there were two real analyses. The recorded F5 one-hop check used mock mode, while the separate production-assembly run used the real detector. Do not imply an unrecorded F5 real-detector run has already occurred.
-->

---
class: final-slide
---

<div class="final-kicker">Team reflection</div>

# Precise cards helped; dependencies shaped the work

<div class="final-reflection"><div><small>WHAT WORKED</small><h2>Spec Kit after scope was clear</h2><p>Once we agreed on the goal and wrote each card's behavior and acceptance criteria, Spec Kit helped us implement and review consistently.</p></div><div><small>WHAT WAS HARD</small><h2>Two people, many serial prerequisites</h2><p>Most cards needed earlier components. We repeatedly coordinated order and handoffs rather than working on independent cards in parallel.</p></div></div>

<div class="final-sequence">Workspace import map <b>→</b> direct context <b>→</b> cache identity <b>→</b> re-analysis after an import changes <b>→</b> stale-hint guard</div>

<!--
Use one concrete handoff example from the sequence on the slide. Confirm the exact wording with the second team member before final delivery. The point is about task decomposition, not an unfinished card: all 29 cards are Done.
-->

---
class: final-slide final-closing
---

<div class="final-kicker">Handoff and next steps</div>

# Ready to hand over; prepare the repository for open source

<div class="final-handoff"><div><b>Delivered artifacts</b><span>Source code · architecture notes · tests and sample Java files · timing and real-run records · board and PR history</span></div><div><b>Immediate handoff work</b><span>Update README with installation, configuration, demo, testing, limitations, and contribution instructions.</span></div><div><b>Future goal</b><span>Explore Java-valid annotation formatting and support for more languages.</span></div></div>

<!--
The README/open-source preparation is the immediate follow-up. Future goals answer the rubric's follow-up-project question; they are opportunities, not unfinished team cards. The final PDF should be submitted to Canvas after a merged-commit demo rehearsal and slide review.
-->
