# horseman

My personal collection of the engineering skills I've found worth keeping, packaged as one Claude Code plugin. I use it to remove sloppy code, improve the architecture of our code, and refine changes before they ship.

## Use it

Say "refine this with horseman", or run `/horseman:horseman`. It works out which job you want and runs the right skills for it:

- **Remove sloppy code.** Strip needless comments, dead paths, workarounds and layers that only forward calls, and keep the diff small. Starts with `/horseman:no-comments`.
- **Improve the architecture.** Find shallow modules and deepen them, sketch types and module boundaries before writing code, and name the domain. Starts with `/horseman:improve-codebase-architecture` and `/horseman:architect`.
- **Refine before it ships.** Review the change, find what it could break elsewhere, attack it adversarially, and prove it works. Starts with `/horseman:code-review`, `/horseman:blast-radius` and `/horseman:interrogate`.

With no more detail, it does all three, in that order.

Every skill runs as `/horseman:<name>`. Some others worth knowing:

| Skill | Use it to |
|---|---|
| `diagnosing-bugs` | Work through a hard bug or performance regression |
| `test-first`, `tdd` | Pin behaviour with a test before changing it |
| `how`, `why` | Understand what code does and why it's shaped that way |
| `grill-me` | Stress-test a plan before building it |
| `to-spec`, `to-tickets`, `implement` | Turn a conversation into a spec, tickets, then code |
| `poteto-mode` | Run long, rigorous work with subagents and verification |

The full set is in [`plugins/horseman/skills`](plugins/horseman/skills), and there's a longer walkthrough in [`plugins/horseman/docs/guide`](plugins/horseman/docs/guide).

## Install

In Claude Code:

```
/plugin marketplace add asaadalichoudhary/horseman
/plugin install horseman@horseman
```

The repository is private, so the machine needs to be signed in to my GitHub account.

Optional: run `/horseman:setup` once to install the extra review, QA and shipping commands (`/review`, `/qa` and more). It needs Git and Bun 1.4.2 or later. Until it has run, horseman prints a one-line reminder at the start of each session.

## Licenses

The skills here are collected from open-source projects released under the MIT License. Their notices are in [THIRD_PARTY_LICENSES.md](plugins/horseman/THIRD_PARTY_LICENSES.md).
