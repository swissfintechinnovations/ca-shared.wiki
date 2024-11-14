## Purpose
The main purpose of the Event Notification API is to ensure a reasonable degree of consistency between data in the Service Provider's (SP’s) golden source and the replicated data by Service User (SU), without having the SU to constantly initiate pull-requests to the SP.

Fine-grained subscription by the resource owner, as supported in many mobile apps (i.e. in an e-banking app: "Notify me about every incoming payment of CHF 1000 and more"), is outside the scope of this specification. The implementation of such functionality is the responsibility of the SU.

## Goals
Goals of the SFTI Event Notification API specification:
-    Define a swiss standard for the implementation of such APIs.
-    Must be adaptable to different business APIs.
-    Must be based on standard technologies.

## Terminology
-    Callback-URL (aka webhook): web address that’s called when a specific event occurs.
-    Event Notification: Is created when a resource changes its state (includes creation and deletion of the resource).
-    Subscription: an arrangement to receive event notifications.

## High-Level Feature Overview

-    Event Notification Service is built in a generic, extensible way to be utilized by any Business API.
-    Business API owner decides on support of Event Notifications API.
-    Each Business API has its own Event Notification implementation (if required), i.e. it has its own endpoints, own definition of event types and so on.
-    Only explicit subscriptions are supported, implicit subscriptions like resource-specific web-hooks are not supported.
-    For each consent, the SU creates a subscription with the wanted event types. When receiving notifications, the SU can determine the corresponding consent based on the Subscription ID. The SU can then call the resource link with the appropriate access token.
-    Generic properties of subscriptions are defined at bLink level, additional properties may be defined by the Business API owners as required.
-    Subscriptions are also to be created for aggregated polling.
-    Event Notifications contain basic information about the event type that triggered the response, e.g. "eventType": "Order:Cancelled".
-    The payload of the Event Notification holds common content fields (common for all APIs) and Business API-specific fields.
-    Real-time Event Notification ("push") and Aggregated Polling ("pull") may be implemented (generic specification provided by bLink) as required. It is the decision of the Business API owner whether to implement Event Notification and with which notification methods.
-    All connections are secured by mTLS.

## What are the Service User's options to stay in sync with the Service Provider?

There are basically three options to keep the data at the Service User in sync with the Service Provider's golden source:

1.    (Single) Polling: the SU regularly retrieves all resources one-by-one from the SP and updates copy of golden source accordingly.
2.    Real-time event notifications: Every time the SP updates a resource in the golden source, the SP sends a notification to inform the SU about the resource that has changed. The SU retrieves just the changed resource and updates copy of golden source accordingly.
3.    Aggregated polling: the SU regularly retrieves any new event notifications. Then the SU retrieves for each notification received the changed data and updates his data accordingly.

Every option has its pros and cons:
Option | Pro | Contra
-- | -- | --
Polling | - Very simple <br/> - Does not required any change | - Very inefficient for APIs with a lot of frequently changing data <br/> - This does not work for resources created by the SP: they are not known to the SU and therefore cannot be polled by it. 
Real-time event notifications | - Very efficient: Data is only updated when a change occurred <br/> - (Almost) real-time | - SP has to implement creation of event notifications <br/> - SP has to implement the "push"-mechanism <br/> - SU has to implement an endpoint to be able to receive notifications <br/> - SU has to open a hole in the firewall
Aggregated polling | - Very efficient: Data is only updated when a change occurred <br/> - SU does not have to implement an endpoint <br/> - SU does not have to open a hole in the firewall | - SP has to implement creation of event notifications <br/> - SP has to implement endpoint for fetching event notification

###  Polling
```mermaid
sequenceDiagram
    Note left of ServiceUser: A (v1)
    Note right of ServiceProvider: A (v1)
    ServiceUser ->> ServiceProvider: Fetch order A
    activate ServiceProvider
    ServiceProvider -->> ServiceUser: Return current version of order A (v1)
    deactivate ServiceProvider

    ServiceUser ->> ServiceProvider: Fetch order A
    activate ServiceProvider
    ServiceProvider -->> ServiceUser: Return current version of order A (v1)
    deactivate ServiceProvider


    CoreSystem -->> ServiceProvider: Partial fill on order A
    activate ServiceProvider
    ServiceProvider ->> ServiceProvider: Update order A to Version 2

    Note right of ServiceProvider: A (v2)
    deactivate ServiceProvider

    ServiceUser ->> ServiceProvider: Fetch order A
    activate ServiceProvider
    ServiceProvider -->> ServiceUser: Return current version of order A (v2)
    deactivate ServiceProvider
    Note over ServiceUser: Update order A to version 2
    Note left of ServiceUser: A (v2)
```

### Real-time event notifications
```mermaid
sequenceDiagram
    participant ServiceUser
    participant ServiceProvider
    Note left of ServiceUser: A (v1)
    Note left of ServiceUser: B (v1)

    CoreSystem -->> ServiceProvider: Partial fill on order A
    activate ServiceProvider
    ServiceProvider ->> ServiceProvider: Update order A to Version 2
    ServiceProvider ->> ServiceUser: Send event notification for Order A (v2)
    deactivate ServiceProvider
    activate ServiceUser
    ServiceUser -->> ServiceProvider: Return "notification accepted"

    Note over ServiceUser: Fetch order A to get updated data

    ServiceUser ->> ServiceProvider: Fetch order A
    activate ServiceProvider
    ServiceProvider -->> ServiceUser: Return current version of order A (v2)
    deactivate ServiceProvider
    Note over ServiceUser: Update order A to version 2
    Note left of ServiceUser: A (v2)
    deactivate ServiceUser

    CoreSystem -->> ServiceProvider: Partial fill on order B
    activate ServiceProvider
    ServiceProvider ->> ServiceProvider: Update order B to Version 2
    ServiceProvider ->> ServiceUser: Send event notification for Order B (v2)
    deactivate ServiceProvider
    activate ServiceUser
    ServiceUser -->> ServiceProvider: Return "notification accepted"

    Note over ServiceUser: Fetch order B to get updated data

    ServiceUser ->> ServiceProvider: Fetch order B
    activate ServiceProvider
    ServiceProvider -->> ServiceUser: Return current version of order B (v2)
    deactivate ServiceProvider
    Note over ServiceUser: Update order B to version 2
    Note left of ServiceUser: B (v2)
    deactivate ServiceUser
```

### Aggregated polling
```mermaid
sequenceDiagram
    participant ServiceUser
    participant ServiceProvider
    
    Note left of ServiceUser: A (v1)
    Note left of ServiceUser: B (v1)

    CoreSystem -->> ServiceProvider: Partial fill on order A
    activate ServiceProvider
    ServiceProvider ->> ServiceProvider: Update order A to Version 2
    Note over ServiceProvider: Store Event-Notification for A (v2)
    deactivate ServiceProvider

    CoreSystem -->> ServiceProvider: Partial fill on order B
    activate ServiceProvider
    ServiceProvider ->> ServiceProvider: Update order B to Version 2
    Note over ServiceProvider: Store Event-Notification for B (v2)
    deactivate ServiceProvider

    ServiceUser ->> ServiceProvider: Fetch new event notifications
    activate ServiceProvider
    activate ServiceUser
    Note over ServiceProvider: Load Event-Notifications for A (v2) and B (v2)
    ServiceProvider -->> ServiceUser: Return current event notifications
    deactivate ServiceProvider

    Note over ServiceUser: identify entities to be updated

    ServiceUser ->> ServiceProvider: Fetch order A
    activate ServiceProvider
    ServiceProvider -->> ServiceUser: Return current version of Order A (v2)
    deactivate ServiceProvider
    Note over ServiceUser: Update order A to version 2
    Note left of ServiceUser: A (v2)

    ServiceUser ->> ServiceProvider: Fetch order B
    activate ServiceProvider
    ServiceProvider -->> ServiceUser: Return current version of Order B (v2)
    deactivate ServiceProvider
    Note over ServiceUser: Update order B to version 2
    Note left of ServiceUser: B (v2)
    deactivate ServiceUser
```

