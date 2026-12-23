# Changelog

All notable changes to this package will be documented here.

## 0.2.0

- `send_email` accepts optional `thread_id`, `in_reply_to` and `references` so a reply lands in the same Gmail thread. `in_reply_to` or `references` without `thread_id` is rejected before dispatch. `references` defaults to `in_reply_to`.
- `send_email` accepts optional `message_id`, sends it as the `Message-ID` header and returns it as `rfc_message_id`. Gmail may replace it on delivery (not verified), so a reply should rely on `thread_id`.
- `message_id`, `in_reply_to` and `references` accept only RFC 5322 message ids; anything else is rejected before dispatch.
- `send_email` now returns `{ "status": "sent", "message_id", "thread_id" }` from Gmail's response for every send. A successful HTTP response without both ids is reported as `send_unknown_outcome`.
- `send_email` returns `thread_changed: true` when Gmail puts a reply in a different thread from the requested `thread_id`.
- Update locked production dependencies with published advisories, including `qs` (GHSA-6pq8-jhm2-2vcw).
- Update `@modelcontextprotocol/sdk` to 1.32.3 and `zod` to 4.6.7. Announced tool schemas do not change. Length limits now count Unicode code points instead of UTF-16 units, so 200 emoji fit in a subject; validation errors are shorter plain text; and the stdio transport closes if more than 10 MB is buffered.
- Sends without the new fields dispatch the same request as 0.1.0.

## 0.1.0

- Add the minimal four-tool Gmail MCP surface for approved plain-text sending and user-label management.
- Accept one host-supplied bearer through `GMAIL_OAUTH_BEARER` over stdio only.
- Limit OAuth access to `gmail.send` and `gmail.labels`.
- Add strict input validation, safe provider-error redaction, and ambiguous-send no-retry semantics.
- Add deterministic mocked tests and packed-artifact `npx` validation.
