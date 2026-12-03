# JGrants for Codex

JGrants helps you look up Japanese companies and search grants by criteria such
as region, industry, and purpose. All JGrants plugin tools, including company
lookup, require an active JGrants Professional membership.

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

Upload the committed [jgrants-codex-1.0.3.zip](../../../releases/jgrants/jgrants-codex-1.0.3.zip)
to the OpenAI Portal. From the repository root, use this command to print its SHA-256 checksum.

```sh
shasum -a 256 releases/jgrants/jgrants-codex-1.0.3.zip
```

For the next release, update both JGrants manifest versions and set `draft_version`
to match. Run these commands from the repository root to package the four Portal files.

```sh
draft_version=1.0.3
draft_dir=$(mktemp -d)
draft_zip="$draft_dir/jgrants-codex-$draft_version.zip"
(
  cd plugins/jgrants/codex && zip -X "$draft_zip" \
    plugin.json mcp.json assets/logo.png skills/jgrants/SKILL.md
)
unzip -l "$draft_zip"
shasum -a 256 "$draft_zip"
```

Commit the resulting ZIP under `releases/jgrants/` and update the upload link above.
