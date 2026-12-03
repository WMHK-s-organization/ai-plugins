# JGrants for Codex

JGrants helps you look up Japanese companies and search grants by criteria such
as region, industry, and purpose. Grant search requires access to JGrants
Professional.

## Install from the repository marketplace

From the repository root:

```sh
codex plugin marketplace add "$(pwd)"
codex plugin add jgrants@wmhk-ai-plugins
codex mcp list
```

If the marketplace is already configured from this checkout, run
`codex plugin add jgrants@wmhk-ai-plugins` to refresh the installed plugin.
Start a new Codex session after refreshing the plugin.

The marketplace loads the Codex manifest in `plugins/jgrants/` and uses the
skill and logo below. Connect your JGrants account when prompted.

## Package the OpenAI Portal draft

Run this from the repository root.

```sh
draft_dir=$(mktemp -d)
(
  cd plugins/jgrants/codex && zip -X "$draft_dir/jgrants-codex-1.0.2.zip" \
    plugin.json mcp.json assets/logo.png skills/jgrants/SKILL.md
)
unzip -l "$draft_dir/jgrants-codex-1.0.2.zip"
shasum -a 256 "$draft_dir/jgrants-codex-1.0.2.zip"
```
