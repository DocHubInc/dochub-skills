---
name: dochub-send-for-signature
description: "Send a document in the user's own DocHub account out for e-signature through the DocHub MCP tools: prepare a sign request from a document or a template, assign form fields to signers, send it once the user approves, and check who has signed. Use when the user wants other people to sign a document in DocHub or asks about the status of a DocHub sign request; not for drafting a document, uploading a file, filling in a form the user completes themselves, or writing code that sends sign requests through the DocHub API."
---

# Send documents for signature with DocHub

A sign request sends a document to one or more signers for electronic signature. Create it as a draft, prepare it, and send it only when the user asks. Creating a draft sends nothing to anyone.

## Needs the DocHub MCP tools

This skill works through the DocHub MCP tools, whose names start with `dochub_`. If none are available in this session, tell the user the DocHub MCP server isn't connected, point them to https://github.com/DocHubInc/dochub-skills#connect-the-mcp, and stop. Do not try to do the task another way. If the user wants code that calls the DocHub API instead, the DocHub API skills cover that.

## Create the draft

Collect what creation needs: which document or template to use, and each signer's email address. Then create the draft right away.

- **From a regular document**, call `dochub_create_sign_request_from_document`. Include each signer's name and signing order when the user gives them. A regular document can have at most one sign request, ever, including one that was already sent, is in progress, or is complete. The existing request appears in the sign-request listing under the same document. To send the same content again, the user can copy the document in DocHub or use a template.
- **From a template**, call `dochub_create_sign_request_draft_from_template`. Templates are marked as such in the document listing, which also lists each template's roles. Pass one entry per role with the role's id and the signer's email address, which comes from the user. The template supplies each role's name, signing order, and signer type. The draft takes the user's saved signing preference: sequential signing, where signers are invited one after another in order, or parallel signing, where invitations go out without waiting. Pass `hasQueue` (true for sequential, false for parallel) only when the user chooses one of the two; it applies to this draft only. If the saved preference is unavailable, no draft is created: ask the user to choose a mode, then create the draft with that choice. Never guess the preference, and never fall back to parallel signing because the signing order is invalid. If creation fails because a role has neither assigned fields nor permission to write or sign anywhere, offer the user both fixes and follow their choice: call again with that permission granted for the role (it does not make the template's fields fillable by that signer), or have fields assigned to that role in the template itself, whose link is in the document listing.

Drafts are the default. Consent belongs to sending, not drafting: a draft sends nothing, so do not ask the user to approve the title or invitation wording before you create one. Create the draft with the defaults, still applying any values the user already gave.

Then report in one message:

- The sign request is created but **not sent yet**.
- The `title`, `emailSubject`, and `emailBody` from the response, word for word. Never paraphrase them.
- Who the recipients are.
- The draft's link.
- The choice: adjust anything first, or go ahead and send.

After creating a draft from a template, also explain its stored signing mode, which the response returns as `hasQueue`:

- **Sequential signing** (`hasQueue` is true): fetch the sign request's details and give the actual signing order by each recipient's name and email. Explain that each later signer is invited only after the signer before them finishes.
- **Parallel signing** (`hasQueue` is false): explain that email invitations go out without waiting for another signer.

Put the mode, the order, and the invitation timing in **bold**, in the user's language. Do not infer the mode from signers' positions or from the number of roles. If the mode or the order can't be read, say it could not be verified. Do not guess, and do not say it is parallel.

Before sending, the user can adjust:

- The title and the invitation wording, with `dochub_update_sign_request`. This works only on drafts. Once a request has been sent, its title and invitation wording can no longer be updated.
- The signing mode, also with `dochub_update_sign_request`, by passing `hasQueue`. Change it only when the user chooses sequential or parallel signing. This changes the draft, not the user's account preference. After a change, explain the stored mode as above and get a fresh send preview before asking for approval. Individual positions in the signing order are edited in the DocHub editor.
- Which of the document's fields each signer fills in.
- Whether a signer can write or sign anywhere on the document.
- The recipients, which are changed in the DocHub editor at the draft's link.

Describe these options in plain product language, for example "assign the document's fields to the signer" and "let the signer write or sign anywhere on the document". Never use the jargon "annotation rights" or "annotation grants" with the user.

### Sending immediately

Calling `dochub_create_sign_request_from_document` with `preparingEnabled=false` creates **and sends** the request in one call. Drafts are the default, so use this one-call path only when the user explicitly asks to send right away. Otherwise create a draft.

Because this creates and sends in one call, state all three defaults to the user before you call it, and wait for them to confirm or change them: the title, the email subject, and the email body (the tool's description lists each default). Never leave any of the three out. If the user changes any of them, show the final values of all three again before you run the tool.

## Prepare fields and recipients

Each recipient needs at least one field assigned to them, or permission to write or sign anywhere on the document, before the request can be sent.

- Use the form-field listing to see the document's fields: each field's type, page, who it is assigned to, and whether its value can be filled in.
- Use the field-assignment tool to give a field to a signer's role. It works for any field type, including signature fields, and changes who completes the field without touching its value. Confirm with the user before reassigning a field that already belongs to another role.
- Use the role-annotation tool to let a signer write or sign anywhere on the document, or to take that permission away. It does **not** make form fields fillable: a field can be completed only by the signer whose role it is assigned to, and granting this permission leaves unassigned fields read-only for the signer.
- The field-assignment and role-annotation tools both take the draft's own document id, not the template's. If the creation response doesn't include it, get it from the sign request's details.
- New fields can't be created here. They are placed in the DocHub editor.

## Send

Send only when the user explicitly asks. Call the send tool (`dochub_send_sign_request`) with the draft's sign request id. It returns one of three states.

Throughout, identify the sign request by the document's title and the recipients' names, never by internal ids. Describe previews, warnings, and blockers in plain language, not as raw response fields or code-style values: say "2 fields to fill in", "can write or sign anywhere on the document", "signs second", "sequential signing". Relay each warning's message before asking for approval, or alongside the blockers when sending is blocked, and do not answer a warning on the user's behalf. Let the user confirm it is expected.

- **`send_blocked`**: nothing was sent. Relay each blocker and resolve it as the user chooses: assign fields to a recipient, let a recipient write or sign anywhere, or fix an invalid email address (recipients are changed in the DocHub editor at the draft's link). Then call send again to re-validate. When you offer field assignment, describe the response's document fields (type, page, current assignee) in plain language. Identify a recipient who isn't ready from the blocker's affected recipients, because a role with no fields does not appear in the document's form-field listing.
- **`confirmation_required`**: validation passed. Show the preview: the recipients, how many fields each must complete and whether each may write or sign anywhere, and the invitation subject and body. Present the preview's `signingSummary` in the user's language, with the mode, order, and invitation timing in **bold**, and ask for explicit approval of that configuration. Only after the user approves, call send again with the `confirmationToken` from the latest response, `confirmRecipientEmails` set to the recipient emails from the preview, and `confirmHasQueue` equal to the preview's `hasQueue`, including when that is false. `confirmHasQueue` only confirms the previewed mode; it does not change it. Never fill in the confirmation from an assumption about what the user wants. If the preview lists no recipient emails (in-person signing), `confirmRecipientEmails` can be left out. If the response has `reason: "invalid"`, the confirmation could not be honored: the draft changed, the token expired or was already used, or the confirmed recipients or signing mode didn't match the current preview. Show the new preview and get fresh approval before trying again.
- **`success`**: the request was sent. Present `documentUrl` as a clickable link.

Changing the invitation wording or the signing mode after a preview invalidates the pending confirmation, so the next send shows a fresh preview and asks for approval again.

If the preview or the stored signing mode can't be read, or the request has no recipients, nothing is sent. Explain what could not be verified. Do not get around it with a generic confirmation or by creating and sending in one call. When a blocker's code is `signing_order_unavailable`, offer to correct the signing order in the DocHub editor, or to use parallel signing if the user explicitly chooses it. A saved draft's mode is changed with `dochub_update_sign_request`; a draft that could not be created can be created again with an explicit `hasQueue`. Then get a fresh preview. Do not choose an order or a mode for the user.

## Check status

- To answer "who hasn't signed yet?" or "when did X sign?", use the sign request's details: each signer's status, when they viewed and signed, their email, and their place in the signing order.
- For an overview of pending, completed, or failed requests, use the sign-request listing, which can filter by status, sender, and date range.

### Presenting times and dates

Times in responses are ISO 8601 timestamps with a UTC offset. When you tell the user a time:

1. If you know the user's current timezone, convert to it.
2. Otherwise use the timezone saved in their DocHub preferences, which the current-user lookup returns as `timezone`. Fetch it first if you need it.
3. If neither is available, prefer relative phrasing for recent events ("a few minutes ago", "earlier today"). For an absolute time, give it as returned, described in plain words as universal time (for example "4:05 PM universal time"), and offer to show local times if the user shares their timezone.

Never give a clock time without making clear whose timezone it is in. Format absolute dates naturally in the conversation language. Relative phrasing for recent events is always fine.

## How to talk about it

Describe actions by their purpose, such as "sending the request", not by a tool identifier.
