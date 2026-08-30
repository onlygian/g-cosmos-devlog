---
layout: post
title: "The theory: it was never about the model"
---

I have a theory, and I've decided to find out whether it's true or just flattering.

**The theory: governance, decomposition, verification and context discipline make weak models punch far above their raw capability.** Put differently — most of what looks like model intelligence in AI-assisted development is actually *system* intelligence: breaking work into verifiable pieces, feeding each piece exactly the context it needs, checking artifacts instead of trusting claims, and writing everything down so nothing depends on a model's memory. Don't make the model smarter. Make the system smarter about using it.

## Where the curiosity comes from

I spent months building [G-Forge](https://github.com/onlygian/G-Forge), a Claude Code plugin that wraps development in exactly that discipline: plans decompose into atomic tasks, parallel agents execute them, adversarial reviewers gate every merge, nothing commits without a sign-off bound to the exact reviewed code. It works. It catches real defects daily — including its own, including mine.

But G-Forge has a confound the size of a data center: it runs on Claude. When the process performs well, I can't tell how much credit belongs to the process and how much to the frontier model executing it. Maybe I built a genuinely clever harness. Maybe I built an elaborate picture frame around a very good painter.

That ambiguity is the itch. I don't want to believe my own theory — I want to *measure* it.

## What I'm building to test it

**G-Cosmos: the harness as an operating system.** Claude Code is a harness — event loop, context management, tool bus, permission gates, memory — but it's one vendor's harness with their models welded in. I'm inverting that: the harness becomes an OS I own, and models become drivers. Some drivers are small open models running on a 22GB mini-PC beside my desk. One driver is Claude, reached headlessly. The kernel shouldn't care which is plugged in.

The machine matters to the story: soldered RAM, no GPU upgrade path, 35GB/s of memory bandwidth — permanently, deliberately modest. If the theory only holds with frontier-scale compute, it isn't the theory I stated. The constraint is the experiment.

And there's a second layer to the test that I find genuinely funny: **the plugin is governing the construction of its own successor.** Every plan, every review, every commit of G-Cosmos runs through G-Forge's process. If the process is real, it should be able to build the thing that replaces it.

## How it gets proven — or broken

One benchmark project, taken from brief to plan to execution to review, three ways:

- **Arm A — governed local.** The G-Cosmos kernel, local models only, no Claude anywhere. *The claim.*
- **Arm B — bare local.** The same models, the same task, governance switched off. *The control.*
- **Arm C — Claude.** The same task through the Claude-backed path. *The ceiling.*

The theory survives only if arm A clears quality gates that arm B fails, **and** lands materially closer to C than to B — on measured instruments: completion, tests passed, retries, tokens, wall-clock, escalation rate. Running without Claude at all is merely the entry condition; the three-way comparison is the verdict.

Version 1.0.0 of G-Cosmos is reserved for that result. Not for a feature. For the answer.

## What I'm not claiming

I'm not claiming small models are secretly as good as frontier models — they're not, and my own evaluations keep documenting exactly how they fail (my favorite so far: asked for a cache with O(1) operations, two different models silently delivered O(n) and mentioned nothing). I'm not claiming the harness eliminates the need for strong models — early evidence suggests adversarial review and planning judgment may be exactly where they stay irreplaceable. And I'm not promising the theory survives. A null result — governance turns out to be mostly frame, little painting — is a real possible outcome, and it will get published here with the same care as a win.

That's the deal I'm making with this devlog: the work in public, the measurements as they land, the theory held loosely and tested hard. If I'm wrong, at least I'll be wrong in writing.
