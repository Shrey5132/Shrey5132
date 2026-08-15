SHREY JAIN
Singapore | WhatsApp/Telegram: +91 90518 88421 | shreyjain5132@gmail.com | github.com/Shrey5132 | linkedin.com/in/shreyjain5132

EDUCATION
National University of Singapore
Aug 2025 – May 2029 (expected)
Bachelor of Computing (Honours) in Computer Science | GPA: 4.50 / 5.00
The Shri Ram School, Moulsari
Apr 2018 – May 2025
Indian School Certificate (ISC)

EXPERIENCE
Software Engineering Intern at NUS School of Computing working on Source Academy
May – July 2026
Supervised by Prof. Martin Henz
Source Academy is the open-source programming environment and learning platform used by introductory CS courses at NUS. 

-Worked on the stepper — a tool used to step through programs line-by-line with per-step explanations: It was previously hardcoded for JavaScript programs in the frontend. After fixing the outstanding issues, I did extensive testing and found and fixed several issues that had gone unreported. Next, the stepper had to support Python programs. I migrated the stepper to the new Conductor framework, which involved creating language-agnostic runner-side and host-side plugins. This improved the code modularity and extendibility (to new languages and hosts) of the stepper. I then implemented support for Python, and went beyond feature parity for the Python stepper — implementing complex-number support and per-step cumulative program output display.

-Worked on the data visualiser — a tool used to render box-and-pointer diagrams of data structures: It was previously hardcoded for JavaScript programs in the frontend. I migrated it to the Conductor framework in a similar way to the stepper and implemented support for Python.

Overall: I authored 36 merged PRs, resolved 15 issues, filed 9 issues, and reviewed 33 PRs from colleagues and Prof. Henz across 8 repositories of Source Academy.

After the internship, Prof. Henz appointed me as an advisor/consultant for future Source Academy contributors.

Teaching Assistant for CS1101S Programming Methodology I at NUS School of Computing
Aug – Dec 2026

PROJECTS
O(1) Exchange — limit order book and matching engine
May – Aug 2026
NUS Orbital 2026 | Apollo (Advanced) level | Team of 2 — owned the matching engine internals
-Replaced a std::map order book with an O(1) hierarchical bitmap price index using hardware count-trailing-zeros instructions, giving constant-time best bid/ask lookup independent of book depth.
-Eliminated per-order heap allocation with a pre-allocated order pool and replaced hash maps with contiguous vectors, laying out structures for cache-line locality and adding branch hints on the matching hot path.
-Cut wire overhead on the order-entry path by moving the WebSocket protocol from JSON to Simple Binary Encoding.

cls — global session manager for Claude Code
Jul 2026
Command-line tool that merges Claude Code's per-directory session lists into a single view, adds a recoverable trash for sessions, and can resume and start new Claude Code sessions from any working directory.

TECHNICAL SKILLS
Languages: Java, C, C++, JavaScript, TypeScript, Python
Frameworks & Tools: Git, GitHub
