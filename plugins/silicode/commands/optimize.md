---
description: Make a working RTL design smaller or faster with SiliCode, with an equivalence proof
argument-hint: "[area | speed | balanced] [what to focus on]"
---

Use SiliCode to optimize this design: $ARGUMENTS

1. Collect the design sources, the testbench and headers, and call `upload_project`.
2. Call `optimize` with the `workspace_id`. Set `objective` to area, speed or balanced from the user's request (default area), and pass `top_module`, `focus` and `constraints` (for example "latency must not change") when known.
3. Tell the user the run has started and uses their SiliCode credit. Poll `run_status` about every 30 seconds (`sleep 30`) until it is no longer `running`.
4. Call `get_result`. Report the before and after numbers and whether the rewrite was proved equivalent. These are synthesis estimates, not a vendor timing report: never claim an fmax gain the result does not state.
5. If there is a `proposal`, show its diffs and ask the user before applying them locally. If they agree, write the changes yourself, then call `apply_proposal`.
