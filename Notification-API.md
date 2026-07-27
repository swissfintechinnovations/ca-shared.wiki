# Event Notification API

## Purpose

The SFTI Event Notification API provides a generic, cross-stream framework for secure, standardized event-based communication between financial ecosystem participants. Its main purpose is to keep the data replicated by a Service User (SU) reasonably consistent with the golden source of the Service Provider (SP), without constant polling of individual resources.

The framework is generic: stream-specific event types and payload extensions are defined and maintained in the respective stream repositories.

## Specification files

| File | Role | Implemented by |
|---|---|---|
| [`eventNotificationAPI.yaml`](https://github.com/swissfintechinnovations/ca-shared/blob/main/event-notifications/eventNotificationAPI.yaml) | Event subscription management and aggregated polling | Service Provider |
| [`eventNotificationWebhookAPI.yaml`](https://github.com/swissfintechinnovations/ca-shared/blob/main/event-notifications/eventNotificationWebhookAPI.yaml) | Webhook endpoint that receives real-time event notifications | Service User |

> When using real-time notifications, the roles are reversed compared to normal API use: the SP acts as the client (notification sender) and the SU exposes the endpoint (notification recipient).

## Concepts

- **Event notification** — created whenever the state of a resource changes (including creation and deletion).
- **Subscription** — an arrangement to receive event notifications. One subscription is bound to exactly one OAuth2 consent and can cover multiple event types.
- **Callback URL / webhook** — the SU endpoint the SP calls when an event occurs.

## Webhooks and Aggregated Polling in detail

### Webhooks (real-time event notifications)

A webhook reverses the usual API direction: instead of the SU asking the SP for changes, the SP actively calls the SU as soon as an event occurs (e.g. an order is partially filled, a statement is created). Technically, the SU acts as the *server* and the SP as the *client*.

Usage with the specification:

1. The SU implements the endpoint defined in `eventNotificationWebhookAPI.yaml`: a single generic `POST /event-notifications`. This spec is deliberately the *receiver side* — the SU implements it, the SP calls it.
2. The SU registers this URL as `callbackUrl` when creating a subscription via `POST /event-subscriptions` (from `eventNotificationAPI.yaml`), together with the desired `eventTypes`.
3. When an event occurs, the SP sends an `EventNotification` (JSON with `id`, `eventType`, `eventSubscriptionId`, `resourceLink`) to the callback URL. The SU acknowledges with `202 Accepted` and an empty body.
4. The notification is a *thin payload* without sensitive data. If the SU needs the full details, it fetches the resource via `resourceLink` using its regular, authenticated Business API access.

**Benefits:** near real-time, efficient (no unnecessary requests). **Trade-offs:** the SU must operate an externally reachable endpoint, and delivery can fail (SU offline, timeout, non-`202` response). The SP retries according to the defined retry policy (by implementing parties).

### Aggregated polling

Aggregated polling is the pull variant: the SP accumulates all event notifications of a subscription, and the SU retrieves them periodically in bulk. Unlike classic per-resource polling, the SU asks "what has happened since my last poll?" — one request instead of hundreds.

Usage with the specification — the SU calls:

```
GET /event-subscriptions/{eventSubscriptionId}/event-notifications
```

**Benefits:** no publicly reachable endpoint required; the SU controls the pace. **Trade-offs:** latency corresponds to the polling interval.

#### Pagination (from the SFTI Wiki)
| Parameter | Description |
|---|---|
| `cursor` | Opaque pagination cursor; omitted on the first call. The response returns the next value in the `Next-Cursor` header (empty string = no more results). The SU persists the cursor and resumes there on the next poll — nothing is missed, nothing is read twice. |
| `limit` | Maximum number of notifications per response. |
| `from_event_date_time` | Only return events from a given point in time. |

The response is an array of `EventNotification` objects — the same schema as delivered via webhook, so the SU processes them identically (fetch the resource via `resourceLink` where needed).

### Combining both: webhook as primary channel, polling as recovery

The two mechanisms complement each other rather than compete:

1. **Normal operation:** the SU receives events in real time via webhook.
2. **Recovery:** if delivery ultimately fails (retries exhausted) or the SU was offline for an extended period, the events remain retrievable via aggregated polling during the retention period. This is the *only* built-in recovery mechanism — the webhook itself does not guarantee delivery.
3. An SU may also use aggregated polling **exclusively** (subscription without, or with an unused, `callbackUrl`) if real-time delivery is not needed or no endpoint can be operated.

For a robust SU implementation this means: receive webhooks and acknowledge with `202`, process events **idempotently** based on their `id` (duplicates between webhook and polling are possible), and additionally poll at larger intervals to close any gaps.

## API overview

### Subscription management (SP side)

| Operation | Endpoint | Description |
|---|---|---|
| `POST` | `/event-subscriptions` | Create a subscription (event types, callback URL) |
| `GET` | `/event-subscriptions` | Get list of subscriptions (one subscription is bound to exactly one OAuth2 consent) |
| `GET` | `/event-subscriptions/{eventSubscriptionId}` | Retrieve a subscription |
| `PATCH`/`PUT` | `/event-subscriptions/{eventSubscriptionId}` | Update a subscription |
| `DELETE` | `/event-subscriptions/{eventSubscriptionId}` | Delete a subscription |
| `GET` | `/event-subscriptions/{eventSubscriptionId}/event-notifications` | Aggregated polling of accumulated notifications (cursor-based, with `limit` and `from_event_date_time` filters) |

**EventSubscription schema**

| Field | Required | Description |
|---|---|---|
| `id` | read-only | UUID of the subscription |
| `eventTypes` | ✔ | List of subscribed event types, e.g. `order:partiallyFilled` |
| `callbackUrl` | – | SU endpoint for real-time notifications, e.g. `https://ttp.com/API/notifications/` |

### Real-time notification (SU side)

The SU implements a single generic webhook endpoint:

```
POST /event-notifications
```

**Request example**

```http
POST /event-notifications HTTP/1.1
host: webhook-notification.example.com
content-type: application/json
correlation-id: 21a5f3f8-2ac3-4a2a-9d09-1a2f5a1d3c5e

{
  "id": "120066c9-58a1-432b-aa60-712fae7f143e",
  "version": "1.0",
  "eventType": "order:partiallyFilled",
  "eventSubscriptionId": "7c5f40fc-1b29-4263-a2dd-e127a22a947f",
  "resourceLink": "/orders/e6751a48-0819-4482-98a4-760453ba770d",
  "creationDateTime": "2022-10-26T07:58:30.996+01:00"
}
```

**Response (success)**

```http
HTTP/1.1 202 Accepted
correlation-id: 21a5f3f8-2ac3-4a2a-9d09-1a2f5a1d3c5e
```

The SU must acknowledge with `202 Accepted` and an empty body.

**EventNotification schema**

| Field | Required | Description |
|---|---|---|
| `id` | ✔ | UUID of the event notification |
| `eventType` | ✔ | Type of the event defined by the according stream, e.g. `order:partiallyFilled` |
| `eventSubscriptionId` | ✔ | Subscription that triggered the event |
| `resourceLink` | ✔ | Absolute or relative URL of the affected resource |
| `version` | – | Version of the notification schema |
| `creationDateTime` | – | Timestamp of the notification creation (ISO 8601) |

The notification is intentionally lightweight ("thin payload"): it must **not** contain CID or any other sensitive information. If the SU needs the full resource, it fetches it via the `resourceLink` using its regular (authenticated) API access.

## Error handling, retries and rate limiting

Delivery is considered **unsuccessful** if the SU

- does not respond within the maximum response time defined by the Business API owner,
- is unavailable/unreachable, or
- responds with any status other than `202`.

The implementing parties define the retry policy (maximum attempts and intervals). Events that could not be delivered remain available via **aggregated polling** during the retention period — this is the standard recovery mechanism.

Standardized error responses (`CommonErrorResponse`) are defined for `400`, `404`, `405`, `429`, `500`, `501`, `503` and `504`. On `429 Too Many Requests` the response may include a `Retry-After` header.

## Security

- All connections should use **mutual TLS**.
- Subscription management should be performed in the context of an **OAuth2 consent**; aggregated polling in the context of Service User authentication.
- Notifications **never carry sensitive business data**; the actual resource is always retrieved through the regular, authenticated business API.

