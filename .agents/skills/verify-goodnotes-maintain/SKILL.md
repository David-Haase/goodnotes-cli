---
name: verify-goodnotes-maintain
description: Audit or repair the Goodnotes verification harness, test entry points and evidence handling when requested.
---

# Maintain Goodnotes verification

Start with the [verification skill](../verify-goodnotes/SKILL.md) and [feature map](../../../features/verification.md). For a changed route, run its selector. For a full audit, run every mapped scenario, check each assertion against its claim and trace a new command from schema to the map. Collection alone catches stale names.

Run [harness tests](../../../tests/verification) with `uv run --locked python -m pytest -q -rs tests/verification`. For a target change, verify a fresh external wheel, then challenge the same-version stale installation case. For visual comparisons, exercise the good reference and the corresponding omission control. Require the intended mismatch and verify that the report survives cleanup without disclosing private data.

After a skill change, give a fresh agent a realistic task and the repository entry point without the expected answer. Check the chosen target, actions, evidence and limits. Repair the first misleading instruction or missing check and repeat the affected path. Report unrelated product defects separately with a generated reproducer.
