# @maildesk/sdk — webhook verification

Maildesk signs every outbound webhook with HMAC-SHA256 over `"{timestamp}.{rawBody}"`, keyed by your API secret. The `X-Maildesk-Signature` header looks like `t=1700000000,v1=abcdef...`. The SDK's `verifyWebhook` validates the signature, enforces a timestamp tolerance, and returns the parsed, typed event.

## The golden rule: raw body only

The signature is computed over the **exact bytes received on the wire**. If you let a JSON body parser run first and then re-serialize, the bytes differ and verification fails. Register a raw-body parser for the webhook route only.

```ts
import express from "express";
import { verifyWebhook, InvalidSignatureError, StaleWebhookError } from "@maildesk/sdk";

const app = express();

app.post(
  "/webhooks/maildesk",
  express.raw({ type: "application/json" }), // req.body is a Buffer here
  (req, res) => {
    let event;
    try {
      event = verifyWebhook({
        rawBody: req.body, // Buffer — do NOT JSON.parse first
        signatureHeader: req.header("X-Maildesk-Signature"),
        secret: process.env.MAILDESK_WEBHOOK_SECRET!,
      });
    } catch (err) {
      if (err instanceof InvalidSignatureError || err instanceof StaleWebhookError) {
        return res.status(400).send(err.message);
      }
      throw err;
    }

    switch (event.type) {
      case "subscriber.created":
        break;
      case "subscriber.confirmed":
        break;
      case "subscriber.unsubscribed":
        break;
      case "subscriber.updated":
        break;
    }

    res.status(200).send("ok");
  },
);
```

## `verifyWebhook` options (`VerifyWebhookOptions`)

| Field | Type | Notes |
| --- | --- | --- |
| `rawBody` | `string \| Buffer` | Raw request body, exactly as received. **Required.** |
| `signatureHeader` | `string \| undefined \| null` | Value of `X-Maildesk-Signature`. Missing → `InvalidSignatureError`. |
| `secret` | `string` | Your API secret key. **Required.** |
| `toleranceSeconds` | `number` | Reject timestamps older/newer than this. Default `300` (5 min). `0` disables the freshness check. |
| `nowSeconds` | `number` | Override the current time (Unix seconds) — for tests. |

Convenience exports: `WEBHOOK_SIGNATURE_HEADER` (`"X-Maildesk-Signature"`) and `WEBHOOK_TIMESTAMP_HEADER`, plus the `WebhookEventType` enum and `WebhookEvent` / `ContactEventPayload` types.

## Event types

- `subscriber.created`
- `subscriber.confirmed`
- `subscriber.unsubscribed`
- `subscriber.updated`

Narrow on `event.type` to get the typed payload.

## Idempotency

Retries (e.g. after your endpoint returns 5xx) reuse the same `eventId`. Persist processed IDs and skip duplicates:

```ts
const event = verifyWebhook({ /* ... */ });
if (await seenEventIds.has(event.eventId)) {
  return res.status(200).send("duplicate");
}
await seenEventIds.add(event.eventId);
// process exactly once
```

## Failure modes

- **`InvalidSignatureError`** — missing/malformed header, wrong secret, tampered body, or a signature mismatch. Respond `400`, do not process.
- **`StaleWebhookError`** — the timestamp is outside `toleranceSeconds`. Respond `400`. Usually clock skew or a replayed/delayed delivery.

Both extend `MaildeskError`. Return a 4xx (not 2xx) so genuinely failed deliveries are retried by Maildesk.
