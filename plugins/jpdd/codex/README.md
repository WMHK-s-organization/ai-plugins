# JPDD for Codex

JPDD helps you find Japanese companies and view their company overviews. Connect
a JPDD account to check the Credit balance, look up existing registry document
orders, and open available PDFs. The draft workflow covers existing orders.

For local inspection, open the repository in Codex and look for **JPDD** in the
**WMHK AI Plugins** repository marketplace. Codex CLI 0.172.0 installs this
draft and discovers its skill. That version skips the MCP server when it
encounters the OAuth configuration documented for OpenAI plugins. The draft
targets the production JPDD MCP endpoint with the existing public OAuth
client. Verify the connection, sign-in, and tool availability in the OpenAI
Platform draft. [OpenAI plugin OAuth configuration](https://developers.openai.com/plugins/build/plugins#use-a-registered-oauth-client)

## Package the draft

Run this from the repository root.

```sh
draft_dir=$(mktemp -d)
(
  cd plugins/jpdd/codex && zip -X "$draft_dir/jpdd-codex-0.1.0.zip" \
    plugin.json mcp.json assets/logo.png assets/composer-icon.png skills/jpdd/SKILL.md
)
unzip -l "$draft_dir/jpdd-codex-0.1.0.zip"
shasum -a 256 "$draft_dir/jpdd-codex-0.1.0.zip"
```

The two PNGs are resized copies of the [JPDD site's icon](https://jpdd.ai/icon.svg).

[JPDD](https://jpdd.ai/en) · [Support](https://jpdd.ai/en/about) · [Privacy policy](https://jpdd.ai/en/legal/privacy) · [Terms of service](https://jpdd.ai/en/legal/terms)
