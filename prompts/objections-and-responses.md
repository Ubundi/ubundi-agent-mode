# Objections And Responses — Ubundi Agent Mode

Pressure-test the standard before recommending it. Strongest objection first, then the repo-grounded answer, then what stays open.

## "Isn't this just `AGENTS.md` by another name?"

**Objection:** teams already write `AGENTS.md`/`CLAUDE.md`. This looks like the same thing relabeled.

**Response:** `AGENTS.md` makes a repo safe to *edit*; Agent Mode makes a surface's *meaning* usable. A repo can be perfectly coding-agent-readable and still be useless as context for an employee's, customer's, or reader's agent. That split is claim 1 in `claims.md` and the load-bearing idea of the whole standard.

**Open:** the exact boundary between a repo's coding contract and its context layer is still a judgment call per repo.

## "Won't this turn every doc into a heavy companion repo?"

**Objection:** the overhead will metastasize — soon every note has a `claims.md`.

**Response:** the weight classes (L1–L4) exist precisely to prevent this. Default is L1 (an inline Agent Card); you promote only when reuse, stakes, or public travel justify it. "Making every note a Level 3 kit" is named as a failure mode in `docs/standard.md`.

**Open:** the repo relies on author discipline to actually default to L1; nothing enforces it.

## "Agents can already read a repo or PDF. Why add a layer?"

**Objection:** modern agents extract claims and sources on their own.

**Response:** they can, but they infer freshness, boundaries, and "don't answer from this alone" poorly, and they re-derive the same context every time. The layer routes them to the right claim, the live source for current-state values, and the objections — cheaper and more reliable than re-inference. The north-star test (claim 8) is the bar: beat the artifact pasted alone.

**Open:** as base models improve, the marginal value of thin layers may shrink; the durable value is boundaries and live-source routing, not summary.

## "Could this leak private context?"

**Objection:** concentrating a surface's meaning into a few extractable files makes leaks easier.

**Response:** true, and it is treated as a first-class risk. Exposure class is inferred from where the layer lives, the layer stays inside that class, and external-facing output must not reproduce client/cost/commercial detail. See `docs/standard.md` → Audience, Access, and Exposure.

**Open:** the guidance is prose, not tooling — a careless author can still over-share.
