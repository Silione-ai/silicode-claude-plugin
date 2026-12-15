---
description: Build or change RTL with SiliCode (written, simulated and synthesized on SiliCode's servers)
argument-hint: <what to build or change>
---

Use the SiliCode MCP tools to do this: $ARGUMENTS

1. Decide whether this is a new design or a change to RTL already in this repository.
   - New design: call `build` with a full specification (ports, widths, clocking, reset, behaviour). Put any related existing code the user points at in `context`.
   - Change to existing RTL: collect the design sources, testbenches and headers the change touches (and what they include or instantiate), call `upload_project`, then call `build` with the returned `workspace_id`.
   - Continuing an earlier SiliCode thread from this conversation: pass its `thread_id` instead.
2. Tell the user the run has started and that it uses their SiliCode credit. Then poll `run_status` with the `task_id`, waiting about 30 seconds between checks (`sleep 30`), until the state is no longer `running`.
3. Call `get_result` with the `thread_id`.
   - A new module: write `module_code` and `testbench_code` into the repository, next to similar files or where the user asks.
   - A project change: apply each diff in `change_report` to the local files.
4. Report the verification verdict, the end of the simulation output, and the synthesis summary if there is one. If the run failed, say what it said and offer a follow-up on the same `thread_id`.
