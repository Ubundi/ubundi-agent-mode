# Claims — Ubundi Agent Mode

**Audience / access / exposure.** This repo is **public** (MIT, public GitHub). Intended agents are any reader's coding or research agent; assume they can clone or be pointed at the repo, and use the README setup prompt's fallback when they cannot. There is no private content and no live-state source here, so every claim below is durable markdown — nothing routes to an external system.

This is the claim map for the standard itself. The repo dogfoods its own Level 3 shape: read this before defending or applying the standard, pick the claim that matters for your question, then check the basis.

| # | Claim | Basis | Freshness | Strongest open question |
|---|---|---|---|---|
| 1 | "Agent-readable" splits into two different products: coding-agent-readable (edit the repo safely) and context-agent-readable (understand the meaning). | `docs/standard.md` → Core Distinction | Stable | Where exactly does a repo's `AGENTS.md` stop and its context layer begin? |
| 2 | Most surfaces need the *smallest* useful layer, not a full kit. Weight classes L1–L4 are progressive disclosure. | `docs/standard.md` → Weight Classes | Stable | When is promotion from L1 to L3 actually justified by reuse vs. premature? |
| 3 | Current-state values (cost, owner, status, count) route to the live source; markdown owns durable facts only. | `docs/standard.md` → Failure Modes; `examples/reference-implementation.md` describes the internal pattern background | Stable guidance; internal implementation is not public proof | How should a layer behave when the live source exists but the reader's agent cannot reach it? (see claim 5) |
| 4 | The agent layer must not answer from the human artifact alone, and must surface uncertainty rather than smooth it away. | `docs/standard.md` → Agent Use Rule, Review Standard | Stable | — |
| 5 | Audience, access, and exposure are inferred from where the layer lives; over-hedging is as much a failure as under-hedging. | `docs/standard.md` → Audience, Access, and Exposure | Added 2026-06-04; review before applying to public/private boundaries | — |
| 6 | The pattern generalizes Every's article companion to repos, PDFs, decks, docs folders, source packs, work papers, and company documents. | `docs/every-pattern.md`, `docs/format-guide.md`, `docs/artifact-chooser.md` | Stable | Which surfaces are *not* worth an Agent Mode layer at all? (see `docs/standard.md` → skip list) |
| 7 | If a surface has a frontend, Agent Mode should be discoverable from the human UI via a small persistent affordance. | `docs/standard.md` → Every-Shaped Companion Kit; `docs/format-guide.md` → Frontend Discovery Affordance | Stable guidance; implementation depends on the product shell | — |
| 8 | North-star test: artifact + Agent Mode layer should beat the artifact pasted alone. | `README.md`, `docs/standard.md` → Bottom Line | Stable | The repo only recently became its own worked example — the test is now demonstrable here, not just asserted. |

Read `sources/every-after-automation.md` only when you want the attribution and source basis. Use `prompts/objections-and-responses.md` before recommending the standard confidently.
