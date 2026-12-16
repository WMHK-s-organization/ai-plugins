# JPDD registry purchase candidate for Claude

Use these [remote connector settings](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) for a separate registration. The adjacent `.mcp.json` belongs exclusively to the local test host.

| Field | Candidate value |
|---|---|
| Name | JPDD Registry Candidate |
| Remote MCP server URL | `https://jpdd.ai/mcp` |
| Sign-in method | OAuth |
| Client | Your own OAuth client |
| Client ID | `REPLACE_WITH_DEDICATED_CLAUDE_CLIENT_ID` |
| Only registered redirect URI | `https://claude.ai/api/mcp/auth_callback` |
| Required scope | `openid` |

Keep purchase access off. Never reuse the public or local client ID. Use the [purchase Skill](skills/jpdd-registry-purchase/SKILL.md) where supported and follow the MCP instructions and tool descriptions otherwise. Cowork's **Always ask** alone cannot establish that a user approved the quoted purchase. Verify channel isolation, mandatory one-time approval, time limits and platform policy separately before enabling purchases.
