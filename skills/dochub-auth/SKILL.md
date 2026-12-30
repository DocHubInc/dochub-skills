---
name: dochub-auth
description: >-
  Use when implementing DocHub Public API authentication (API keys or OAuth 2.0).
  Points to portal auth docs and endpoint pages — do not invent flows from memory.
---

# Authentication

Implement auth using the **developer portal documentation** and endpoint pages. Do not restate grant types, headers, or token fields here — read the sources below.

## Documentation

- https://dev.dochub.com/docs/authentication.md
- https://dev.dochub.com/docs/authentication/api-key.md
- https://dev.dochub.com/docs/authentication/oauth.md

## Endpoints

- https://dev.dochub.com/api-reference/tag/oauth/create-oauth-token.md — exchange a code or refresh a token
- https://dev.dochub.com/api-reference/tag/oauth/get-oauth-token-info.md — inspect a token
- https://dev.dochub.com/api-reference/tag/oauth/revoke-oauth-token.md — revoke a token
- https://dev.dochub.com/api-reference/tag/oauth-applications.md — links to the endpoints that manage OAuth applications
- https://dev.dochub.com/api-reference/tag/credentials.md — links to the endpoints that manage API keys
- Every other endpoint: https://dev.dochub.com/api-reference/llms.txt

## Agent behavior

1. Read the auth docs that match the product model (API key vs OAuth).
2. Confirm request/response shapes from the endpoint page for each call.
3. Wire credentials into the user’s app using their existing secret/env conventions.
