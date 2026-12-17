# Shrey Jain

Singapore | [shreyjain5132@gmail.com](mailto:shreyjain5132@gmail.com) | [LinkedIn](https://linkedin.com/in/shreyjain5132)

CS undergrad @ NUS | Frontend and Plugins Head, [Source Academy](https://github.com/source-academy) | C++ trading systems

I am interested in solving challenging algorithmic problems, optimising code to abstraction-breaking levels, and understanding systems to their very core.

### Open-Source Contributions

As a **Project Intern at NUS School of Computing supervised by Prof. Martin Henz**, I worked on [Source Academy](https://github.com/source-academy), the open-source programming environment and learning platform used by introductory CS courses at NUS.

- **Stepper** (steps through programs line-by-line with per-step explanations) — fixed a backlog of outstanding issues and bugs found through extensive testing, then migrated it off a JavaScript-only implementation onto the new Conductor framework via language-agnostic runner-side and host-side plugins. Used that to ship Python support, going beyond feature parity by implementing complex-number support and per-step cumulative output display.
- **Data Visualiser** (renders box-and-pointer diagrams of data structures) — migrated from the JavaScript-only implementation to the Conductor framework and added Python support.

Overall: I authored 36 merged PRs, resolved 15 issues, filed 9 issues, and reviewed 33 PRs from colleagues and Prof. Henz across 8
repositories of Source Academy. These features are being used by the CS1101S cohort of 600+ students.

Work involved: TypeScript, UI/UX, React, Python

Following the internship, I was appointed as the **Frontend and Plugins Head** by Prof. Martin Henz to maintain the frontend and plugins repositories and guide incoming Source Academy contributors working in those repositories.

### Projects

**[Exchange Engine](https://github.com/Shrey5132/exchange-engine)** — C++20 TCP trading server and matching engine

Personal rebuild and extension of my Orbital project, focused on C++ networking and exchange internals.

- Built a single-threaded Boost.Asio server supporting multiple TCP clients, with a fixed 16-byte binary protocol, asynchronous networking, a UDP multicast trade feed and C++/terminal clients.
- Implemented price/time-priority matching, partial fills, cancellations, self-trade prevention and cash/share reservation and settlement, using preallocated order pools, FIFO price levels and hierarchical bitmaps for best-price lookup.
- Implemented batched TCP I/O and circular outgoing buffers, reducing 1,000-match final-reply latency from approximately 48 ms to 0.36 ms, with server-side handling taking 63 µs; benchmarked 944,000 placement/cancellation requests/s across 64 clients locally.

Work involved: C++, boost::asio sockets, low-latency, trading systems, benchmarking

**[O(1) Exchange](https://github.com/O-1-Exchange/o1-exchange-engine)** — limit order book and matching engine

NUS Orbital 2026 | Apollo 11 (Advanced) level | Team of 2 — owned the matching engine internals

- Replaced a `std::map` order book with an O(1) hierarchical bitmap price index using hardware count-trailing-zeros instructions, giving constant-time best bid/ask lookup independent of book depth.
- Eliminated per-order heap allocation with a pre-allocated order pool and replaced hash maps with contiguous vectors, laying out structures for cache-line locality and adding branch hints on the matching hot path.
- Cut wire overhead on the order-entry path by moving the WebSocket protocol from JSON to Simple Binary Encoding.

Work involved: C++, low-latency, trading systems

**[cls](https://github.com/Shrey5132/claude-session-manager)** — global session manager for Claude Code

Merges Claude Code's per-directory session lists into a single view, adds a recoverable trash for sessions, and can resume or start new sessions from any working directory.
