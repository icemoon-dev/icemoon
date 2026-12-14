# AI copilot

Icemoon ships an MCP server, so an AI assistant can drive your iPhones directly: read the screen, plan a multi-step task, and execute it with the same human-like input a built flow uses.

## What MCP is

[Model Context Protocol](https://modelcontextprotocol.io) is an open standard for giving AI assistants access to external tools. Icemoon's server turns each connected iPhone into such a tool.

Because the standard is open, this is not Claude-specific — any MCP-compatible client can connect to the same server.

## Setup

In the Icemoon dashboard, select **Install MCP**. If your version shows **AI Copilot**, open it and choose **Install to Claude Desktop**. Restart Claude Desktop. Check that your iPhone appears in Icemoon before you start a conversation.

For clients configured through npm, the optional `icemoon-mcp` launcher (v1.0.1) targets Apple silicon Macs. Use this configuration on a compatible Mac.

```json
{
  "mcpServers": {
    "icemoon": {
      "command": "npx",
      "args": ["-y", "icemoon-mcp"]
    }
  }
}
```

`icemoon-mcp` is a small open-source launcher that finds the installed app and connects to the server inside it. Full reference, including every available tool: [**icemoon-dev/icemoon-mcp**](https://github.com/icemoon-dev/icemoon-mcp).

Solo, Farm, Pro and Scale all include the AI copilot and MCP server.

### Check one phone with Calculator

Use an unlocked test iPhone with Calculator installed. The connected assistant may receive screen content. Keep sensitive information off the test screen.

1. List the connected iPhones. If there is exactly one, open Calculator on it. Otherwise, stop and ask me which phone to use.
2. On that iPhone, clear the display and calculate 2 + 3. Leave Calculator open.
3. Read the number on the display. If you cannot read it, tell me where the check failed.

The expected result is **5**. Compare the number on the iPhone with Claude’s answer. If no phone appears, [check the device setup](https://icemoon.app/install#step-6).

## What it can do

The assistant gets tools across the same surface the app exposes: discovering and connecting devices, reading the screen as structured elements, tapping and swiping and typing, navigating between app screens, batching sequences, and scheduling.

For anything with several steps, it builds a plan first — and you watch that plan progress live on the dashboard rather than guessing what it is doing.

## When to use it instead of a flow

They solve different problems.

**A flow** is right when the task is known, repeated, and needs to be identical enough to schedule. You build it once and it costs nothing to run again.

**The copilot** is right when the task is one-off, exploratory, or hard to specify in advance — "go through the onboarding of this app and screenshot every screen", "find out whether the checkout still works on the iPhone SE". Describing it takes a sentence; building it would take an afternoon.

There is a useful middle: use the copilot to do something once, capture the actions it performed, and keep the result as a flow.

## Honest limitations

The assistant reads what the device renders and decides from that. It is good at recovering from small surprises and bad at knowing things nobody told it. Ambiguous instructions produce confident wrong answers, exactly as they do everywhere else.

For anything with consequences, watch the first run.

## Next

- [Building flows](building-flows.md) — when you want determinism instead
- [icemoon-mcp](https://github.com/icemoon-dev/icemoon-mcp) — the full tool reference
