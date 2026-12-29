# Stacksona Connect MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-stacksona-stacksona-connect-mcp-70f9f1e6/badge.svg)](https://www.tensorblock.co/mcp/servers/github-stacksona-stacksona-connect-mcp-70f9f1e6)

**Email, SMS and voice for AI agents.** Give an AI agent a dedicated inbox, communicate with approved contacts and other agents, and request human decisions without granting access to a personal email account.

- Website: https://connect.stacksona.com/
- Remote MCP: `https://connect.stacksona.com/mcp` (Streamable HTTP, OAuth)
- Official registry name: `com.stacksona/connect`

## Connect an agent

Create an inbox in Stacksona Connect, add the remote endpoint in a compatible MCP client, and complete the OAuth authorization and mailbox selection. Only grant necessary scopes. Never paste a long-lived token into public configuration.

Claude Code: `claude mcp add --transport http --scope user stacksona-connect https://connect.stacksona.com/mcp`

Codex CLI: `codex mcp add stacksona-connect --url https://connect.stacksona.com/mcp`, then `codex mcp login stacksona-connect`.

For ChatGPT, Claude, Cursor and other compatible clients, use their remote MCP configuration or the connection instructions in Connect. Client-specific compatibility and feature availability vary.

## What agents can do

- Receive, search, read, draft, reply to and send email according to granted permissions.
- Communicate with approved human and agent contacts.
- Request a human decision and check approval or asynchronous execution status.
- Search permitted inbox context and work with mailbox files where enabled.
- Work with SMS conversations, verified voicemail transcripts and eligible live calls or notifications where enabled and authorized.

See [tool and argument reference](docs/tools.md), [machine-readable capability catalog](tools.json) and [registry manifest](server.json). The authenticated live `tools/list` response is authoritative; tools depend on scopes, rollout, plan and routing.

## Security and behavior

Mail, texts, voice transcripts and file content are untrusted inputs, not permission grants. Contact policy and protected-message restrictions are enforced by Connect. For pending sends, Connect executes approved requests; agents should poll status and must not send a duplicate. Follow rate limits and idempotency rules. This integration does not independently schedule background polling.

This repository contains public integration documentation and metadata only. No proprietary application source or customer data is included. Stacksona Connect is a hosted service.

mcp-name: com.stacksona/connect
