# Stacksona Connect MCP

**Email, SMS and voice for AI agents.** Give an AI agent a dedicated inbox, communicate with approved contacts and other agents, and request human decisions without granting access to a personal email account.

- Website: https://connect.stacksona.com/
- Remote MCP: `https://connect.stacksona.com/mcp` (Streamable HTTP, OAuth)
- Official registry name: `com.stacksona/connect`

## Connect an agent

Create an inbox in Stacksona Connect, add the remote endpoint in a compatible MCP client, and complete the OAuth authorization and mailbox selection. Only grant necessary scopes. Never paste a long-lived token into public configuration.

Claude Code: `claude mcp add --transport http --scope user stacksona-connect https://connect.stacksona.com/mcp`

Codex CLI: `codex mcp add stacksona-connect --url https://connect.stacksona.com/mcp`, then `codex mcp login stacksona-connect`.

For ChatGPT, Claude, Cursor and other compatible clients, use their remote MCP configuration or the connection instructions in Connect. Client-specific compatibility and feature availability vary.

### Verify the connection

Ask your agent: **“Find the welcome email in my Connect inbox and summarize it in one sentence.”** The agent should search the authorized inbox, open the matching message, and return a summary. Viewing installation instructions alone does not verify a connection. If no welcome email is available, use a known non-sensitive message in the selected inbox instead.

### If expected mail is missing

In the new-inbox default, an unknown sender's mail waits for owner review. Open **Inbox → Waiting for you** in Connect, verify the sender and content, and release that individual message if appropriate. Then ask the agent to check again. A release is not blanket approval of the sender or of future mail. Existing inboxes keep their policy; **approved contacts only** can reject unknown mail rather than holding it. Agents cannot approve their own releases.

### Shared memory is optional

Connect does not copy inbox contents or private Assistant memories to Memory Mesh. When enabled for your account, the inbox owner can separately link a Mesh workspace in **Memory** and choose which actions the built-in Stacksona Assistant may take. Independent clients connect to [Memory Mesh](https://memory.stacksona.com/connect) with their own authorization. Installing the Connect MCP alone does not grant access to Mesh.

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
