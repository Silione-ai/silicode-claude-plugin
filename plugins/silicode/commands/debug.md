---
description: Diagnose a failing RTL design with SiliCode (waveforms, static checks, a simulated fix)
argument-hint: <what is wrong>
---

Use SiliCode to diagnose this: $ARGUMENTS

1. Collect the design sources, testbenches, headers and any scripts needed to reproduce the failure, and call `upload_project`. Leave out build output and waveform dumps.
2. Call `debug` with the `workspace_id`, the problem in the user's words, and whatever is known: `expected`, `actual`, `repro`, and a log excerpt in `evidence`. Use `failure_domain: "synthesis"` for a synthesis failure.
3. Tell the user the run has started and uses their SiliCode credit. Poll `run_status` about every 30 seconds (`sleep 30`) until it is no longer `running`.
4. Call `get_result`. Present the diagnosis: root cause, the evidence for it, and what was ruled out.
5. If there is a `proposal`, show its diffs and whether it was verified by simulation. Point out any `weakened_checks`: a fix that removes or weakens a check must not be applied silently.
6. Ask the user before changing anything. If they agree, apply the diffs to the local files yourself, then call `apply_proposal` so SiliCode's copy of the project matches.
