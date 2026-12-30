---
name: dochub-documents
description: >-
  Use when creating, uploading, importing or copying documents, listing or
  managing documents and document roles, or fetching PDF URLs. Read the portal
  guides and endpoint pages.
---

# Documents

Use the **endpoint pages** on the developer portal for paths, parameters, and responses. Do not restate them in chat from memory.

## Guide (read first)

- https://dev.dochub.com/docs/guides/create-a-document.md — upload a file, import one from a URL, or copy an existing document or template

## Endpoints

Fetch only the pages for the calls you are implementing:

- https://dev.dochub.com/api-reference/tag/documents/create-s3-direct.md — get an upload URL
- https://dev.dochub.com/api-reference/tag/documents/create-document-import.md — import from a URL or an upload
- https://dev.dochub.com/api-reference/tag/documents/get-document-import.md — wait for the import
- https://dev.dochub.com/api-reference/tag/documents/copy-document.md — copy a document or template
- https://dev.dochub.com/api-reference/tag/documents/list-documents.md — list and search
- https://dev.dochub.com/api-reference/tag/documents/get-document.md — get one document
- https://dev.dochub.com/api-reference/tag/documents/get-document-pdf-url.md — get a PDF URL
- https://dev.dochub.com/api-reference/tag/document-roles/list-document-roles.md — list roles
- https://dev.dochub.com/api-reference/tag/document-roles/create-document-role.md — create a role
- Share links, trash and other document endpoints: https://dev.dochub.com/api-reference/tag/documents.md
- Update or delete roles: https://dev.dochub.com/api-reference/tag/document-roles.md
- Every other endpoint: https://dev.dochub.com/api-reference/llms.txt

## Auth

See `dochub-auth` (overview: https://dev.dochub.com/docs/authentication.md).

## Agent behavior

1. To create a document, follow the Create a document guide. Fetch the matching endpoint page before implementing list/get/roles/PDF helpers.
2. For sending documents for signature, continue with `dochub-sign-requests`.
