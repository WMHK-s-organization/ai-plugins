# JGrants for Codex

JGrants helps you look up Japanese companies and search grants by criteria such
as region, industry, and purpose. All JGrants plugin tools, including company
lookup, require an active JGrants Professional membership.

## Install from the repository marketplace

From the repository root:

```sh
codex plugin marketplace add "$(pwd)"
```

Open **Plugins** in the Codex desktop app, select **WMHK AI Plugins**, and click
**Install** on **JGrants.ai** to start the authorization flow. Approve the request
in the browser, then start a new Codex conversation with JGrants.

If JGrants is already installed and Codex does not open the browser after you
sign out, run `codex mcp login jgrants`, approve the request in the browser,
and start a new Codex conversation.

For a terminal-only install, run both commands:

```sh
codex plugin add jgrants@wmhk-ai-plugins
codex mcp login jgrants
```

## Package the OpenAI Portal draft

Upload the [jgrants-codex-1.0.3.zip](../../../releases/jgrants/jgrants-codex-1.0.3.zip)
to the OpenAI Portal after the JGrants authorization endpoint is enabled. From the
repository root, use this command to print its SHA-256 checksum.

```sh
shasum -a 256 releases/jgrants/jgrants-codex-1.0.3.zip
```

For the next release, update both JGrants manifest versions and set `draft_version`
to match. Run these commands from the repository root to package the plugin configuration, logo and all four skills.

```sh
draft_version=1.0.3
draft_dir=$(mktemp -d)
draft_zip="$draft_dir/jgrants-codex-$draft_version.zip"
(
  cd plugins/jgrants/codex && zip -X "$draft_zip" \
    plugin.json mcp.json assets/logo.png skills/*/SKILL.md
)
unzip -l "$draft_zip"
shasum -a 256 "$draft_zip"
```

Commit the resulting ZIP under `releases/jgrants/` and update the upload link above.
