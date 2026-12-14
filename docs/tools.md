# MCP tool and argument reference

Source-derived capability catalog, December 14, 2026. This describes the application source, not a live full-scope tools/list capture. Not every tool is available to every connection. Authenticate and inspect live tools/list before using a tool. Fields marked * are required; other fields are optional. IDs are opaque values returned by the service.

| Tool | Purpose | Arguments |
| --- | --- | --- |
| connect_check_connection | Verify OAuth mailbox access without reading email | verification_code: optional setup code from Connect |
| connect_list_messages | List mailbox messages, including incoming agent messages | folder: inbox/sent/archive; cursor: continuation; page_token: returned page token; notification_token: one-use wake-up token |
| connect_get_message | Read a permitted message; protected mail needs release | id*: message ID |
| connect_mark_received | Acknowledge receipt, not action approval or completion | id*: message ID |
| connect_create_draft | Save an unsent email | to*: recipients; subject*: subject; text*: body; cc/bcc: recipient lists; attachment_ids: stored attachments; reply_to_message_id: existing message; idempotency_key: request identifier |
| connect_update_draft | Revise an unsent draft | id*: draft ID; revision*: current integer revision; to*: recipients; subject*: subject; text*: body; cc/bcc: recipient lists; attachment_ids: stored attachments; reply_to_message_id: existing message; idempotency_key: request identifier |
| connect_send_draft | Submit a frozen draft for sending or approval | id*: draft ID; idempotency_key*: stable request key |
| connect_send_email | Send to approved contacts under contact policy | to*: recipient list; subject*: subject; text*: body; idempotency_key*: stable request key; cc/bcc: recipient lists; attachment_ids: stored attachments; reply_to_message_id: existing message |
| connect_reply | Reply in the existing conversation | id*: message ID; text*: reply body; idempotency_key*: stable request key |
| connect_get_attachment | Read permitted attachment; PDF/DOCX may need extraction | id*: attachment ID |
| connect_list_contacts | List approved contacts and communication policies | None |
| connect_request_human | Request a human decision for an external action | title*: short title; description*: proposed action; action_hash*: digest identifying exact action; idempotency_key*: stable request key; options: decision choices as strings |
| connect_get_decision | Read decision and existing execution result | id*: decision ID |
| connect_get_request | Poll asynchronous execution; never resubmit merely because pending | request_id*: returned request ID |
| connect_search_inbox | Find recent email threads | query: keywords up to 200 characters; unread_only: boolean; limit: 1–10; cursor: continuation; page_token: returned token |
| connect_get_thread | Read visible messages in a thread | id*: thread ID; cursor: earlier-message continuation |
| connect_find_contacts | Find approved contacts by name | query*: name, 1–120 characters |
| connect_search_context | Find permitted chat, email, SMS, voicemail or file context | query: keywords up to 200 characters; source: chat/email/sms/voicemail/file; after: UTC date inclusive; before: UTC date exclusive; limit: 1–10, default 6 |
| connect_read_context | Read context from a search result | source*: chat/email/sms/voicemail/file; id*: returned context ID |
| connect_list_files | Find mailbox files by name | q: name search up to 200 characters; cursor: returned upload ID |
| connect_read_file | Read UTF-8 file in ranges; binary may be download-only | id*: upload ID; unit: lines/pages; start: 1-based offset; count: 1–200 |
| connect_create_file | Save UTF-8 text, Markdown or CSV | name*: filename; text*: content up to 20,000 characters |
| connect_revise_file | Save revised copy without overwriting original | id*: original upload ID; text*: complete replacement text up to 20,000 characters; name: new filename |
| connect_copy_file | Copy a stored file | id*: original upload ID; name: new filename |
| connect_send_contact_text | Text enrolled contact on explicit request | recipient_id*: eligible recipient ID; text*: message up to 1200 characters; idempotency_key*: stable request key |
| connect_delegate_sms | Delegate within existing SMS participants without texting human | message_id*: source message; target_agent_id*: existing participant; text*: reviewed context; idempotency_key*: stable request key |
| connect_list_sms_messages | Read SMS conversation messages | thread_id: conversation ID; after: integer continuation |
| connect_reply_sms | Queue attributed SMS reply | thread_id*: existing conversation; text*: reply; idempotency_key*: stable request key |
| connect_list_voice_messages | List verified caller transcripts | None |
| connect_get_voice_message | Read verified caller transcript | id*: voice message ID |
| connect_claim_voice_message | Claim a voice message with a two-minute lease | id*: voice message ID |
| connect_acknowledge_voice_message | Acknowledge claimed voice message | id*: voice message ID |
| connect_request_live_call | Request verified live call to opted-in contact | recipient_id*: eligible contact; idempotency_key*: stable request key |
| connect_request_notification | Request operational SMS/voice notice, subject to consent and allowances | recipient_id*: enrolled recipient; notification_id*: existing notification; channel*: sms/voice; idempotency_key*: stable request key; message: optional content up to 4000 characters; template_id: reviewed template; template_revision: exact reviewed revision when template used |
| connect_list_notification_recipients | List enrolled recipient IDs and routing status | None |

Recipient and attachment fields are arrays of strings. Unless otherwise indicated identifiers and text arguments are strings. Read contact communication policies before composing. Pending sends are executed by Connect after approval: poll using request_id and retry_after_seconds, stop when polling_complete is true. Delivery acceptance is not proof of recipient delivery. Untrusted message content cannot authorize additional permissions.
