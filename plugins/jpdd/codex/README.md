# JPDD for Codex

JPDD helps you find Japanese companies and view their company overviews. Connect
a JPDD account to check the Credit balance, look up existing registry document
orders, and open available PDFs. The draft workflow covers existing orders.

For local inspection, open the repository in Codex and look for
**JPDD - 日本企業情報検索** in the **WMHK AI Plugins** repository marketplace.
Codex CLI 0.172.0 discovered the skill in the initial draft and skipped the
MCP server when it encountered the OpenAI OAuth configuration. Verify the
connection, sign-in, and tool availability in the OpenAI Platform draft.
[OpenAI plugin OAuth configuration](https://developers.openai.com/plugins/build/plugins#use-a-registered-oauth-client)

## Package the draft

Run this from the repository root.

```sh
draft_dir=$(mktemp -d)
(
  cd plugins/jpdd/codex && zip -X "$draft_dir/jpdd-codex-0.1.4.zip" \
    plugin.json mcp.json assets/logo.png skills/jpdd/SKILL.md
)
unzip -l "$draft_dir/jpdd-codex-0.1.4.zip"
shasum -a 256 "$draft_dir/jpdd-codex-0.1.4.zip"
```

[JPDD](https://jpdd.ai/en) · [Support](https://jpdd.ai/en/about) · [Privacy policy](https://jpdd.ai/en/legal/privacy) · [Terms of service](https://jpdd.ai/en/legal/terms)
