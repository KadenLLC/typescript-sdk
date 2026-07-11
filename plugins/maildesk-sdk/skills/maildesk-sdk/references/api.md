# @maildesk/sdk — API reference

Full, copy-accurate examples for contacts, tags, pagination, and errors. All symbols are real exports from `@maildesk/sdk` (`src/index.ts`).

## Client construction

```ts
import { Maildesk } from "@maildesk/sdk";

const client = new Maildesk({
  apiKey: process.env.MAILDESK_API_KEY!, // required
  baseUrl: "https://api.maildesk.io",     // default: http://localhost:3000 — set for prod
  timeoutMs: 30000,                        // default: 30000
});
```

`MaildeskOptions`: `{ apiKey: string; baseUrl?: string; timeoutMs?: number }`.

## Contacts

Method signatures on `client.contacts`:

| Method | Signature | Returns |
| --- | --- | --- |
| `list` | `(params?: { page?; limit? })` | `PaginatedContacts` = `{ subscribers, total, page, limit }` |
| `get` | `(id: string)` | `Contact` |
| `create` | `(input: CreateContactInput)` | `Contact` |
| `bulkCreate` | `(inputs: CreateContactInput[])` | `BulkContactResult` = `{ failed }` |
| `update` | `(id: string, input: UpdateContactInput)` | `Contact` |
| `delete` | `(id: string)` | `void` |
| `listAll` | `(params?: { limit? })` | `AsyncGenerator<Contact>` |

`Contact` = `{ id, email, firstName, lastName, status, tags, createdAt }` where `status` is `SubscriptionStatus` (`CONFIRMED | UNCONFIRMED | UNSUBSCRIBED | PERMANENT_BOUNCE`).

`CreateContactInput` = `{ email, firstName, lastName, isConfirmed?, tags? }` (`isConfirmed` defaults to `false`, `tags` to `[]`).
`UpdateContactInput` = `{ firstName?, lastName?, tags? }` (partial).

```ts
const created = await client.contacts.create({
  email: "new@example.com",
  firstName: "New",
  lastName: "Person",
  isConfirmed: true,
  tags: ["01HQZTAG00000000000000"],
});

const contact = await client.contacts.get(created.id);
const updated = await client.contacts.update(created.id, { firstName: "Renamed" });
await client.contacts.delete(created.id);
```

### bulkCreate

Up to **100 contacts per call**. Returns `{ failed }` where each failure is `{ index, email, reason }` and `reason` is a `BulkContactFailureReason`:

```ts
import { BulkContactFailureReason } from "@maildesk/sdk";

const { failed } = await client.contacts.bulkCreate([
  { email: "a@example.com", firstName: "A", lastName: "Z" },
  { email: "b@example.com", firstName: "B", lastName: "Y" },
]);

for (const f of failed) {
  if (f.reason === BulkContactFailureReason.EMAIL_ALREADY_EXISTS) {
    // contact already in the database
  } else if (f.reason === BulkContactFailureReason.DUPLICATE_IN_REQUEST) {
    // two rows in this same batch shared an email — dedupe upstream
  } else {
    // BulkContactFailureReason.INTERNAL_ERROR — safe to retry this item
  }
}
```

## Tags

Method signatures on `client.tags`:

| Method | Signature | Returns |
| --- | --- | --- |
| `list` | `(params?: { page?; limit? })` | `PaginatedTags` = `{ tags, total, page, limit }` |
| `get` | `(id: string)` | `Tag` |
| `create` | `(input: CreateTagInput)` | `Tag` |
| `update` | `(id: string, input: UpdateTagInput)` | `Tag` |
| `delete` | `(id: string)` | `void` |
| `listAll` | `(params?: { limit? })` | `AsyncGenerator<Tag>` |

`Tag` = `{ id, name, description?, createdAt }`. `CreateTagInput` = `{ name, description? }`.

```ts
const tag = await client.tags.create({ name: "Newsletter", description: "Weekly list" });
await client.tags.update(tag.id, { description: "Updated" });
await client.tags.delete(tag.id);

for await (const t of client.tags.listAll()) {
  console.log(t.name);
}
```

Tag names are unique per business — a duplicate name throws `ConflictError`.

## Pagination

List endpoints default to `page=1, limit=50`. Two ways to consume:

```ts
// Manual paging
let page = 1;
while (true) {
  const { subscribers, total } = await client.contacts.list({ page, limit: 50 });
  if (subscribers.length === 0) break;
  // ...process...
  if (page * 50 >= total) break;
  page++;
}

// Async iterator (preferred) — handles paging for you
for await (const contact of client.contacts.listAll({ limit: 100 })) {
  // ...
}
```

## Errors

All extend `MaildeskError` with `{ statusCode?, body?, requestId? }`.

```ts
import {
  MaildeskError,
  AuthenticationError,
  NotFoundError,
  ConflictError,
  ValidationError,
  RateLimitError,
  ServerError,
  NetworkError,
} from "@maildesk/sdk";

try {
  await client.contacts.get("does-not-exist");
} catch (err) {
  if (err instanceof NotFoundError) {
    // 404
  } else if (err instanceof RateLimitError) {
    // 429 — err.retryAfter is seconds to wait
  } else if (err instanceof MaildeskError) {
    console.error(err.statusCode, err.requestId, err.body);
  } else {
    throw err;
  }
}
```

Rate limit: **120 requests / 60 seconds per API key**. On `RateLimitError`, sleep `err.retryAfter * 1000` ms before retrying.
