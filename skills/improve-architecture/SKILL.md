---
name: improve-architecture
description: Rank architecture debt, compare interface designs, and write an RFC.
---

Optional: if your harness supports it, make this skill user-invoked only (the frontmatter flag `disable-model-invocation: true` in some harnesses); it is a deliberate, rare request.

1. Scan the repo for shallow modules, drift zones, and untested areas. Rank the candidates and choose one.
2. Delegate 3 researchers in parallel, each designing a radically different interface for the candidate. Each returns its design as its final reply.
3. Compare the designs and choose one.
4. Return the RFC for the chosen design in the reply.

Done when the reply holds the RFC and names the rejected designs.
