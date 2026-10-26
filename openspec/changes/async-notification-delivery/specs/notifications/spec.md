## MODIFIED Requirements

### Requirement: Notification Sender Registry

Keel SHALL continue to provide a notification subsystem that lets external systems receive image-update events via single-direction (outbound) senders. Events below `NOTIFICATION_LEVEL` reach no sender. Senders register by name and are unregistered when their configuration reports them as not configured. How events are delivered to each sender and retried is defined by the delivery requirements of this specification.

#### Scenario: Built-in senders are registered at startup

- **WHEN** Keel starts with default build tags
- **THEN** the registered sender set MUST include at minimum: `slack`, `teams`, `discord`, `mattermost`, `mail`, `webhook`, `auditor`
- **AND** non-HipChat senders MAY keep their existing registration mechanism (blank import or runtime registration)

#### Scenario: HipChat sender is no longer available

- **WHEN** a user configures `HIPCHAT_TOKEN` (or any `HIPCHAT_*` environment variable)
- **THEN** the variable MUST be silently ignored (no HipChat sender is registered)
- **AND** the value MUST NOT cause Keel to crash or emit a startup error

#### Scenario: Slack notification sender keeps using bot-style token

- **WHEN** `SLACK_BOT_TOKEN`, `SLACK_BOT_NAME`, `SLACK_CHANNELS` are set
- **THEN** the Slack notification sender MUST initialise and deliver messages to the listed channels using the Slack Web API
- **AND** the message MUST be sent without requiring the deleted `SLACK_APP_TOKEN` / `SLACK_APPROVALS_CHANNEL` variables

## ADDED Requirements

### Requirement: Non-Blocking Notification Dispatch

The notification dispatcher's `Send` SHALL drop events below `NOTIFICATION_LEVEL`, hand every other event to each registered sender's delivery queue, and return `nil` without waiting for any sender to deliver it. `Send` MUST NOT return a delivery error and MUST NOT block on a slow, failing or blocked sender.

#### Scenario: Send returns while a sender is blocked

- **GIVEN** a registered sender whose delivery call does not return
- **WHEN** a provider calls `Send` with an event at or above the configured level
- **THEN** `Send` MUST return `nil` without waiting for that sender

#### Scenario: Send returns nil when delivery fails

- **GIVEN** a registered sender whose every delivery attempt fails
- **WHEN** `Send` is called with an event at or above the configured level
- **THEN** `Send` MUST return `nil`

#### Scenario: Events below the configured level reach no sender

- **GIVEN** `NOTIFICATION_LEVEL=info`
- **WHEN** `Send` is called with a `debug` event
- **THEN** the event MUST NOT be delivered to any sender, including the auditor

#### Scenario: Send does not wait for the audit write

- **GIVEN** the auditor's queue has room and the store accepts the write
- **WHEN** a provider sends a `success` event after updating a resource
- **THEN** the auditor's delivery MUST write the event to `audit_logs`
- **AND** `Send` MUST NOT wait for that write to complete

### Requirement: Independent Per-Sender Delivery

Each registered sender SHALL receive events through its own delivery queue, processed in the order the events were sent. A sender that is slow, failing, retrying or blocked MUST delay only its own queue and MUST NOT prevent or delay delivery to any other sender. The auditor is one of these senders and follows the same queue, retry, drop and shutdown rules.

#### Scenario: One sender exhausting its attempts does not stop the others

- **GIVEN** a sender whose every delivery attempt fails, a second sender that succeeds, and an auditor whose queue has room and whose store accepts the write
- **WHEN** `Send` is called with an event at or above the configured level
- **THEN** the second sender MUST receive the event without waiting for the failing sender's retries
- **AND** the auditor MUST record the event

#### Scenario: Per-sender order is preserved

- **WHEN** `Send` is called with event A and then event B
- **THEN** each sender MUST receive A before B

### Requirement: Retry Inside Each Sender's Delivery

For each queued event, a sender's delivery SHALL make up to the configured number of attempts (10 in Keel's startup configuration), waiting an exponential backoff between attempts that starts at 1 second, doubles, and is capped at 15 minutes. After the last failed attempt the event MUST be dropped for that sender with a warning log naming the sender, and delivery MUST continue with the sender's next event.

#### Scenario: Failing sender is attempted the configured number of times

- **GIVEN** a sender whose delivery fails and a configured attempt count of 2
- **WHEN** an event is queued for it
- **THEN** the sender MUST be called exactly twice for that event, about 1 second apart
- **AND** a warning MUST be logged that the notification was given up for that sender

#### Scenario: Next event is delivered after giving up

- **GIVEN** a sender that failed every attempt for event A
- **WHEN** event B is queued for it and delivery succeeds
- **THEN** the sender MUST receive event B

### Requirement: Bounded Per-Sender Queue

Each sender's delivery queue SHALL hold at most 100 events waiting for delivery. When a sender's queue is full, `Send` MUST drop the event for that sender only, log a warning naming the sender and the notification, and still hand the event to every other sender whose queue has room.

#### Scenario: Full queue drops the event for that sender only

- **GIVEN** a sender that is blocked delivering one event and has 100 more events queued
- **WHEN** `Send` is called with another event
- **THEN** `Send` MUST return without blocking
- **AND** the event MUST NOT be delivered to the blocked sender, and a warning MUST be logged
- **AND** every other sender whose queue has room MUST receive the event

### Requirement: Delivery Stops On Shutdown

When the context given to the notification dispatcher is cancelled, no new delivery attempt SHALL start: a pending backoff wait MUST be abandoned and queued events MUST be discarded without delivery or a log entry. A sender call already in progress is not interrupted; that sender's delivery stops when the call returns. Delivery at shutdown is not guaranteed. Unregistering a sender MUST stop its delivery in the same way.

#### Scenario: Cancellation abandons a pending retry

- **GIVEN** a sender whose first attempt failed and which is waiting to retry
- **WHEN** the dispatcher's context is cancelled
- **THEN** the sender MUST NOT be called again for that event

#### Scenario: Queued events are discarded after cancellation

- **GIVEN** a sender blocked in a delivery call with further events queued behind it
- **WHEN** the dispatcher's context is cancelled and the blocked call then returns
- **THEN** the sender MUST NOT be called for any of the queued events

#### Scenario: Unregistered sender receives no further events

- **GIVEN** a sender that has received every event sent to it so far
- **WHEN** the sender is unregistered and `Send` is called afterwards
- **THEN** the unregistered sender MUST NOT receive the event
