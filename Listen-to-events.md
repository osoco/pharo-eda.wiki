# Option A: A single event, several handlers
* If all handlers succeed, we can send the ACK.
* If any handler fail, we could add metadata about the handler, so the event ends up in a specific dlq allowing us identify which handler failed. Alternatively, we could enforce handlers are idempotent, and therefore there's no risk in sending the event again, even to those handlers that succeeded already.

# Option B: The event gets duplicated in several queues, one for each handler.
* ACK behavior shared with command handling.
* NACK makes the event end up in a handler-specific DLX.
* Makes RabbitMQ configuration trickier.
* When publishing events, we need to know the handlers in advance, and publish copies of the event with the handler-specific routing key.

# Other topics

## Who can handle events?

* Proposal: Aggregates, Services and ExternalServices

- Aggregates, for obvious reasons.
- Services, for behavior different from PharoEDA (generating events in response to messages).
- ExternalServices, for maintaining projections or read models based on external information.

## How do we support listening to internal events?

* Option A
  * Aggregates: They listen to internal events via PharoEDA's default life cycle. 
  * Services: They listen to internal events via Announcements.
  * ExternalServices: By definition, they cannot listen to internal events.

* Option B
  * PharoEDA asks each event whether it can be used as Announcement or not.