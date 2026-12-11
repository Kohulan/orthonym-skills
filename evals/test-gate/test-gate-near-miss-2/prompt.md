---
description: A CI job killed for memory is an infrastructure problem, not a flaky test for test-gate.
tags: [test-gate, near-miss]
max_turns: 20
allowed_tools: [Skill, Read, Glob, Grep]
---

Our test job in GitHub Actions gets killed now and then with exit code 137 halfway through the suite. How do I give the runner more memory, or split the job so it fits?
