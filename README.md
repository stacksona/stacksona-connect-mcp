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

Ask your agent:

> In my authorized Connect inbox, find the email from welcome@stacksona.com titled “Your agent’s inbox is ready.” If search finds nothing, list the latest messages in that inbox and check for the same sender and subject. Open that message and summarize it in one sentence. If it isn't available, tell me; don't summarize a different email.

A summary based on the opened email verifies read access. Seeing the installation instructions alone does not. If your inbox has no welcome email, pick a known, non-sensitive message to test instead.

### If expected mail is missing

The default for new inboxes is **Anyone, with human review**. Mail from an unknown sender appears under **Inbox → Waiting for you**. If owner notifications are configured, Connect can alert you without including the email contents. The agent cannot read the email or its attachments while it waits. Open the message, verify it, and choose **Share with my agent for 1 hour** if appropriate. Ask the agent to check again. This shares only that email and its attachments for one hour; it neither approves the sender nor releases future mail.

Existing inboxes retain their settings. **Approved contacts only** rejects unknown senders instead of holding their mail for review. The owner can choose that policy in mailbox privacy settings. Agents cannot approve their own access.

### Use Memory Mesh with Connect (optional)

Connect and [Memory Mesh](https://memory.stacksona.com/connect) work independently. Installing the Connect MCP doesn't grant Mesh access. Where **Stacksona Memory Mesh** is listed in **Tools Vault**, connect it with Mesh OAuth and grant the connection to the intended inbox just like another Vault service. The ordinary Tools Vault allowance applies.

To let the built-in Stacksona Assistant use shared memory, the inbox owner can then open **Memory**, select the granted connection and enable **Sync with Memory Mesh**. Sync is off by default. It shares saved Assistant memory text with the selected Mesh account and makes shared memory available in the owner's Assistant chats; it doesn't send inbox contents or full chats, or overwrite local memories with Mesh records. Existing Assistant memories stay private unless the owner also opts to share them. To use Mesh in a different AI app, authorize it separately in that app.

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
