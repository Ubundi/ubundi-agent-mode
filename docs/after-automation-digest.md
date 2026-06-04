# After Automation — Agent Digest

> **What this is:** an agent-friendly, paraphrased digest of Dan Shipper's essay
> *"After Automation: Why AI progress creates more work for humans, not less"*
> (Every, published 2026-05-21). It is a distillation for fast retrieval and
> reasoning — **not** a reproduction of the essay.
>
> **Read the original:** [Dan Shipper, "After Automation"](https://every.to/p/after-automation).
> **Attribution & boundary:** [`sources/every-after-automation.md`](../sources/every-after-automation.md).
> **What we adapt from it:** [`docs/every-pattern.md`](every-pattern.md).
>
> Per the repo source boundary, this file summarizes the argument; it does not
> copy the article text.

## Thesis (one line)

There is no coming tipping point where AI takes the jobs — the more work gets
automated, the *more* expert human work appears, because automation
commoditizes yesterday's competence and creates fresh demand for human judgment
on what is different and what matters now.

## The Paradox

Every (the company) has automated aggressively across coding, writing, design,
and customer service, alpha-tests frontier models, and yet has *more* human work
than ever — ~30 people, still hiring writers, editors, engineers, and support.
The work looks different (no hand-written code; Slack @-mentions might be human
or agent; AI drafts 95% of the CEO's email replies) but humans remain
structurally necessary.

## Claim Map (argument spine)

1. **Two modes of working with agents are emerging.** Async *agent employees*
   you delegate to, and *human-agent collaboration* where human and agents share
   one operating system (Codex / Claude Code / Cowork).
2. **Every agent needs a human.** Someone must aim it, judge output, catch
   errors, and turn results into real decisions. Agents drift and go stale
   without an owner — hence team/company agents over personal ones, and a
   standing AI-engineering team to maintain them.
3. **First-order reason for more work:** agents themselves require building,
   tuning, and maintenance (one PowerPoint automation = 24 skills + 18 scripts +
   $62/deck).
4. **Second-order reason — the feedback loop** (see below): automation creates
   structurally more expert human work.
5. **Benchmarks don't refute this.** They measure a model inside a *frame* a
   human chose; saturating a frame just moves the edge.
6. **Even AGI doesn't dissolve it.** The frame is not the framer; a human still
   sets goals and decides what counts as progress.
7. **Agents lack agency.** They act *on behalf of* humans (autonomy) but don't
   pursue ends *of their own* — so the human/model gap persists.

## The Feedback Loop (why automation makes more human work)

A chain, each step feeding the next:

1. **AI makes yesterday's competence cheap.** Models train on the visible
   residue of completed human work and repackage it for anyone, cheaply.
2. **Cheap competence is adopted fast.** Supply explodes — ops people open PRs,
   marketers make thumbnails, engineers draft articles. (Example: OpenClaw's repo
   saw 44,469 PRs by 2026-05-16 vs. Kubernetes' 5,200 in all of 2022.)
3. **Abundance creates sameness → commoditization.** Same models + same corpus +
   little thought = *slop*. Slop is not em dashes or a sentence rhythm; it is
   **visible sameness repeated ad nauseam.**
4. **Sameness creates demand for difference.** The internet makes everyone fluent
   at smelling slop; standards reset upward. People want output that is alive,
   specific, and *right* for this person/company/situation — work that costs more
   to produce than to consume, i.e. has status.
5. **Demand for difference is demand for experts.** Rare/valuable work must come
   from a human, because models only know what *has been done*; humans are alive
   to what *needs doing now*. ("Once a situation becomes corpus, it is a corpse.")

Experts respond in two directions: (a) **build systems** that absorb the flood —
review queues, evals, harnesses, repo rules, Claude/Codex instruction files, CI,
permissions, workflows; and (b) **do bigger work** than before (e.g. Calif used
Anthropic's Mythos Preview to find the first public macOS kernel memory exploit
on Apple M5 in five days).

## The Two Modes (detail)

**Agent employees** — delegated, out-of-loop work:
- *Coworker agents* (taggable, always around): Claudie (consulting — proposals,
  deck drafts, project todos), Andy (editorial — surfaces Slack "nuggets" into
  digests), Viktor (general-purpose — metrics, survey analysis, research memos).
- *Embedded agents* (inside a product workflow): Fin in customer service —
  participated in 65% of 202 support convos in a sample week, closed 81 without a
  human (40.1% of actionable conversations), freeing the CS manager for systems
  and high-touch cases.

**Human-agent collaboration** — shared operating system:
- Kieran's "**human sandwich**": humans are the bread on either end of the AI's
  work — frame and aim at the start, review and find the next task at the end.
- Beyond coding: writing (essay composed in Proof inside Codex's in-app browser,
  with subagents drafting/researching/copy-editing) and email (Cora run inside
  Codex, swept by voice via Monologue).

## Benchmarks Live Inside Frames

- **Chart psychosis:** building your model of the future purely from extrapolated
  compute/benchmark graphs produces scary, misleading intuitions.
- To measure anything you must freeze a problem into a static **frame**. Saturate
  one and you can zero it out again by changing the frame — a fractal property.
- **Senior Engineer benchmark** (in-house): give an agent a real vibe-coded Proof
  codebase gone sideways and a layperson-style "rewrite from first principles"
  prompt; grade against two human-senior-engineer rewrites. GPT-5.5 scored 62/100
  best run (~30 pts above Opus 4.7; best when using an Opus-4.7 plan). Human
  seniors score high-80s/low-90s.
- The 62 measures the model *inside a chosen frame* (a particular prompt). Vary
  the prompt and the score moves — strip the hints ("first principles",
  "document collaboration", "invariants") and it drops; replace it with "solve
  all the errors that keep popping up" and it nears zero; add filenames/check-your
  -work instructions and it rises.
- As a frame saturates, the work inside it gets cheap → more people attempt it
  (e.g. casual first-principles rewrites) → most attempts are slop (1,000
  variables: rewrite now/later/never? scope? what to preserve? rollback? data?)
  → experts get pulled in → their judgment defines the next, harder frame → the
  model climbs that too. **The cycle repeats.**
- **GDPval** shows the same: impressive scores (GPT-5 ≥ humans 40.6% of tasks;
  Opus 4.1 49%) rest on prompts carrying an *enormous* amount of pre-loaded human
  framing ("smuggled intelligence"). The hard human work is done before the model
  begins.

## Zeno's Paradox of AI

Humans are the tortoise with a head start (millions of years of evolutionary and
cultural learning); AI is Achilles, fast and tireless, nipping at our heels.
Unlike the original paradox — where the tortoise sits still on a fixed track and
calculus proves Achilles catches up — **the human tortoise doesn't sit still.**
Each time the model closes a gap, the human opens a new one: the gap is not being
subdivided, it is being *regenerated*. (The redux: the model "wins" the race you
set, then turns back to you — cursor blinking, waiting for the next prompt.)

## AGI, Frames, and Agency

- **Operational definition of AGI:** it arrives when it makes economic sense to
  keep an agent running *continuously* — learning and re-choosing frames 24/7.
  We're not there (even always-reachable systems aren't producing tokens
  constantly).
- **The frame is not the framer.** Even an AGI that fluidly chooses frames does so
  in pursuit of a goal/reward/signal *someone* set. Any list of frames — even a
  complete one — is inert without a framer one level up to pick which matters now.
  The category error behind the panic: confusing the frame (or whatever climbs it)
  with the framer.
- **Agents without agency.** Distinguish *agency* (acting independently, wanting
  for oneself) from *agent* (acting on behalf of another). AI is purely the
  latter; the whole industry pours billions into making them better at executing
  *our* goals. A toddler is worse at every measurable task yet far ahead in one
  way: the toddler **has ends** — invents games, turns the world into experiments,
  not waiting for a prompt. Model helpfulness/compliance is fundamentally at odds
  with self-directed agency, so the gap persists even as capability rises.

## Scope Caveat (author's own)

The claim is *not* "AI creates more work for all jobs." Every's visibility is into
expert-level knowledge work, which is already being disrupted as companies
reorganize. The structural claim: regardless of your job, there is a form of work
that stays ahead of the models — using them on *today's* problems as you see them.

## Key Data Points (for citation)

| Figure | Value |
|---|---|
| AI share of CEO's email replies | ~95% (over several weeks) |
| Every headcount | ~30 |
| Fin (CS agent), sample week | in 65% of 202 convos; closed 81 solo (40.1% of actionable) |
| PowerPoint automation cost | 24 skills + 18 scripts, $62/deck |
| OpenClaw PRs by 2026-05-16 | 44,469 total (12,430 since Apr 1; 3,990 since May 1) |
| Kubernetes PRs, all of 2022 | 5,200 |
| Senior Engineer benchmark | GPT-5.5 best 62/100; ~30 pts > Opus 4.7; humans high-80s/low-90s |
| GDPval (≥ human) | GPT-5 40.6%; Opus 4.1 49% |
| Calif macOS M5 kernel exploit | first public, in 5 days (via Mythos Preview) |
| Humanity's Last Exam | low single digits → ~44% in a year |
| GDPval (frontier vs human work) | ~85% |
| METR (early Claude Mythos) | 80% success on ~4-hour expert tasks |

## Footnote Index (paraphrased)

1. Anthropic's chart: theoretical task share LLMs could do (blue) vs. observed
   Claude usage (red), by occupation — from Anthropic's labor-market-impacts work.
2. Shipper's 2023 piece, *"The Knowledge Economy Is Over. Welcome to the
   Allocation Economy."*
3. The two modes: agent employees (async delegation) vs. human-agent
   collaboration (shared operating systems).
4. As models commoditize yesterday's competence, the value of *situated taste* —
   context, judgment, live problem-fit — rises.
5. When work is abundant and alike, the work that doesn't fit the pattern becomes
   the rare, valuable, high-status thing.
6. GPT-5.5 scored best when using a plan made by Opus 4.7 (a better planner);
   prompt tuning narrowed but didn't close the gap.
7. "Behavior by itself" isn't a thing — cf. Heisenberg: particles are "nature
   exposed to our method of questioning." Same for models.
8. Labs could bake such prompts into harnesses and train models toward them, but
   the gap still reappears one level up.
9. Hill-climbing = improving by trial and feedback toward a clear target.
10. Each model saturates the current benchmark, the frame shifts, the cycle
    repeats.
11. Zeno's original paradox is resolved by calculus (infinite shrinking steps sum
    to finite time) — but only because the tortoise sits still; the AI version
    differs because the human keeps moving the gap.
12. Thought experiment: even a complete enumerated list of all frames is inert
    without a framer to sort and choose among them.
13. The Coda story (the man who noted where he put his clothes, then couldn't find
    *himself*) is from Martin Buber, *The Way of Man* — "And that is how it is
    with us."

## Why This Matters for Ubundi Agent Mode

The essay is the inspiration source for this repo's pattern. The operational
takeaway the standard is built around: **a human frames the problem, the agent
executes against good context, an expert reviews, and the learning is saved so it
compounds.** That loop is the "human sandwich" plus the systems-building response
to abundance — exactly what Agent Mode layers are meant to make faster and safer.
See [`docs/standard.md`](standard.md) and [`docs/every-pattern.md`](every-pattern.md).
