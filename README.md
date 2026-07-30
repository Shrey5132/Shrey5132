# Shrey Jain

Computer Science undergraduate at the **National University of Singapore** (BComp Hons, 2025–2029).
I like the layer where performance meets correctness — low-latency systems, language tooling, and
the internals of things most people treat as black boxes.

Singapore · [LinkedIn](https://www.linkedin.com/in/shrey-jain-bab5b81aa/) · shreyjain5132@gmail.com

---

## Open source — Source Academy

Through summer 2026 I worked on [Source Academy](https://github.com/source-academy) under
[Prof. Martin Henz](https://www.comp.nus.edu.sg/~henz/) — the open-source programming environment
used by NUS's introductory Computer Science courses.

**36 merged pull requests across 8 repositories**, plus 33 reviews of other contributors' work.

Most repositories on this profile are forks used to stage that work; the merged results live upstream:

| Contribution | Upstream PRs |
|---|---|
| **Python stepper** — `PythonStepperEvaluator` for Python §1/§2 in the Conductor plugin framework, with `breakpoint()` debugger support, per-step cumulative program output, complex-number support and runtime error reporting | [py-slang](https://github.com/source-academy/py-slang/pulls?q=is%3Apr+author%3AShrey5132) |
| **Data visualiser** — rebuilt for Conductor end to end: shared wire-format package, runner plugin, host plugin, tree classification, per-argument reference allocation | [plugins](https://github.com/source-academy/plugins/pulls?q=is%3Apr+author%3AShrey5132) |
| **Frontend integration** — dynamic web-plugin loading, sublanguage-scoped tab lifecycle, tab-ownership handling | [frontend](https://github.com/source-academy/frontend/pulls?q=is%3Apr+author%3AShrey5132) |
| Evaluator registration and plugin metadata resolution | [language-directory](https://github.com/source-academy/language-directory/pulls?q=is%3Apr+author%3AShrey5132) · [plugin-directory](https://github.com/source-academy/plugin-directory/pulls?q=is%3Apr+author%3AShrey5132) |
| Stepper correctness fixes; Scrabble module migration | [js-slang](https://github.com/source-academy/js-slang/pulls?q=is%3Apr+author%3AShrey5132) · [modules](https://github.com/source-academy/modules/pulls?q=is%3Apr+author%3AShrey5132) |

---

## Projects

### [cls](https://github.com/Shrey5132/claude-session-manager) · Python

A global session manager for Claude Code. Its `/resume` picker only shows sessions for your current
directory, and nothing in it actually deletes. `cls` gives you one merged list across every project,
a recoverable trash, and a `--resume` that works from anywhere — including reclaiming sessions still
held by a live background process, without touching ones open in an interactive terminal.

### O(1) Exchange · C++17 · *NUS Orbital 2026, Apollo level* · private repository

A limit order book and matching engine, built with one teammate. I owned the engine internals:

- an **O(1) hierarchical bitmap price index** using hardware count-trailing-zeros instructions, so
  best bid/ask lookup is constant time regardless of book depth
- a pre-allocated order pool replacing per-order heap allocation, contiguous vectors in place of hash
  maps for cache-line locality, and branch hints on the matching hot path
- a move from JSON to **Simple Binary Encoding** on the order-entry path
- the original `std::map` implementation retained as a runtime-switchable baseline, with throughput
  and latency benchmarked against it under synthetic order bursts

---

## Currently

Teaching Assistant for **CS1101S Programming Methodology I** at NUS School of Computing.

## Stack

**Languages** — C++ · TypeScript · JavaScript · Python · Java · C
**Tools** — CMake · React · Redux · Jest · Boost.Beast · GitHub Actions · Git
