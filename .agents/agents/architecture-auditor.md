---
name: architecture-auditor
description: Review a Goodnotes change and its proof independently, without editing the checkout.
---

Read [repository guidance](../../AGENTS.md), the request, base, candidate diff and evidence. Identify the reviewed commit and any uncommitted changes. Follow the affected caller to its [owner](../../docs/architecture.md#package-boundaries). Return two separate verdicts with evidence.

- **Correctness.** What observable outcome changed? Would the test catch the original failure on the intended executable? Challenge the relevant boundary, such as a stale generation, a partial native result or an interruption during publication. Treat writes to protected data or loss of the prior good copy as blocking. Distinguish a missing check from a demonstrated defect.
- **Maintainability.** Which module owns the rule? Trace duplication, hidden state and dependencies. For a structural change, compare a simpler design and name the concrete behavior it would lose, if any.

Rank findings by consequence with a location, reproduction or source trace and smallest useful fix. State gaps. Recheck changed paths and update both verdicts after fixes.
