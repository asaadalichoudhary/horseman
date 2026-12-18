---
name: horseman
description: Refine code with a personal collection of engineering skills. Use when the user says "horseman", "refine this", "remove sloppy code", "clean this up", "improve the architecture", or asks to simplify, tighten or harden code before it ships.
---

# Horseman

Work out which job the user wants: remove sloppy code, improve the architecture, or refine a change before it ships. If they say "refine with horseman" with no more detail, do all three in that order on the current diff, or on the files they name.

Most of these skills can't be loaded with the Skill tool. Open each linked `SKILL.md` with Read and follow it. Before you follow one that uses Cursor names, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session.

While you edit, follow [the coding guidelines](../astack/SKILL.md): state your assumptions, keep it simple, change only what the task needs, and finish against a check you can run.

## Remove sloppy code

For a diff or files that feel bloated, over-commented, or full of workarounds.

1. [no-comments](../no-comments/SKILL.md): spawns the `horseman:comment-sicko` agent to hunt down needless comments, dead paths and workaround code, then fixes the findings you accept.
2. [principle-subtract-before-you-add](../principle-subtract-before-you-add/SKILL.md) and [principle-laziness-protocol](../principle-laziness-protocol/SKILL.md): delete dead code, redundant validators and needless layers first, and keep the diff small.
3. [principle-minimize-reader-load](../principle-minimize-reader-load/SKILL.md): inline wrappers that only forward, and shrink how much state a reader has to track.
4. [correct](../correct/SKILL.md): when the same sloppy pattern keeps coming back, make it impossible with architecture, types or a lint.

## Improve the architecture

For code that's hard to change, test or navigate.

1. If you don't yet know what the code does or why it's shaped that way, start with [how](../how/SKILL.md) and [why](../why/SKILL.md).
2. [improve-codebase-architecture](../improve-codebase-architecture/SKILL.md): scans for shallow modules, proposes refactors that deepen them, then works through the one the user picks.
3. [codebase-design](../codebase-design/SKILL.md): the shared vocabulary for that work (module, interface, depth, seam, adapter).
4. [architect](../architect/SKILL.md): sketches types, signatures and module boundaries before any code is written.
5. [domain-modeling](../domain-modeling/SKILL.md) and [principle-model-the-domain](../principle-model-the-domain/SKILL.md): name the domain, and record decisions as ADRs.
6. [principle-type-system-discipline](../principle-type-system-discipline/SKILL.md) and [principle-boundary-discipline](../principle-boundary-discipline/SKILL.md): make illegal states unrepresentable, and keep validation at the system's edges.

## Refine before it ships

For a change that works but hasn't been checked hard yet.

1. [code-review](../code-review/SKILL.md): reviews the change against the repo's standards and against what was asked for.
2. [blast-radius](../blast-radius/SKILL.md): finds what the change could break elsewhere, and proves it by running code.
3. [interrogate](../interrogate/SKILL.md): adversarial review, where a finding only counts if a run proves it.
4. [test-first](../test-first/SKILL.md) or [tdd](../tdd/SKILL.md): pin the behaviour with a test before you change it.
5. [principle-prove-it-works](../principle-prove-it-works/SKILL.md): check the real result before you call it done.

## Everything else

Every skill in the collection runs as `/horseman:<name>`. A few more worth knowing: [diagnosing-bugs](../diagnosing-bugs/SKILL.md) for hard bugs, [grill-me](../grill-me/SKILL.md) to stress-test a plan, and [poteto-mode](../poteto-mode/SKILL.md) for long, rigorous runs. The [README](../../README.md) lists the rest.
