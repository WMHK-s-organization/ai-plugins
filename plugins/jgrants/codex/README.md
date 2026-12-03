# JGrants for Codex

JGrants helps you look up Japanese companies and search grants by criteria such
as region, industry, and purpose. Grant search requires access to JGrants
Professional.

## Package the draft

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
