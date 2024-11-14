## Features
-    Notification contains a set of fields common to all Business APIs.
-    Defined retry policy per Business API (as part of Event Notification part of the Business API specification).
-    There is no recovery mechanism for missed/lost notifications apart from Aggregated Polling (as in OB, Business API must take this into account).
-    The notification requests are formatted as JSON.

> [!NOTE]
> When using the real-time notification API, the SP, in the position of the notification sender, and the SU, in the position of the notification recipient, are in reversed roles compared to normal API use.

## Data model
The notification request shall contain a set of common fields and optionally a set of Business API specific fields:

Fields | Type
-- | --
Common fields | `resourceLink [1..1]` <br/> `eventType [1..1]`
Business API specific fields | ???

The notification request shall contain the following field(s):
- `resourceLink [1..1]`
- `eventType [1..1]`

The list of supported EventTypes and any additional fields are to be defined by the Business API owners as required.
The list of supported States and any additional fields (as required) is defined by the Business API owner.

The API Specific Part may contain useful information to update the Resource at the SU, e.g. new account balance, fill/price on (partial) order execution.

> [!NOTE]
> The notification request shall not include CID or any other sensitive information.

## Flow
Diagram  
```mermaid
sequenceDiagram
    participant SU
    participant bLink
    participant ResourceServer
    participant NotificationService

    Note over SU,NotificationService: Step 1: Deliver Event Notification
    loop Retry Until Successful (as per retry policy)
        activate NotificationService
        NotificationService ->> bLink: POST (blink-event-notification-uri), EventNotification
        activate bLink
        bLink ->> SU: POST (su-event-notification-uri), EventNotification
        activate SU
        SU ->> SU: Lookup consent/RO using eventSubscriptionId
        alt Success
            SU -->> bLink: HTTP 202 (Accepted)
            bLink -->> NotificationService: HTTP 202 (Accepted)
        else failure
            SU -->> bLink: HTTP 400/500
            deactivate SU
            bLink -->> NotificationService: HTTP 400/500
            deactivate bLink
            deactivate NotificationService
        end
    end

    Note over SU,NotificationService: Step 2: Optionally fetch resource
    opt if SU requires full resource
        activate SU
        SU ->> bLink: GET resource
        activate bLink
        bLink ->> ResourceServer: GET resource
        activate ResourceServer
        ResourceServer -->> bLink: HTTP 200 (OK), Resource
        deactivate ResourceServer
        bLink -->> SU: HTTP 200 (OK), Resource
        deactivate SU
    end
```


**Description "Real-time Notification" [Step 1]**

1. SP posts notification request to SU.
Example:
```
POST /api/bankingservices/b-link/order-placement/v1/event-notifications/orders HTTP/1.1
host: api-cert.six-group.com
content-type: application/json
x-corapi-target-id: 123456
x-corapi-api-version: 1.0
x-corapi-event-type: "Order:Partially_Filled"
x-corapi-event-id: 120066c9-58a1-432b-aa60-712fae7f143e
x-corapi-event-created-at: "2022-10-26T07:58:30.996+0100"
x-corapi-event-subscription-id: "7c5f40fc-1b29-4263-a2dd-e127a22a947f"
```
```
{
    "version": "1.0",
    "eventType": "Order:Partially_Filled",
    "eventSubscriptionId": "7c5f40fc-1b29-4263-a2dd-e127a22a947f",
    "resourceLink": "/api/bankingservices/b-link/order-placement/v1/orders/abcd1234",
    "created": "2022-10-26T07:58:30.996+0100",
    "id": "120066c9-58a1-432b-aa60-712fae7f143e"
}
```

2. Using the EventSubscriptionId the SU looks up the corresponding consent.

3. SU returns response with HTTP code 2xx with an **empty response body**.

Example:
```
HTTP/1.1 202 Accepted
content-type: application/json
```

**Additional example: ISO20022 account statement notification (version 1)**
```
POST /api/bankingservices/b-link/account-information-service/v2/event-notifications/iso20022/statements HTTP/1.1
host: api-cert.six-group.com
content-type: application/json
x-corapi-target-id: 123456
x-corapi-api-version: 1.0
x-corapi-event-type: "ISOStatement:Created"
x-corapi-event-id: b638799d-bbad-4156-b103-dfa7905347d2
x-corapi-event-created-at: "2022-10-26T07:58:30.996+0100"
x-corapi-event-subscription-id: "320e6ced-0d66-45de-8b0f-05ddf7a33b74"
```

```
{
  "version": "1.0",
  "eventSubscriptionId": "320e6ced-0d66-45de-8b0f-05ddf7a33b74",
  "eventType": "ISOStatement:Created",
  "resourceLink": "/api/bankingservices/b-link/account-information-service/v2/iso20022/statements/xyz1234",
  "created": "2022-10-26T07:58:30.996+0100",
  "id": "b638799d-bbad-4156-b103-dfa7905347d2"
}
```
Remark 1: the reportId (xyz1234) alone is not sufficient for the SU to determine the owner of the corresponding account. For this the account ID would be required. See example version 2.

Remark 2: the event-type codes shown in the example are fictitious.


**Description "Optionally fetch resource" [Step 2]**

1. SU fetches resource.

Example:
```
GET /api/bankingservices/b-link/order-placement/v1/orders/abcd1234 HTTP/1.1
host: api-cert.six-group.com
content-type: application/json
x-corapi-target-id: 99999
authorization: bearer 65a8e1a2-7189-460a-a9c9-dadd6b426926
```

2. SP returns resource.

Example:
```
HTTP/1.1 200 OK
content-type: application/json

{
/* order object as JSON */
}
```


## Endpoints
The notification endpoints of the SUs are registered in a directory.

For every type of resource there is a distinct notification endpoint.

Examples:
/api/bankingservices/b-link/custody-services/v1/event-notifications/customerAccounts
/api/bankingservices/b-link/custody-services/v1/event-notifications/positions

##  Rate-limiting
When an SP sends too many requests in a given amount of time the SU shall respond with HTTP 429 (Too many requests). This response may contain a Retry-After header indicating how long the SP must wait before making a new request (see https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429).

## Timeouts
The Business API owner may define a maximum response time for the SU.

## Error handling and retries

On the following occasions the event delivery is considered to be unsuccessful, and therefore it will be retried:

-    The SU does not respond within maximum response time defined for this API.
-    The SU's notification endpoint is unavailable or unreachable.
-    The SU responds with any HTTP code other than 202.

The maximum number of retries as well as the time-interval between retries is defined by the Business API owner.

Events that can still not be delivered after retrying shall remain available for collection via aggregated polling throughout the retention period.









