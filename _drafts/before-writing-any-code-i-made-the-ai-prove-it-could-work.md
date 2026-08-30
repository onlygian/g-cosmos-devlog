---
layout: post
title: "Before writing any code, I made the AI prove it could work"
---

I'm building an operating system for AI-assisted development. Not a model, not a wrapper — the *harness*: the events, context management, tool access, quality gates, and memory that sit around models and make them useful. The models become drivers. Some of them run on a 22GB mini-PC next to my desk; one of them is Claude. The system shouldn't care which.

The premise comes from a plugin I published called [G-Forge](https://github.com/onlygian/G-Forge): governance, decomposition, verification and context discipline make weak models punch far above their raw capability. Don't make the model smarter — make the system smarter about using it. G-Forge proved the process works when Claude runs it. G-Cosmos asks the harder question: does the *process* carry the intelligence, or was it Claude all along?

That question is falsifiable, and I intend to falsify it properly: the same project, built three ways — governed local models, bare local models, and Claude — measured on the same instrument. v1.0.0 of G-Cosmos is reserved for that verdict, whichever way it goes.

But before any of that, before a single line of kernel code, I commissioned a feasibility study. Fresh session, top model, one instruction: analyse the published plugin against the actual machine and *report honestly on what is achievable*.

## How the study was run

Five analysts worked in parallel, each on one slice: the model evaluation data, the plugin's 38 skills, its 19 agents, the machine's physical limits, and the target scope. Then — this is the part I care about — two more agents were dispatched with a single job: **refute the study's two most important claims.** Not check them. Refute them.

Both came back with kills.

The first claim said the hard judgment work clusters in six identifiable "gate" skills. Wrong — an independent read of seven *different* skills found the same judgment threaded through planning, intake, and alignment. You can't quarantine the hard part.

The second claim said structured output was "essentially solved" for local models, because every model tested emitted well-formed tool calls. Also wrong, and the refutation was brutal: the tests were n=1 on maximally easy prompts, one of the three "passing" models had already been retired from the fleet, and my own records showed another one failing the very next difficulty level — it re-fired a side effect after being told the action already succeeded. The corrected claim: a thin, encouraging signal. Nothing more.

Both corrections are in the committed report, with an appendix recording what got refuted. If the system only wrote down its wins, none of this would be worth reading.

## What the study actually found

The headline surprised me: **most of the plugin isn't AI work at all.** Two independent samples of its ~280 operations agreed that roughly two-thirds are deterministic — file checks, git plumbing, template filling, if-this-then-that routing. All of it currently written as prose instructions that a very capable model interprets, because inside a Claude Code plugin, prose is the only executable format.

A native OS doesn't have that constraint. So the verdict, in three words: **compile, don't translate.** The mechanical two-thirds becomes ordinary code. The middle slice (~15%) runs on small local models — but only inside grammar-enforced output formats, because the observed failure modes are exactly the ones grammar enforcement kills. And the genuinely hard core — adversarial review, planning judgment — either stays on Claude or gets settled by the three-way test itself.

One more finding earned its own design rule. Two models, asked for a cache with O(1) operations, both silently delivered O(n) — behaviorally correct, requirement violated, no mention of the tradeoff. That's the characteristic failure of small models: not being wrong, but being *quietly* wrong. So the kernel's gates will never ask a model whether its work is correct. They'll parse it, run it, test it, measure it.

## The uncomfortable parts

The study also said things I'd rather not have heard. No model in my fleet can currently be certified for any kernel role — the evidence is too thin, and the everyday model has zero data on the two capabilities that matter most. The machine's physics force a scheduler redesign: parallel agents only exist inside one loaded model; everything else serializes through 30–60 second swaps (and a measured 191-second cold start says even that number was optimistic). And the control arm of my own experiment — bare local models, no governance — was scoped nowhere. I'd designed a test I couldn't run.

All of it went into the roadmap the next day. The evidence gaps became scheduled measurements. The missing control arm became a deliverable. The verdict instrument got pulled from last place to fifth.

That's the whole point of this project, applied to itself: the system is only as trustworthy as its willingness to document what it can't do yet. More of that here as it happens.
