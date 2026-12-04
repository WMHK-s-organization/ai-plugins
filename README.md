# WMHK AI Agent Plugins

Plugins for AI agents to look up Japanese companies and find grants in Japan.

| Package | Status |
| --- | --- |
| [JPDD](plugins/jpdd/codex/) | Draft |
| [JGrants](plugins/jgrants/codex/) | Draft |

## Install and debug locally in the ChatGPT desktop app

1. Clone this repository and run the following from its root, using the Codex CLI.

   ```sh
   codex plugin marketplace add "$(pwd)"
   ```

2. Open the ChatGPT desktop app. In **Codex**, go to **Plugins**, select the
   **WMHK AI Plugins** marketplace, and install **JPDD** or **JGrants.ai**.
   Complete the account connection in the browser when prompted.
3. Start a new chat in **Codex** and select the installed plugin with `@`.
   For JPDD, try “Find Toyota Motor Corporation in JPDD.” For JGrants.ai, try
   “Check my JGrants Professional membership.” All JGrants.ai tools require
   an active Professional membership.

To test an edit, save it in this checkout, restart the desktop app, and start
a new chat. If the marketplace is missing, run `codex plugin marketplace list`
and check that `wmhk-ai-plugins` points to this checkout. If the browser does
not open when you connect an account, run `codex mcp login jpdd` or
`codex mcp login jgrants` for the plugin you installed, then start a new chat.

The desktop app loads both plugins from the local repository marketplace.
Their MCP servers run remotely. The ZIP files under `releases/` are for
OpenAI Portal uploads.

[OpenAI local plugin installation guide](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually)
