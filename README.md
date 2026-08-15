# Hi, I'm Shrey 👋

CS student at the National University of Singapore, currently building low-latency systems and working on Source Academy's teaching tools.

📍 Singapore &nbsp;·&nbsp; ✉️ [shreyjain5132@gmail.com](mailto:shreyjain5132@gmail.com) &nbsp;·&nbsp; 🔗 [LinkedIn](https://linkedin.com/in/shreyjain5132)

---

### 🔭 Currently

- **Teaching Assistant**, CS1101S Programming Methodology I — NUS School of Computing (Aug–Dec 2026)
- Advisor/consultant for future Source Academy contributors, following my internship there

### 💼 Experience

**Software Engineering Intern, NUS School of Computing — Source Academy** (May–Jul 2026)
Supervised by Prof. Martin Henz. Source Academy is the open-source programming environment and learning platform used by introductory CS courses at NUS.

- **Stepper** (steps through programs line-by-line with per-step explanations) — fixed a backlog of outstanding issues and bugs found through extensive testing, then migrated it off a JavaScript-only implementation onto the new Conductor framework via language-agnostic runner-side and host-side plugins. Used that to ship Python support, going beyond feature parity with complex-number support and per-step cumulative output display.
- **Data visualiser** (renders box-and-pointer diagrams of data structures) — migrated from a JavaScript-only implementation to Conductor and added Python support.
- Across 8 repositories: 36 merged PRs, 15 issues resolved, 9 issues filed, 33 PRs reviewed.

### 🚀 Projects

**O(1) Exchange** — limit order book and matching engine
*NUS Orbital 2026, Apollo (Advanced) level, team of 2 — owned the matching engine internals*
- Replaced a `std::map` order book with an O(1) hierarchical bitmap price index using hardware count-trailing-zeros instructions, giving constant-time best bid/ask lookup independent of book depth.
- Eliminated per-order heap allocation with a pre-allocated order pool and replaced hash maps with contiguous vectors, laying out structures for cache-line locality and adding branch hints on the matching hot path.
- Cut wire overhead on the order-entry path by moving the WebSocket protocol from JSON to Simple Binary Encoding.

**[cls](https://github.com/Shrey5132/claude-session-manager)** — global session manager for Claude Code
Merges Claude Code's per-directory session lists into a single view, adds a recoverable trash for sessions, and can resume or start new sessions from any working directory.

### 🛠️ Languages & Tools

Java · C · C++ · JavaScript · TypeScript · Python &nbsp;|&nbsp; Git · GitHub
