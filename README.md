# SiliCode for Claude Code

Write, verify, debug and optimize Verilog and SystemVerilog RTL from Claude Code.
SiliCode runs the work on its own servers: it writes the design and a
self-checking testbench, simulates and synthesizes it, reads waveforms to find
bugs, and proves optimized rewrites equivalent to the original.

## Install

In Claude Code:

```
/plugin marketplace add Silione-ai/silicode-claude-plugin
/plugin install silicode@silicode
```

The first time Claude uses a SiliCode tool, your browser opens to
[silicode.ai](https://silicode.ai). Sign in (or create an account) and choose
**Connect**. Runs use your SiliCode plan and credit.

Installing is free, and every account gets three free runs from Claude Code.
After that, activate the monthly Claude Code connector at
[silicode.ai/billing/claude-code](https://silicode.ai/billing/claude-code); it
works with any SiliCode plan, and runs still use your credit.

## What you get

| | |
|---|---|
| `/silicode:build <spec or change>` | A new module, or a change to RTL in your repo, simulated and synthesized |
| `/silicode:debug <what is wrong>` | A diagnosis with evidence, and a fix verified in simulation |
| `/silicode:optimize [area\|speed\|balanced]` | A smaller or faster rewrite, with an equivalence proof |

Claude also learns when a task is worth sending to SiliCode and when to just
edit the file itself. SiliCode never writes to your disk: Claude writes the
results into your repository, and asks before applying a proposed fix.

## Without the plugin

The tools alone, with no commands or skill:

```bash
claude mcp add --transport http silicode https://silicode.ai/mcp
```

In claude.ai, add `https://silicode.ai/mcp` under Settings → Connectors → Add
custom connector.

## Disconnect

Remove the plugin with `/plugin uninstall silicode@silicode`, or the server
with `claude mcp remove silicode`.

## Support

[silicode.ai](https://silicode.ai) → Settings → Support.
