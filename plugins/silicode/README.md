# SiliCode for Claude Code

Write, verify, debug and optimize Verilog and SystemVerilog RTL from Claude Code.
SiliCode runs the work on its own servers: it writes the design and a
self-checking testbench, simulates and synthesizes it, reads waveforms to find
bugs, and proves optimized rewrites equivalent to the original.

## Install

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

The plugin also includes a skill that tells Claude when a task is worth sending
to SiliCode and when to just edit the file itself.

## What this plugin sends, and where

The plugin has no code of its own and runs nothing on your computer. It connects
Claude Code to one remote MCP server, `https://silicode.ai/mcp`, operated by
Silione. That server is the only destination.

- **What is sent:** the specification or bug description you give a command, and
  any design context Claude includes with it. For work on files in your
  repository, Claude uploads the text files the run needs (RTL sources,
  testbenches, headers, scripts, constraints) to SiliCode. Claude is instructed
  never to upload secrets, build output or waveform dumps; review what it
  proposes to upload if your repository holds sensitive files.
- **What comes back:** run status, simulation and synthesis output, generated
  code, diffs and fix or optimization proposals. SiliCode never writes to your
  disk. Claude writes the results into your repository, and asks before applying
  a proposed fix.
- **Where it is processed:** on SiliCode's servers. Language-model processing is
  done by SiliCode's model providers, as listed in the
  [privacy policy](https://silicode.ai/privacy) and at
  [silicode.ai/legal/data-processing](https://silicode.ai/legal/data-processing).
- **Sign-in:** OAuth 2.0 through your SiliCode account. The token it creates only
  opens the SiliCode MCP server, never other parts of your account, and you can
  revoke it by disconnecting (below).
- **Cost:** every run uses your SiliCode plan or credit, and takes minutes.
  Claude tells you when it starts one. You can stop a run at any time. Starting
  runs needs the monthly Claude Code connector after the account's three free
  runs; see [silicode.ai/pricing](https://silicode.ai/pricing).
- **Retention:** uploaded projects and run results are kept in your SiliCode
  account until you delete the chat or the account, or until they expire after a
  period of inactivity. Details are in the privacy policy.

No data is sent anywhere else, and the plugin does not read your files except
those Claude chooses to upload for a run you asked for.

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

## Support and policies

- Support: [silicode.ai](https://silicode.ai) → Settings → Support
- [Privacy policy](https://silicode.ai/privacy)
- [Documentation](https://silicode.ai/docs/claude-code)
- License: MIT
