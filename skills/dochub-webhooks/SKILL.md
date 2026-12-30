---
name: dochub-webhooks
description: >-
  Use when adding webhook receivers or managing webhook endpoints. Read portal
  webhook docs and endpoint pages.
---

# Webhooks

Use portal **webhook documentation** for setup, verification, deliveries, and events. Use the endpoint pages for HTTP API shapes. Do not restate headers, payload fields, or event catalogs here.

## Documentation

- https://dev.dochub.com/docs/webhooks.md
- https://dev.dochub.com/docs/webhooks/configuration.md
- https://dev.dochub.com/docs/webhooks/receiving.md
- https://dev.dochub.com/docs/webhooks/deliveries.md
- https://dev.dochub.com/docs/webhooks/events.md

## Endpoints

- https://dev.dochub.com/api-reference/tag/webhooks/create-webhook.md — create an endpoint
- https://dev.dochub.com/api-reference/tag/webhooks/list-webhook-events.md — list supported events
- https://dev.dochub.com/api-reference/tag/webhooks/ping-webhook.md — send a test delivery
- https://dev.dochub.com/api-reference/tag/webhooks/rotate-webhook-secret.md — rotate the secret
- https://dev.dochub.com/api-reference/tag/webhooks/list-webhook-deliveries.md — inspect deliveries
- List, update or delete webhooks: https://dev.dochub.com/api-reference/tag/webhooks.md
- Every other endpoint: https://dev.dochub.com/api-reference/llms.txt

## Agent behavior

1. Read receiving + events docs before writing a receiver.
2. Confirm manage-endpoint operations from the endpoint pages when coding against the API.
