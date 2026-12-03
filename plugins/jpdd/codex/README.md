# JPDD for Codex

JPDD helps you find Japanese companies and view their company overviews. Connect
a JPDD account to check the Credit balance, look up existing registry document
orders, and open available PDFs. The draft workflow covers existing orders.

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
this directory, and the bundled `jpdd-plugin` MCP server. Connect your JPDD
account when prompted.

## Package the OpenAI Portal draft

Upload the committed [jpdd-codex-0.1.6.zip](../../../releases/jpdd/jpdd-codex-0.1.6.zip)
to the OpenAI Portal. From the repository root, print its SHA-256 checksum with
this command.

```sh
shasum -a 256 releases/jpdd/jpdd-codex-0.1.6.zip
```

For a hosted connection, use the exact redirect URI for the current Portal
draft. Check that it is registered for the ZIP's OAuth client in Supabase and
in the JPDD WebUI consent allowlist. The loopback URI is for local Codex
testing. JPDD Backend validates MCP access tokens after OAuth completes. After
connecting, use **Scan Tools** to verify the five public tools.

For the next release, update both JPDD manifest versions and set `draft_version`
to match. Run these commands from the repository root to package the four Portal
files.

```sh
draft_version=0.1.6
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
