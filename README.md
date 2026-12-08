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

## Host a JPDD review video on S3

1. Use the `JPDD-Prod-Agent` SSO profile for AWS account `513002791235`.
   Upload the MP4 to `s3://jpdd-prod-file-downloads-513002791235` in Tokyo
   (`ap-northeast-1`). In the S3 upload settings, set these system-defined
   metadata values so the browser can play the video inline:

   ```http
   Content-Type: video/mp4
   Content-Disposition: inline
   ```
2. Use the object key below. Generate a fresh 32-character lowercase
   hexadecimal ID for each upload, and replace `<version>` with the plugin
   version being submitted, such as `1.0.0`.

   ```text
   videos/ai-plugin-review/jpdd/<random-id>-openai<version>.demo.mp4
   ```

3. Keep S3 Block Public Access enabled. Once CloudFront is configured for
   `downloads.jpdd.ai`, grant its Origin Access Control (OAC) read access to
   the exact video object, and use the same object key in the review URL.

   ```text
   https://downloads.jpdd.ai/videos/ai-plugin-review/jpdd/<random-id>-openai<version>.demo.mp4
   ```

4. Before submitting the URL in OpenAI Portal, verify that it plays in a
   private browser window without signing in. Keep it accessible until the
   review and any follow-up review are complete.
