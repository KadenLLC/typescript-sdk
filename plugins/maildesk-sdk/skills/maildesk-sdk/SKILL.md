---
name: maildesk-sdk
description: Use when writing or debugging TypeScript that calls the @maildesk/sdk client — initializing Maildesk, contacts/tags CRUD and auto-pagination, bulkCreate partial-failure handling, HMAC webhook verification with raw request bodies, or catching the MaildeskError hierarchy (rate limits, conflicts, validation).
---

# Integrating @maildesk/sdk

`@maildesk/sdk` is the official TypeScript client for the [Maildesk](https://maildesk.io) API (Node 18+). It exposes typed resource clients for **contacts**, **tags**, and **webhooks**, plus a `MaildeskError` hierarchy. Install with `npm install @maildesk/sdk`.

Apply this guidance whenever you write or review code that imports from `@maildesk/sdk`. For expanded examples, read `references/api.md` (contacts/tags/errors/pagination) and `references/webhooks.md` (signature verification). Every symbol referenced here is a real export from the package — do not invent methods.

## Initialize the client

```ts
import { Maildesk } from "@maildesk/sdk";

const client = new Maildesk({
  apiKey: process.env.MAILDESK_API_KEY!, // required — sent as a Bearer token
  baseUrl: "https://api.maildesk.io",     // set this for production
  timeoutMs: 30000,                        // optional, default 30000
});
```

⚠️ **`baseUrl` defaults to `http://localhost:3000`.** Always set it explicitly to `https://api.maildesk.io` (or the target deployment) in real code — omitting it silently points requests at localhost.

## Contacts and tags

Both resources expose `list`, `get`, `create`, `update`, `delete`, and a `listAll()` async iterator. Contacts also have `bulkCreate`.

```ts
// Paginated list — note the response shape:
const { subscribers, total, page, limit } = await client.contacts.list({ page: 1, limit: 50 });
const { tags } = await client.tags.list();

const contact = await client.contacts.create({
  email: "jane@example.com",
  firstName: "Jane",
  lastName: "Doe",
  isConfirmed: true,          // optional, defaults to false
  tags: ["01HQZTAG00000000000000"],
});
await client.contacts.update(contact.id, { firstName: "Renamed" });
await client.contacts.delete(contact.id);

// Auto-paginate every record (walks all pages):
for await (const c of client.contacts.listAll({ limit: 100 })) {
  console.log(c.email);
}
```

- `contacts.list` returns `{ subscribers, total, page, limit }` — the array key is **`subscribers`**, not `contacts`.
- Tag names are unique per business; creating a duplicate throws `ConflictError`.

### bulkCreate — always handle partial failures

`contacts.bulkCreate` accepts **up to 100 contacts per call** and returns `{ failed }`. A fully successful batch returns `{ failed: [] }`; never assume the whole batch succeeded.

```ts
import { BulkContactFailureReason } from "@maildesk/sdk";

const { failed } = await client.contacts.bulkCreate([
  { email: "a@example.com", firstName: "A", lastName: "Z" },
  { email: "dup@example.com", firstName: "D", lastName: "U" },
]);

for (const f of failed) {
  // f = { index, email, reason }
  switch (f.reason) {
    case BulkContactFailureReason.EMAIL_ALREADY_EXISTS: break; // already stored
    case BulkContactFailureReason.DUPLICATE_IN_REQUEST: break; // repeated in this batch
    case BulkContactFailureReason.INTERNAL_ERROR:       break; // safe to retry
  }
}
```

## Webhooks — verify with the RAW body

Maildesk signs each webhook with HMAC-SHA256. Use `verifyWebhook` to validate and get a typed event. See `references/webhooks.md` for the full Express handler.

```ts
import { verifyWebhook, InvalidSignatureError, StaleWebhookError } from "@maildesk/sdk";

const event = verifyWebhook({
  rawBody: req.body,                              // string | Buffer — the exact bytes
  signatureHeader: req.header("X-Maildesk-Signature"),
  secret: process.env.MAILDESK_WEBHOOK_SECRET!,
  toleranceSeconds: 300,                          // default; 0 disables the freshness check
});
```

⚠️ **The signature is computed over the exact bytes on the wire.** Pass the raw request body (in Express: `express.raw({ type: "application/json" })`). Never `JSON.parse` first or hand `verifyWebhook` a re-serialized object — the signature will not match.

- Event types: `subscriber.created`, `subscriber.confirmed`, `subscriber.unsubscribed`, `subscriber.updated`. Switch on `event.type`.
- **Idempotency:** retries reuse the same `event.eventId` — persist it and skip duplicates.
- On failure `verifyWebhook` throws `InvalidSignatureError` (bad/missing signature) or `StaleWebhookError` (timestamp outside tolerance) — respond `400` and do not process.

## Error handling

Every error extends `MaildeskError` and carries `statusCode`, `body`, and optional `requestId`. Catch specific subclasses:

| Error | Trigger |
| --- | --- |
| `AuthenticationError` | 401 — missing/invalid API key |
| `NotFoundError` | 404 |
| `ConflictError` | 409 — unique-constraint violation |
| `ValidationError` | 400 / 422 |
| `RateLimitError` | 429 — has `.retryAfter` (seconds) |
| `ServerError` | 5xx |
| `NetworkError` | transport failure (DNS, timeout) |
| `InvalidSignatureError` | webhook signature didn't verify |
| `StaleWebhookError` | webhook timestamp outside tolerance |

The API allows **120 requests / 60s per API key**. Back off on 429 using `retryAfter`:

```ts
import { RateLimitError } from "@maildesk/sdk";

try {
  await client.contacts.create({ email: "x@example.com", firstName: "X", lastName: "Y" });
} catch (err) {
  if (err instanceof RateLimitError && err.retryAfter) {
    await new Promise(r => setTimeout(r, err.retryAfter * 1000));
    // retry
  } else {
    throw err;
  }
}
```
