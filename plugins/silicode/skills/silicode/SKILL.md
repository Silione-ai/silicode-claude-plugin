---
name: silicode
description: When and how to use the SiliCode MCP tools for FPGA/ASIC RTL work (Verilog, SystemVerilog, VHDL). Use when the user wants a hardware module written and verified, a failing simulation or synthesis diagnosed, or a working design made smaller or faster with proof that it still behaves the same.
---

# Using SiliCode

SiliCode runs RTL work on its own servers: an agent that writes the design and a self-checking testbench, simulates and synthesizes it, captures and queries waveforms, and proves rewrites equivalent. Each run uses the user's SiliCode credit and takes minutes.

## When to use it

- **Use `build`** for a new module from a specification, or a substantial change that should come back simulated and synthesized.
- **Use `debug`** when a simulation or synthesis fails and the cause is not obvious from reading the code.
- **Use `optimize`** when a design works and the user wants less area or a shorter logic path, with an equivalence proof.
- **Do it yourself instead** for small edits, renames, comments, lint fixes, or anything the user wants done instantly. Do not spend the user's credit on work you can do in a few edits.

## How runs work

1. For work on files in this repository, `upload_project` first, with only the text files the run needs: design sources, testbenches, headers, scripts and constraints. Never upload secrets, build output or waveform dumps.
2. `build`, `debug` and `optimize` return immediately with a `task_id` and a `thread_id`.
3. Poll `run_status` about every 30 seconds (`sleep 30` in the shell). Do not start a second run on the same thread while one is running.
4. `get_result` returns the verdict, a simulation tail, the code or diffs, and any proposal. SiliCode never writes to the user's disk: you write the results into the repository.
5. Continue the same design with the same `thread_id`, so SiliCode keeps its context.
6. Debug and optimize return a **proposal**. Show it and ask before applying it locally; after applying, call `apply_proposal` so SiliCode's copy matches.

## Reporting

- Say whether the design passed its testbench, and quote the end of the simulation output.
- Optimization numbers are synthesis estimates, not a vendor timing report.
- If a run is refused for credit, pass on the message and the link it gives.
- If a run is refused because the free runs are used up or the connector pass has ended, pass on the message and the activation link it gives. Do not retry until the user says they have activated it.
- `view_in_browser` links to the full thread on the SiliCode website.
