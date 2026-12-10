# Tool references

The account skills in this repo (`dochub-generate-documents`, `dochub-fill-form-fields`, `dochub-send-for-signature` and `dochub-upload-documents`) refer to some DocHub MCP tools by their exact names. This file lists those names and the skills that mention each one. The API skills name no tools and are not covered here.

The DocHub server team checks this list when renaming or changing tools, so that the skills that mention a tool can be updated with it. It is also meant as the input for an automated drift check, to be added later, that flags skills that no longer match the tools the DocHub server provides.

| Tool | Mentioned in |
| --- | --- |
| `dochub_create_sign_request_draft_from_template` | `dochub-send-for-signature` |
| `dochub_create_sign_request_from_document` | `dochub-send-for-signature` |
| `dochub_fill_formfield` | `dochub-fill-form-fields` |
| `dochub_finalize_file_upload` | `dochub-upload-documents` |
| `dochub_generate_document` | `dochub-generate-documents` |
| `dochub_get_document` | `dochub-upload-documents` |
| `dochub_get_upload_status` | `dochub-upload-documents` |
| `dochub_modify_document` | `dochub-generate-documents` |
| `dochub_prepare_file_upload` | `dochub-upload-documents` |
| `dochub_send_sign_request` | `dochub-send-for-signature` |
| `dochub_update_sign_request` | `dochub-send-for-signature` |

The skills also refer to other DocHub tools by purpose, for example "the form-field listing", without naming them. Those references have no entry here.
