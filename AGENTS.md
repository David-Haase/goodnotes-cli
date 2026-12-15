# Repository agent guidance

Start with the user's observable outcome and the check that could disprove it. Follow the caller to its [existing owner](docs/architecture.md#package-boundaries). Use code, configuration and command help for flags and module details.

## Choosing a change

- For a question, trace the behavior and explain the evidence. For a bug, reproduce it first and fix the earliest wrong decision. If two fixes fail the same check, test their shared assumption before trying another.
- For a feature, name the inputs, outputs and failure states. Keep one owner for each rule. For a refactor, run the same behavior check before and after. Prefer removing a redundant path when that solves the problem.
- Work in small, independently verifiable steps. Turn recurring review findings into a constraint or regression test at the owner. Record lasting tradeoffs in the relevant architecture or robustness section. Report unresolved defects with a generated reproducer and the missing proof.

## Safety and privacy

- Use generated fixtures for tests and examples. Manual checks may use only a pre-existing private copy outside the repository. Keep notebook names, IDs, paths, email addresses, and note text out of tracked files, logs, and generated repository output.
- Never run the default `sync` against a live Goodnotes Library during development. A production capture requires an explicit user request and the file-copy-only workflow in [Architecture](docs/architecture.md). Do not control Goodnotes or open a source SQLite database.
- Treat the source Library, source databases, and completed snapshots as immutable. Readers open validated copies in read-only mode. During capture, SQLite may write only to independently copied, unpublished staging files to consolidate their sidecars; see [Architecture](docs/architecture.md).
- Use the project virtual environment with `uv run`; never install project dependencies globally.

## Contracts and reviews

- Preserve compact JSON as the default, one-based public page numbers, and source labels and warnings. Keep unknown or unavailable data distinct from absent, false, or zero values.
- For cache, snapshot, lock, or safety changes, read [Architecture](docs/architecture.md) and [Robustness](docs/robustness.md). For agent notebook workflows or output interpretation, read the [Agent guide](docs/agent-guide.md). Use [Contributing](CONTRIBUTING.md) for setup, checks, and documentation updates.
- For behavior changes, regression checks or receipt interpretation, follow [verify-goodnotes](.agents/skills/verify-goodnotes/SKILL.md). Use the [tester brief](.agents/agents/e2e-tester.md) for independent reproduction. For a harness audit or skill change, use [verification maintenance](.agents/skills/verify-goodnotes-maintain/SKILL.md).
- For major code changes, give an [independent reviewer](.agents/agents/architecture-auditor.md) the request, base, final diff and proof. For material architecture or public-interface changes, also debate the design independently when those tools are available. Report the reviewed revision, correctness and maintainability verdicts, and material gaps. Recheck fixes. Routine fixes need no special permission.

If `.local/HANDOFF.md` exists, consult it only when a task needs the location or handling of a pre-existing private copy. Keep its machine-specific details out of committed files.
