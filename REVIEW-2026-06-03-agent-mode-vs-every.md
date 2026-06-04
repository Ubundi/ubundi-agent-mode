# Review: `ubundi-agent-mode` vs. the Every pattern it adapts

**Reviewer:** Claude (Opus 4.8) · **Date:** 2026-06-03 · **Re-checked:** 2026-06-04 · **Status:** untracked working note, not committed
**Sources compared:** this repo · [EveryInc/after-automation-agent-mode](https://github.com/EveryInc/after-automation-agent-mode) · [Every: "After Automation"](https://every.to/p/after-automation) · Brain Dump originals (`Areas/Agent First/Company Agents/Operations/ubundi-agent-mode-standard.md`, `…-format-guide.md`) and the live company-agent operating notes in that folder.

> AI-generated review. It's for you to internalize and act on, not to forward. If you share any of it, share the *intent* with it: "I had an agent compare our Agent Mode repo against the Every repo it's based on, and against our internal Brain Dump source docs."

---

## Verdict in one line

As a **standard and setup guide** it's strong, well-bounded, and a genuine generalization of Every's pattern. As a **demonstration** it's incomplete: it ships the method and empty scaffolds but **not one finished Agent Mode layer a reader's agent can actually consume** — so the repo doesn't yet pass its own headline test.

## Status re-check (2026-06-04)

Findings re-verified against the current repo, then **all open/partial Part 1 items were fixed on 2026-06-04** (see the status column). The repo now dogfoods its own standard.

| # | Finding | Status | Evidence in current repo |
|---|---|---|---|
| ★ | Repo doesn't apply the pattern to itself | **Resolved (2026-06-04)** | The repo is now a Level 3 companion of itself: root `claims.md`, `prompts/starter-prompts.md`, `prompts/objections-and-responses.md`, and `review.md` were added and wired into `README.md` (Start Here + Repo Map) and `AGENTS.md`. |
| P1-1 | Concreteness deficit (empty skeletons) | **Resolved (2026-06-04)** | Backport (red-flags, source-class table, durable-vs-live, "First Response Shape", canonical-source comment) plus the repo's own filled companion kit make it its own worked example; it also points at First Motive as the canonical reference. Per-artifact claim *content* is, by nature, still author-supplied. |
| P1-2 | Evidence loop (list → reader picks → audit) | **Resolved (2026-06-04)** | The Evidence route now encodes the turn-taking loop (list → reader picks → audit) in `templates/companion-kit/prompts/starter-prompts.md`, the implementation-repo template, and the repo's own `prompts/starter-prompts.md`. |
| P1-3 | Lost conceptual spine | **Resolved (2026-06-04)** | One-line spine ("human frames → agent executes → expert reviews → save the learning") added to `README.md` and `docs/standard.md` Bottom Line. |
| P1-4 | Correct but dry | **Resolved (2026-06-04)** | Inviting lead-ins added to `README.md` ("built to travel…") and the spine framing; kept restrained, not salesy. |
| Priv | First Motive naming / leakage call | **Resolved** | `examples/first-motive-pilot.md` was genericized to a pattern doc — no D1/web-projection/architecture specifics remain, only the project name. New `docs/standard.md` "Audience, Access, and Exposure" + failure modes now govern this deliberately. |
| Nit | Two overlapping rollout docs | **Resolved (2026-06-04)** | Merged into `docs/ubundi-rollout-map.md` (now carries priority order + first-pass + good-first-pilot); `docs/rollout-guide.md` deleted and references updated. |
| Nit | Triple attribution | **Resolved (2026-06-04)** | `sources/every-after-automation.md` is now the canonical source note; `docs/every-pattern.md` and `sources/README.md` point to it instead of restating the links. |
| Nit | Naming waffle (`agent-instructions.md` vs `AGENTS.md`) | **Resolved (2026-06-04)** | `docs/standard.md` states one default: `AGENTS.md` in any git repo, `agent-instructions.md` only in a non-repo companion folder; never both. |
| Nit | Dangling `INDEX.md` reference | **Resolved (2026-06-04)** | Added a `docs/INDEX.md` stub to the implementation-repo template, so the template tree matches what `agent-mode.html` references. |
| Nit | No LICENSE / contribution norm | **Resolved (2026-06-04)** | MIT `LICENSE` added (public + MIT, per author decision). |

**Resolved since original review (earlier):** the audience/access/exposure gap (now an explicit standard section, encoding the Part 2 lesson backward into the standard) and the First Motive leakage call (example genericized).

**Self-checklist pass (2026-06-04):** the repo was run against its own `checklists/agent-mode-readiness.md`. It now passes — including the audience/access/exposure section, after adding an exposure classification to `claims.md` and an access-fallback to the README setup prompt. The frontend-affordance and live-state items are correctly N/A (no site, no live state).

**Not re-verified this pass:** Part 2 items 4–5 and the smaller notes live in the separate `FirstMotive/first-motive` repo, outside `ubundi-agent-mode`. They were not re-inspected here.

## The single most important finding

> **Resolved 2026-06-04.** The repo now dogfoods its own standard — root `claims.md`, `prompts/`, `objections-and-responses.md`, and `review.md` were added and wired into the README and `AGENTS.md`. The analysis below is kept as the original record of why it mattered.

**The repo teaches the pattern but does not apply the pattern to itself.**

By its own scope boundary, an "informational GitHub repo" should be a Level 3 companion kit (`claims.md`, `prompts/`, `objections-and-responses.md`, `sources.md`, `review.md`, + setup prompt). The repo has the README + setup prompt + an `AGENTS.md` that reads like `agent-instructions.md` — but it has **no `claims.md`, no `prompts/`, no objections, no `review.md` for the standard itself.** It would not fully pass `checklists/agent-mode-readiness.md` if you ran the checklist on it.

This is the cobbler's-children problem, and it's also your highest-leverage fix: **make the repo a worked example of its own standard.** That single change closes the demonstration gap *and* gives every future user the one thing the repo currently lacks — something concrete to imitate.

---

## What it gets right (and improves on Every)

These are real additions, not just faithful copying — give them credit:

1. **The coding-agent vs context-agent distinction.** This is the repo's best original idea, hammered consistently across every doc. Every never had to make it (it's a pure companion repo with no code). For a company running real repos, it's the load-bearing concept.
2. **Weight classes L1–L4.** Every has exactly one weight (the full kit). The Agent Card → sidecar → companion kit → skill ladder is genuine progressive disclosure and directly answers the "don't make every note a companion repo" failure mode.
3. **Multi-surface coverage.** Every is article-only. You extended the pattern to PDFs, company docs, `docs/meta/agent-mode/` in implementation repos, and a frontend affordance. The surface taxonomy is the bulk of the new value.
4. **Privacy / approval boundaries baked into every template** (proposals-until-approved, private-stays-private, name-staleness). Every has none of this because it's all public. This is the most well-grounded adaptation — it mirrors the live reality in your Brain Dump (CoS as context owner, the personal↔company bridge, "shared context updates are proposals until CoS approves").
5. **The frontend `Agent` affordance spec** is a thoughtful port of Every's Human/Agent toggle ("single affordance unless the UI truly has two render modes").

---

## Where the translation lost something (prioritized)

### 1. Concreteness deficit — the biggest gap after dogfooding
Every persuades by showing finished work: `claims.md` has **8 real claims with real evidence**; `objections-and-responses.md` has **6 fully-written copy-paste prompts** (objection → Dan's answer → 5-item return); `case-studies/` has a **dated table of 7 real public workflows with links.** Your repo's templates are all **empty skeletons**, and the one "example" (`examples/first-motive-pilot.md`) is itself a *shape*, not a filled artifact. A reader's agent gets the theory and nothing to copy.
**Fix:** put one end-to-end worked companion in `examples/` (a real Ubundi article, or the First Motive docs kit) — filled, not skeletal.

### 2. The conversational evidence loop didn't survive the strip-down
Every's `AGENTS.md`: *list the claims, ask the reader to pick one, then audit — don't bury them in sources before they choose.* That pick-one-then-audit interaction design is one of the best things in the source, and it's gone. Your templates jump straight to "choose the most important claim… inspect." The standard mentions "don't force all sources into the first answer," but no template encodes the loop.
**Fix:** port the explicit "list → reader picks → then audit" turn-taking into `prompts/starter-prompts.md` (Evidence) and the companion `agent-instructions.md`.

### 3. The repo lost its conceptual spine
Every repeats one memorable spine everywhere — **human frames → agent executes → expert reviews → save the learning** — which ties the companion back to the essay's actual thesis. Your **Brain Dump original keeps it** ("human frames → agent collapses → human judges/extends"), but it was **stripped out of the public repo.** The public repo has the four prompt *routes* but no anchoring idea.
**Fix:** add the one-line (non-sensitive) spine to `README.md` or `docs/standard.md`. It costs nothing and restores the "why."

### 4. Correct but dry
Every is action-biased and a little playful ("Recent workflows to steal," "What is Every?"). For an artifact whose whole job is to *travel and get adopted*, your repo reads more like a spec than an invitation. Worth keeping some of Every's momentum.

---

## Privacy / leakage check (you asked me to use Brain Dump context)

The public repo is a **faithful, well-scoped sanitization** of the two Brain Dump originals. It correctly dropped: CoS/Research/Work role names, Slack, encryption/bridge details, live runtime specifics, internal doc links. Good hygiene — consistent with your own rule and global CLAUDE.md boundary.

**One thing to decide deliberately:** `examples/first-motive-pilot.md` keeps the name **"First Motive"** and sketches its repo architecture (docs index, web projection, D1-backed live state). Your Brain Dump treats First Motive as sensitive/customer-adjacent (Physical AI). It's the one place private context bled into the public surface. Probably benign, but it names a real project and its system shape in a public repo — **flag for an explicit human call**, don't leave it implicit.

---

## Smaller issues / nits

- **Two rollout docs that are ~80% the same.** `docs/rollout-guide.md` and `docs/ubundi-rollout-map.md` both carry priority order, the impl-repo pattern, and a "first pilot / rollout order" list. This is the exact "don't make every doc heavy" failure mode applied to the repo itself. Merge into one.
- **Triple attribution.** `docs/every-pattern.md`, `sources/every-after-automation.md`, and `sources/README.md` all restate "inspired by Every, adapt-not-copy." Consolidate.
- **Naming waffle:** `agent-instructions.md` vs `AGENTS.md` for companion kits — the guidance says "use one or the other" in a few places without a firm default. Pick one default and state the exception once.
- **Dangling reference:** the implementation-repo template README/`agent-mode.html` point to `docs/INDEX.md`, which isn't in the template tree (only `docs/meta/agent-mode/*`). Add a stub or drop the line.
- **Claims format trade-off:** your companion `claims.md` uses a scannable table; Every uses one short paragraph per claim. The table scans better but gives the agent less room to *reason* per claim. Minor — just know what you traded.
- **No LICENSE / contribution norm.** Fine if internal, but the README's public GitHub setup prompt implies travel. Decide if it's public.

---

## Does it hit its own north-star test?

The test (identical in repo and Brain Dump): *"a human gives artifact + Agent Mode layer to their agent and gets a better answer than from the artifact alone."*

- **For someone setting up Agent Mode:** yes — coherent, bounded, usable method.
- **For a reader's agent consuming a finished layer:** unproven — the repo ships zero finished layers. The proof is deferred to whoever fills the templates first.

This matters more than it looks, because your Brain Dump shows the consuming agents are **already live** (CoS/Research/Work, route-fidelity discipline, real proof gates). So the missing worked example isn't cosmetic — it's also a missing *internal* proof that the doctrine the repo exports is the doctrine the live agents actually run.

---

## If you do three things

1. **Dogfood it:** turn this repo into a Level 3 companion of itself (add `claims.md`, `prompts/`, objections, `review.md` for the standard). Doubles as the canonical worked example.
2. **Ship one filled example** in `examples/` end-to-end (real article or First Motive docs kit).
3. **Restore what the strip-down dropped:** the four-step spine + the pick-one-then-audit evidence loop.

Everything else (merge the rollout docs, the First Motive naming call, the nits) is cleanup you can batch later.

---
---

# Part 2: First Motive — your first real implementation

**Reviewed:** staged (uncommitted) changes in `Workspace.nosync/Work/FirstMotive/first-motive` on `main`. New `docs/meta/agent-mode/` kit (README, claims, sources, review, `prompts/{starter,objections}`), new root `AGENTS.md`, new `web/agent-mode.html`, and wiring edits to `README.md`, `docs/INDEX.md`, `CONTRIBUTING.md`, `CLAUDE.md`, `web/index.html`, `web/nav-manifest.js`.

## Verdict in one line

**This is the worked example the standard repo was missing — and it's good.** It's the strongest evidence that the standard actually works, because the hardest part (durable-markdown vs live-D1) is handled cleanly and the boundaries are real and First-Motive-specific, not generic. After author feedback (it's an internal repo where readers' agents have access), the only real gaps are mechanical: a **non-persistent frontend affordance** and a **duplicated setup prompt** that can drift. The structure is sound.

> Note the nice loop: in Part 1 my #1 fix for the standard repo was "ship one filled example." It exists here. The standard repo should literally point at this as the canonical reference implementation.

## Status re-check (2026-06-04)

Re-verified against branch `feat/agent-mode-companion-kit` (commit `6645265`, "add Agent Mode companion kit and apply review fixes") in `FirstMotive/first-motive`. The two real gaps (4 and the setup-prompt drift) are now fixed; item 5 stays intentionally deferred.

| # | Finding | Status | Evidence on branch |
|---|---|---|---|
| 1–3 | Private-repo fallback / external-agent / exposure | **Withdrawn (unchanged)** | Already withdrawn after author feedback. The kit now states the internal/external access split explicitly and adds an "Exposure boundary (wording flagged for human review)" callout in `docs/meta/agent-mode/README.md`. |
| 4 | Frontend affordance not persistent | **Resolved** | `web/nav.js` `buildAgentButton()` injects a `position: fixed` Agent pill (bottom-right, accessible name "Open Agent Mode", reduced-motion + mobile-drawer aware) on every page, hidden only on the Agent Mode page itself; styled via `.fm-shell__agent` in `web/styles.css`. This is exactly the standard's "small, sticky, always reachable while reading." |
| 5 | No `workflows.md` | **Open (by design)** | Still absent; "Apply to a role or workflow" still folds into `prompts/starter-prompts.md`. Consistent with the implementation-repo template — acceptable per the original review. Add once there are real recurring First Motive workflows to encode. |
| Note | Setup-prompt drift risk | **Resolved (canonical named)** | `web/agent-mode.html:51-55` now carries a `CANONICAL SOURCE: docs/meta/agent-mode/README.md … do not let the two silently diverge` comment. Not auto-generated, but a canonical is declared — one of the two fixes offered. The standard repo also added a matching failure mode. |
| Note | Objections = reference vs starter = run | **Partial** | File intros + the README prompt-routes table distinguish them functionally (objections "pressure-test the story"; starter-prompts "use these prompts after reading…"). No single explicit one-liner, but the split is effectively clear. |
| Note | Harvest patterns back into the standard | **Resolved (2026-06-04)** | Backport applied: the red-flags / stop-rules list (both `review.md` templates), source-class table + durable-vs-live routing (`sources.md`), the persistent-affordance and canonical-source-comment patterns, and "First Response Shape" are now in the `ubundi-agent-mode` templates, with the proven set documented in `examples/first-motive-pilot.md`. |

## What it gets right

1. **The durable-vs-live separation is executed, not just stated.** Every current-state question (BOM, procurement, owner, plan, roster) is routed to D1/`web/*.html`, and `review.md`'s red-flags list ("answer quotes a cost or owner from markdown → stop") is the best operational guard in the whole effort. This is exactly the standard's "route to the live source, don't copy unstable values into markdown" rule, made enforceable.
2. **The boundaries are concrete and load-bearing.** "Not throughput parity," "Sixty60 is a learning-curve demo not robot-replaces-picker," "healthcare is legacy/on hold," "name privacy/consent for field capture," "don't merge F-codes with M-codes." These are real overclaim risks for this business, not boilerplate. This is the steelman discipline working.
3. **Textbook coding-agent vs context-agent split.** Root `AGENTS.md` is the editing contract and explicitly says "do not treat root agent instructions as the whole context layer," pointing to the kit. The central distinction from Part 1 is honored precisely.
4. **Discovery is wired into every human entry point.** README links, `INDEX.md` (both the file list *and* the "Where Does X Live?" table), CONTRIBUTING taxonomy, CLAUDE.md top-of-file pointer, a web home tile, a nav item, and a dedicated `agent-mode.html`. Hard to miss.
5. **The claim map and objections have real texture.** 10 claims each with source home + freshness check; 10 objections in Objection → Repo answer → Open form with section-level citations (`docs/05-POC.md §06`). This is close to Every's fidelity and far past the empty templates in the standard repo.

## Gaps and fixes (prioritized)

> **Correction after author feedback (2026-06-03):** Items 1–3 below were withdrawn. First Motive is an internal Ubundi repo/docs site where every intended reader has GitHub repo access and their agents do too. Assumed internal access is the correct default, not a defect — so the missing "private repo" fallback (1) and the "external agent can't reach D1" mismatch (2) are non-issues here. Concentration/exposure (3) is already handled by the existing privacy line in `sources.md` and stays internal. The lesson went into the standard as *assume the context the surface implies* (see `docs/standard.md` → "Audience, Access, and Exposure"). The real fixes are 4 and 5.

### 1. ~~No private-repo fallback~~ — withdrawn (internal repo, access assumed)

### 2. ~~Audience mismatch (external agent can't reach D1)~~ — withdrawn (internal readers' agents have access)

### 3. ~~Concentration/exposure~~ — withdrawn (internal surface; already bounded by `sources.md`)

### 4. Frontend affordance is discovery, not persistence
The standard asked for "small, sticky, always reachable *while reading*." You shipped a home-page tile + a nav-manifest item — discoverable, but only persistent on a doc page if the nav shell renders there. Fine as a v1; if you want the standard's intent, add the sticky/floating affordance from `templates/implementation-repo/web/agent-affordance.md`.

### 5. No `workflows.md` (acceptable — but a missed bit of Every's texture)
You correctly followed the *implementation-repo* template (which omits `workflows.md`), folding application into the "Apply to a workflow" starter prompt. That's legitimate. But Every's per-workflow texture (use-when / agent-job / human-job / review-gate / reusable-artifact) is the part that turns "apply this" into a concrete loop. Worth adding once there are real recurring First Motive workflows to encode.

## Smaller notes

- **Objections are reference, not runnable prompts.** Every's objections are paste-ready prompts; yours are briefing material for the agent reading the kit, with the runnable prompts living in `starter-prompts.md`. This is arguably *better organized* than Every — just know it's a deliberate split, and the README/agent-instructions should say "objections = reference, starter-prompts = run."
- **Verify `web/agent-mode.html` (138 lines) carries the real setup prompt + read path**, not a trimmed copy that can drift from `docs/meta/agent-mode/README.md`. Two copies of the setup prompt is a future drift risk — consider generating the HTML from the markdown, or pick one as canonical.
- **This kit is more faithful to Every than the standard repo is.** If anything, the lesson flows backward: harvest the patterns you discovered here (the red-flags list, durable-vs-live routing, the source-class table) back into the `ubundi-agent-mode` templates so the next implementer starts from them.
