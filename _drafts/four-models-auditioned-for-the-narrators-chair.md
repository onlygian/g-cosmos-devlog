---
layout: post
title: "Four models auditioned for the narrator's chair. The winner was the boring one."
---

I have a second plugin besides G-Forge. It's called [Alter-G](https://github.com/onlygian/Alter-G) — a narrative engine: you play a character inside a world whose hidden truth is written and sealed *before* you arrive, a world that lies to you fairly and remembers everything. It ran on Claude, and Claude ran it beautifully. Then I asked the obvious G-Cosmos question: can my 22GB mini-PC run it with no Claude at all?

Two days later the answer is yes — and getting there was the most honest stress test the harness thesis has had so far.

## The port took an afternoon. The invariants took a design decision.

Alter-G's rules exist to keep the fiction fair: the truth file is fixed before play; the component that voices a character *physically cannot* read the truth; canon is append-only. Inside a Claude plugin these are enforced with agent tool-grants and hope. In the native port, they're properties of the code path: the voice call's prompt is built from a character dossier and nothing else — there is no line of code that could pass it the truth. Canon appends are git commits; the sealed truth is a commit named `op 001 truth sealed`. The plugin's own playtest audit once found that "append-only canon" had zero enforcement (the workspace had no commits at all). Now the enforcement is the version control.

Fittingly, my first run reproduced that exact finding: every commit silently failed because the machine had no git identity. The claim held only because nothing tested it. Twenty minutes into the port, the port had already re-taught me the project's oldest lesson.

## The audition

The first sittings worked but read flat. My playtest note said "eons away from the quality Claude got me used to," and a scouting pass put a number on the feeling: the resident generalist scores **663 Elo** on a creative-writing leaderboard — 118th of 130. Great at logic, writes like a filing cabinet. So I auditioned writers. Four of them.

**Candidate one**, a community roleplay finetune, produced striking prose in a quick probe. In the actual pipeline — long structured context, strict rules — it answered a scene request with a JSON object containing fields like `"new_pun"` and `"new_foil"`. Not prose *about* the scene. Metadata.

**Candidate two**, another respected finetune, hallucinated its own beat structure, made a character vanish mid-scene for drama, and then fell out of the fiction entirely: *"Assistant: Greetings! How may I assist you today?"* In the middle of a cold-war archive.

Both share a lineage: they're tuned from the *base* model, not the instruct model. Tuning from base throws away the entire official post-training — the instruction-following spine — and replaces it with short-context roleplay chat. Which is exactly what the failures looked like: fine for three paragraphs, total collapse at working context length. That's now a logged class verdict: base-derived tunes don't get auditioned here anymore.

**Candidate three** was already on my fleet — the agentic executor, a reasoning hybrid that scores a healthy 1122 on the same leaderboard. It leaked its chain of thought into the player's page. Literally: *"Final check on banned tics… Let's assemble the final output ensuring I don't include my internal monologue"* — printed as the story, stray `</think>` tag included. A magnificent instruction-follower whose thinking is the wrong shape for a live prose channel.

**Candidate four** was the boring pick: the official instruct release of a 30B mixture-of-experts, untouched by any community tune, non-thinking by design. It wrote *"The quiet outside was not absence — it was held breath,"* gave a tired colleague a tremor in his left hand instead of an emotion label, and — this is the part I care about — **its own auditor sub-agent rejected its own narrator's drafts twice** for revealing more than the player had earned, and the redrafts shipped clean. The governed pipeline caught and corrected its own model. On a mini-PC. That's the thesis, working.

The lesson costs one sentence: *official post-training is the load-bearing ingredient; taste is negotiable, discipline is not.*

## The machine had opinions too

Between candidates two and four, the box OOM-killed its own model server five separate times, each a different way: two models transiently coexisting during a swap inside one memory cgroup; one model alone creeping past the cap under multi-slot load; a client giving up mid-swap while the server finished fine. Every failure became a rule — swaps are now explicitly serialized (unload, wait until the API *confirms* it's gone, wait for memory to settle, then load), the cgroup cap got raised with the measurement written next to the decision, and there's now a number for the largest model file this workload can carry. None of that was on any roadmap. All of it is exactly the scheduler knowledge the future kernel needs, paid for in advance by a game.

## The best bug was the one that spoiled my own game

My first real campaign opened with the narrator telling me — page one — that my aide had altered the schedule and the strike was at 8 a.m. The truth file, dumped into the opening by the worldbuilder. I'd written a rule against it. The model ignored the rule.

The fix wasn't a better-worded rule. It never is. It's another auditor: a concealment check that reads the player-facing pages *against* the sealed truth and scrubs what leaks, letting a hidden thing survive only as a shadow — an oddity you can choose to pull. The next commission opened with a package that "had been rerouted to his route" for no stated reason and a signature "smudged at the tip." Nothing named. Everything promised.

That's the same finding as the feasibility study's, from a different direction: don't ask a model to behave. Audit it.

## Where this goes

The engine now runs two models per sitting — the logician builds and verifies the world, the writer performs it — with exactly two model swaps, both owned and serialized. There's a browser terminal on the LAN so I can play from the couch, which is to say: playtesting throughput went up, and playtesting is the real evaluation harness here.

And there's a bigger thread. The campaign record is plain, append-only Markdown — vault-shaped. The embedding model is the one component that's always resident, so retrieval is the only free sub-agent on the machine. Replace the engine's brute-force context assembly with retrieval-compiled, verified prompts and you get the OS's context engine, prototyped inside a game with a player who feels every regression immediately. The game is becoming the proving ground for the OS that will run the game.

More when the next thing breaks. Something always does, and that's the good part.
