# JPDD for Codex

JPDD helps you find Japanese companies and view their company overviews. Connect
a JPDD account to check the Credit balance, look up existing registry document
orders, open available PDFs and request a new registry PDF. Show free copies
first. For each new purchase, JPDD shows a free quote and waits for you to
confirm that charge in a later chat message. You can cancel at the quote.

## Install from the repository marketplace

From the repository root, run these commands.

```sh
codex plugin marketplace add "$(pwd)"
codex plugin add jpdd@wmhk-ai-plugins
codex mcp list
```

If the marketplace is already configured from this checkout, run
`codex plugin add jpdd@wmhk-ai-plugins` to refresh the installed plugin. Start a
new Codex session after refreshing it.

The marketplace loads the manifest in `plugins/jpdd/`, the skill and logo in
this directory, and the bundled `jpdd` MCP server. Connect your JPDD
account when prompted.

## Package the OpenAI Portal draft

Upload the committed [jpdd-codex-1.0.0.zip](../../../releases/jpdd/jpdd-codex-1.0.0.zip)
to the OpenAI Portal. From the repository root, print its SHA-256 checksum with
this command.

```sh
shasum -a 256 releases/jpdd/jpdd-codex-1.0.0.zip
```

For a hosted connection, use the exact redirect URI for the current Portal
draft. Check that it is registered for the ZIP's OAuth client in Supabase and
in the JPDD WebUI consent allowlist. The loopback URI is for local Codex
testing. JPDD Backend validates MCP access tokens after OAuth completes. After
connecting, use **Scan Tools** to verify these seven tools on the same JPDD
OAuth client.

- Company and account tools include `company_search`, `company_overview` and `credit_balance`.
- Existing orders use `registry_orders` and `registry_order_status`.
- New PDFs use `registry_acquire` and `registry_purchase_latest`.

If either purchase tool is missing, limit registry requests to existing orders
and free downloads.

For the next release, update both JPDD manifest versions and set `draft_version`
to match. Run these commands from the repository root to package the four Portal
files.

```sh
draft_version=1.0.0
draft_dir=$(mktemp -d)
draft_zip="$draft_dir/jpdd-codex-$draft_version.zip"
(
  cd plugins/jpdd/codex && zip -X "$draft_zip" \
    plugin.json mcp.json assets/logo.png skills/jpdd/SKILL.md
)
unzip -l "$draft_zip"
shasum -a 256 "$draft_zip"
```

Commit the resulting ZIP under `releases/jpdd/` and update the upload link above.

[JPDD](https://jpdd.ai/) · [Support](https://jpdd.ai/feedback) · [Privacy policy](https://jpdd.ai/legal/privacy) · [Terms of service](https://jpdd.ai/legal/terms)
