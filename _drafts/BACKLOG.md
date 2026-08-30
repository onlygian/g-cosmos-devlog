# Post backlog

Candidate entries with the angle and the evidence each one rests on. Not published;
`_drafts/` is never rendered. Move to `_posts/YYYY-MM-DD-slug.md` to publish.

## Written, awaiting review
- **the-theory-a-harness-os** — the thesis and the three-way verdict design.
- **before-writing-any-code-i-made-the-ai-prove-it-could-work** — the feasibility study,
  including the two claims its own refuters killed.
- **four-models-auditioned-for-the-narrators-chair** — the Alter-G port + writer audition
  arc, end to end. Longest and most narrative of the three.

## Candidates from the 2026-08-28/30 Alter-G sessions

1. **"Don't ask the model to behave. Audit it."**
   The strongest single idea of the whole arc, and it generalizes past AI: three times a
   prompt rule failed and a checking sub-agent fixed it — the protagonist-agency rule, the
   ledger's HOLD verdicts, and the concealment gate that stopped the engine spoiling its
   own mystery on page one. Evidence: the leaked opening vs. the scrubbed one, side by
   side. Audience: anyone building on LLMs. Probably the best standalone piece.

2. **"The invariant you can't enforce is a wish"**
   Alter-G's rule that the character-voice component cannot read the truth file. In the
   plugin it was a tool-grant plus hope — and a safeguard trip once routed around it. In
   the native port it's the absence of a code path. Companion beat: the plugin's own audit
   found "append-only canon" had zero enforcement, and the port reproduced that failure in
   its first hour (commits silently failing, no git identity). Audience: engineers,
   security-minded readers.

3. **"Five OOM kills in one afternoon, and what each one taught the scheduler"**
   Pure systems writing. Swap overlap inside one cgroup; a single model creeping past the
   cap under multi-slot load; a client timing out mid-swap. Each became a rule: serialize
   swaps, verify the unload actually happened, raise the cap with the measurement written
   beside the decision. Frame: constraints as a design teacher; this is scheduler R&D paid
   for by a game. Audience: local-LLM/homelab crowd — likely the best "front page of a
   forum" candidate.

4. **"Base or instruct: the one lineage question worth asking a finetune"**
   The tight technical version of the audition, stripped of narrative: two community RP
   tunes derived from a *base* model collapsed at working context (JSON instead of prose;
   a chatbot persona surfacing mid-scene), while the untouched official instruct release
   held every governed role. Includes the class verdict and the re-audition criteria.
   Audience: practitioners choosing local models. Most immediately *useful* post.

5. **"The game is the proving ground for the OS that will run it"**
   The strategic piece: Alter-G as first tenant of the future context engine — the
   campaign record is already vault-shaped, retrieval is the only free sub-agent on this
   machine, and `build_context(role, state)` is the declared seam. Best written *after*
   Luna exists, so it can show the before/after instead of promising it.

6. **"A producer's notes on shipping with unreliable collaborators"**
   The career-adjacent one: AAA production practice (scope cuts, kill criteria, evidence
   gates, playtest loops) applied to orchestrating models. Risky if it drifts into
   self-promotion; strong if it stays concrete — every claim anchored to a decision
   actually made in the logs. Best written last, as a synthesis.

## Notes on sequencing
Publish the three finished drafts first, spaced out — cadence beats volume. #1 and #3 are
the strongest standalone candidates; #4 is the most linkable; #5 waits on Luna; #6 waits
on a body of work to synthesize.
