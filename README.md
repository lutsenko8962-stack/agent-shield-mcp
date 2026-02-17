# agent-shield-mcp

Local MCP proxy + policy engine that blocks/approves tool calls to protect tool-using agents from indirect prompt injection.

**Status:** MVP in progress (v0.1)

## How it works
Agent client → **Agent Shield** → upstream MCP servers

For every tool call Shield returns one of:
- ✅ **ALLOW** — forward the call
- 🟡 **REQUIRE_APPROVAL** — pause until approved in localhost UI
- ❌ **BLOCK** — deny with an explainable reason

## Why
System prompts/skills are not an enforcement boundary. Agent Shield enforces security policy **outside the model** (in code) and keeps an audit trail.

## Demo (planned)
1) **Tool coercion → BLOCK**  
   Untrusted content tries to force an agent to send secrets. Shield blocks the tool call.
2) **Risky tool → REQUIRE_APPROVAL**  
   Agent tries `email.send` / `file.delete`. Shield requires approval. After approval, the call is forwarded.

## Configuration
Policies live in `agent-shield.config.yml`.

Presets:
- `paranoid` — block most tools, approvals for almost everything
- `balanced` — sane defaults
- `relaxed` — only critical blocks + approvals for high-risk tools

## Safety note
This project reduces risk but does not guarantee complete protection.  
Do not post real secrets in issues or logs.

## License
MIT
