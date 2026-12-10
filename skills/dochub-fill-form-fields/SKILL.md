---
name: dochub-fill-form-fields
description: "Fill in the form fields of a document in the user's own DocHub account through the DocHub MCP tools: text, date, and checkbox fields the user completes themselves. Use when the user wants to fill out or complete a form in DocHub, set or change field values on a DocHub document, or asks what fields a document has; not for drafting new documents, assigning fields to signers, sending documents for signature, or writing code against the DocHub API."
---

# Fill form fields with DocHub

This fills fields the user completes themselves on a document already in their DocHub account. Assigning fields to other signers and sending for signature are a different workflow.

## Needs the DocHub MCP tools

This skill works through the DocHub MCP tools, whose names start with `dochub_`. If none are available in this session, tell the user the DocHub MCP server isn't connected, point them to https://github.com/DocHubInc/dochub-skills#connect-the-mcp, and stop. Do not try to do the task another way. If the user wants code that calls the DocHub API instead, the DocHub API skills cover that.

## Find the document and list its fields

1. If the document isn't already identified, find it with the document listing, which can filter by title. If more than one document matches, ask the user which one they mean rather than picking.
2. Call the form-field listing for the document before filling anything. It shows each field's title, type, current value, whether it is required, whether its value can be filled in (`isFillable`), and who it is assigned to. Use it to tell the user what the form contains and what is still empty, including which required fields are unfilled.

## Which fields can be filled

- Only fields the listing marks `isFillable: true` can be updated: text fields and auto-date fields take a string value, and checkboxes take a boolean.
- A fillable field can be filled when it is unassigned, or when it is assigned to the signed-in user's own email. A field assigned to someone else is rejected by DocHub: explain in plain language that the field belongs to another signer, and do not retry.
- Signature fields and radio groups cannot be filled this way. Say so plainly: signatures are completed through a sign request or in DocHub itself.

## Fill the fields

- Fill with the values the user gave. Ask about anything missing or ambiguous instead of guessing a value.
- Call the field-update tool (`dochub_fill_formfield`) once per field, with the field's id, its type exactly as the form-field listing returned it, and the value.
- Filling overwrites the field's current value. The same value can be set again safely.

## After the fields are filled

After fillable-field updates succeed, present the document's link (`documentUrl` from the form-field listing) as a clickable link once for that document — including when only one field was updated. Do not omit the link. Skip it only when that `documentUrl` is null.

## Errors

Relay each error's user-ready `message` in plain product language.

## How to talk about it

Describe actions by their purpose, such as "filling in the form", not by a tool identifier.
