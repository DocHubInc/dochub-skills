---
name: dochub-docs
description: >-
  Use when looking up DocHub Public API documentation, endpoints or OpenAPI.
  Fetch the endpoint list, then the Markdown page of each endpoint — do not
  invent paths or fetch HTML pages for endpoint detail.
---

# Docs lookup

Fetch machine-readable sources. Do not guess.

## Start here

- An endpoint: https://dev.dochub.com/api-reference/llms.txt lists every endpoint with a link to its page
- Guides, authentication, webhooks: https://dev.dochub.com/llms.txt
- Error format: https://dev.dochub.com/docs/basics/errors.md

For a whole workflow, read the matching guide first: https://dev.dochub.com/docs/guides/create-a-document.md or https://dev.dochub.com/docs/guides/send-sign-request.md. Then read the page of each endpoint you call for exact parameters.

## URL convention

Append `.md` to any docs, endpoint or group page URL, including links you find inside guides:

| Page | Fetch |
|------|--------|
| https://dev.dochub.com/docs/webhooks/events | https://dev.dochub.com/docs/webhooks/events.md |
| https://dev.dochub.com/api-reference/tag/sign-requests/void-sign-request | https://dev.dochub.com/api-reference/tag/sign-requests/void-sign-request.md |
| https://dev.dochub.com/api-reference/tag/entities | https://dev.dochub.com/api-reference/tag/entities.md |
| https://dev.dochub.com/api-reference | https://dev.dochub.com/api-reference/llms.txt |

An endpoint page covers one endpoint: URL, sign-in method, parameters, body, responses, examples and errors. A group page describes a group and links to its endpoints.

## OpenAPI

Open YAML only for exact schemas or client generation. It is many times larger than an endpoint page.

- One group: replace `.md` with `.yaml` in the group page URL, for example https://dev.dochub.com/api-reference/tag/entities.yaml
- Everything: https://dev.dochub.com/api-reference/openapi.yaml

## Do not

- Fetch an endpoint URL without `.md` — it returns a large HTML page
- Invent endpoints or parameters when a page is available
- Use internal API schemas unless the user explicitly asks
