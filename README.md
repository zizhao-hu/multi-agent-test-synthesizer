# Multi-Agent Test Synthesizer

**Theme:** multi-agent
**One-liner:** Three specialized agents—one finds edge cases, one writes tests, one plays adversarial QA—debate each test's merit before a vote decides if it gets committed.

## Problem

AI-generated tests are either too happy-path or hallucinate impossible scenarios. Single-agent systems lack the adversarial pressure that makes human test review effective. You end up with 90% coverage on paper and production bugs that any skeptical reviewer would have caught.

## The sketch

Three agents per test generation cycle: **Scout** analyzes the code and proposes risky edge cases (nulls, race conditions, boundary math). **Builder** writes the actual test given Scout's spec. **Critic** tries to poke holes—does this test actually fail when it should, is the assertion too loose, would a trivial implementation pass? They submit written arguments. A fourth **Judge** agent reads the thread and scores each test 0-10; only 7+ gets merged. The CLI runs this loop in parallel across multiple functions, shows a live debate transcript, and writes a `tests/generated/` directory plus a markdown report of rejected tests with reasons.

## Why now

New models (Claude Opus 4.5, GPT-4.1) can actually follow multi-turn debate protocols without derailing. Structured outputs make the vote/score parsing reliable. Developers are skeptical of AI tests but would trust a system that shows its self-critique work.

## Demo surface

A terminal recording where you run `npx multi-agent-test-synth src/parser.ts` and watch three agents argue in real time about whether a unicode edge-case test is worth merging, followed by a pass/fail verdict and diff.

## Risks / honest take

Debate might just be expensive theater—three mediocre agents arguing doesn't beat one good prompt. If the tests pass CI but still suck, users will blame the tool louder than they'd blame raw codegen. Also risks generating miles of plausible-sounding discussion that obscures the fact none of the agents actually ran the code.

## Stack guess

TypeScript, Anthropic SDK (Claude Opus 4.5 for all agents), Vitest or Jest as the test framework target, structured output mode for vote parsing.

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-04-22. Theme: `multi-agent`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
