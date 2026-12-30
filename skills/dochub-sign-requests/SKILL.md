---
name: dochub-sign-requests
description: >-
  Use when building or debugging sign-request flows. Read the portal Send Sign
  Request guide first, then the endpoint pages; do not restate request
  parameters from memory.
---

# Sign requests

## Guide (read first)

- https://dev.dochub.com/docs/guides/send-sign-request.md — the whole flow: find the documentId, assign its fields to signers, send (signing order, prefilled values), wait for signatures by webhook or polling, download the signed PDF
- Document not in DocHub yet? Create it first: https://dev.dochub.com/docs/guides/create-a-document.md

Build create / list / bulk / resend / void flows from the **endpoint pages** on the developer portal. Do not copy parameter lists into the user’s code from memory — fetch the page and follow it.

## Endpoints

Fetch only the pages for the steps you are implementing:

- https://dev.dochub.com/api-reference/tag/documents/list-documents.md — find the document
- https://dev.dochub.com/api-reference/tag/document-roles/list-document-roles.md — list roles
- https://dev.dochub.com/api-reference/tag/document-roles/create-document-role.md — create a role
- https://dev.dochub.com/api-reference/tag/formfields/list-document-formfields.md — list fields
- https://dev.dochub.com/api-reference/tag/formfields/bulk-update-formfields.md — assign fields to roles, fill sender fields
- https://dev.dochub.com/api-reference/tag/sign-requests/create-sign-request.md — create and send
- https://dev.dochub.com/api-reference/tag/sign-requests/send-sign-request.md — send a draft
- https://dev.dochub.com/api-reference/tag/sign-requests/create-sign-request-batch.md — bulk send
- https://dev.dochub.com/api-reference/tag/sign-requests/get-sign-request-batch.md — bulk send status
- https://dev.dochub.com/api-reference/tag/sign-requests/get-sign-request.md — status of one sign request
- https://dev.dochub.com/api-reference/tag/sign-requests/list-sign-requests.md — list and filter
- https://dev.dochub.com/api-reference/tag/sign-requests/resend-sign-request-email-to-signer.md — resend an invitation
- https://dev.dochub.com/api-reference/tag/sign-requests/void-sign-request.md — void
- https://dev.dochub.com/api-reference/tag/documents/get-compiled-pdf-download-url.md — download the signed PDF
- Every other endpoint: https://dev.dochub.com/api-reference/llms.txt

## Auth

Sign-request calls need the right scheme: see `dochub-auth` (overview: https://dev.dochub.com/docs/authentication.md).

## Agent behavior

1. Read the Send Sign Request guide, then fetch the endpoint page for each call you will make before writing client code.
2. Prefer current operations described there; treat any marked deprecated as fallback only.
3. Recommend webhooks for reliable status: see `dochub-webhooks`.
4. Before you finish, offer to test the flow with one real send, and send only if the user agrees: DocHub has no test mode, so a send emails real people from their account. If they agree:
   - Send a template, or a copy of the document (`POST /api/v2/documents/{id}/copy`), never their real regular document: a regular document can be sent only once, so a test send would make the real send fail with `403`.
   - Send only to an email address the user gives you for testing, not to a real customer.
   - The test passes when the sign request is `IN_PROGRESS` right after the send; signers may show `WAITING` for a few seconds. Do not wait for `FINALIZED`: that needs a person to sign.
   - Then void it with `POST /api/v2/sign-requests/{id}/void`, unless the user wants to finish signing.
