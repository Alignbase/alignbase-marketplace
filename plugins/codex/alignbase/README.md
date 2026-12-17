# Alignbase for ChatGPT and Codex

Install and enable the Alignbase plugin from the repository marketplace. Connect the bundled Alignbase MCP server at `https://app.alignbase.com/mcp` and sign in when prompted. The connection exposes assigned context and approved Connector tools.

In Codex desktop, review and trust the lifecycle hooks, then start a new session. On supported hosts, the hooks load assigned context and report prompts, final responses, and subagent relationships when Activity is enabled. Hosts without lifecycle hooks can use the MCP tools. Native hook sessions leave Activity recording to hooks, preventing duplicate model-mediated capture.

The plugin loads the context and Skills assigned to the current agent. Read access works for every connected agent. Write and publish tools only work when the agent has the matching Alignbase permission.

If setup fails, check that the Alignbase MCP connection is active and workspace policy permits it. In Codex, review the lifecycle hooks and start a new session.

When switching from the official Alignbase app, connect the plugin’s MCP server first. Once it works, disable the official app in Codex to avoid duplicate tools. Refresh the marketplace, upgrade the plugin, review the changed hooks, and begin a new session.

Support: <https://alignbase.com/support/>. Privacy: <https://alignbase.com/privacy/>. Terms: <https://alignbase.com/terms/>.

Version 1.4.5 records tool and lifecycle metadata through supported host hooks.
No separate collector installation is required. Token and cost collection is not enabled.

Use a Codex runtime with MCP tool-hook support. Older runtimes may reject these hooks. This package omits the unsupported SessionEnd MCP hook and does not advertise session-end capture. Prompt, final-response, tool, permission, interrupt, compaction, and subagent hooks remain enabled.
