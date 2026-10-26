## ADDED Requirements

### Requirement: Resource Event Buffer Keeps One Entry Per Resource

Keel SHALL pass the add, update and delete events of its Deployment, StatefulSet, DaemonSet and CronJob informers to the resource cache through one buffer that holds at most one pending entry per resource. A resource MUST be identified by its object type and UID, or by type, namespace and name when the UID is empty; a deleted-final-state-unknown tombstone MUST be identified by the object it wraps. Events of different resources MUST NOT be merged.

#### Scenario: Recreated object with the same name is not merged

- **WHEN** an add for Deployment `same-name` with UID `old-uid` is pending and an add for Deployment `same-name` with UID `new-uid` arrives
- **THEN** the buffer MUST hold two entries, delivered in arrival order

#### Scenario: Tombstone is matched to its object

- **WHEN** an update for a Deployment is pending and a delete arrives whose object is a tombstone wrapping that Deployment
- **THEN** the buffer MUST hold one entry for that Deployment

### Requirement: Resource Event Buffer Merges To The Latest State

When an event arrives for a resource that already has a pending entry, the buffer SHALL replace that entry's event with one that carries the resource's latest state, and the entry MUST keep its place in the queue. A pending add stays an add (keeping its initial-list flag); a pending update stays an update from its original old state; a pending delete followed by an add or update becomes an update from the deleted state; an arriving delete replaces any pending event.

#### Scenario: Repeated updates reach the cache as the latest state

- **WHEN** an update of a Deployment from resource version 0 to 1 is pending and an update of the same Deployment from 1 to 2 arrives
- **THEN** the buffer MUST hold one entry for that Deployment, an update from version 0 to version 2
- **AND** the resource cache MUST end with version 2 of the Deployment

#### Scenario: Add followed by update stays an add

- **WHEN** an add of a Deployment at version 1 is pending and an update of it to version 2 arrives
- **THEN** the buffer MUST hold one entry for that Deployment, an add of version 2 with the pending add's initial-list flag

#### Scenario: Delete followed by add becomes an update

- **WHEN** a delete of a resource at version 3 is pending and an add of the same resource at version 4 arrives
- **THEN** the buffer MUST hold one entry for that resource, an update from version 3 to version 4

#### Scenario: Delete wins over a pending update

- **WHEN** an update for a Deployment is pending and a delete for that Deployment arrives
- **THEN** the buffer MUST hold one entry for that Deployment, the arriving delete

### Requirement: Resource Event Buffer Delivers Serially

The resource event buffer SHALL deliver pending entries in the order their resources were first queued, from a single goroutine, one entry at a time.

#### Scenario: Events are delivered one at a time

- **WHEN** many producers send many events for many resources concurrently
- **THEN** the cache handler MUST never run concurrently with itself
- **AND** while Keel is running, every resource MUST eventually reach the cache in its latest state

### Requirement: Resource Event Buffer Applies Backpressure

The resource event buffer SHALL hold at most 128 pending resources and MUST NOT drop an event while it is running. An event for a resource that is already pending MUST be merged without waiting, even when the buffer is full. An event for a new resource that arrives while 128 resources are pending MUST wait until the consumer takes an entry.

#### Scenario: New resource waits at capacity

- **WHEN** 128 resources are pending and an add for a resource that is not pending arrives
- **THEN** that add MUST NOT return until the consumer has taken an entry
- **AND** the add MUST then be queued and delivered

#### Scenario: Pending resource is merged at capacity

- **WHEN** 128 resources are pending and an update for one of them arrives
- **THEN** the update MUST be merged into that resource's entry and return without waiting

### Requirement: Resource Event Buffer Saturation Is Observable

Each event that has to wait for space in the resource event buffer SHALL increment the Prometheus counter `kubernetes_event_buffer_backpressure_total` exactly once. A waiting event MUST log the warning `event buffer saturated; applying backpressure`, with the capacity and event type, unless that warning was logged less than one minute earlier. The buffer MUST NOT log a line for every event while it is full.

#### Scenario: Saturation is counted and logged once

- **WHEN** an event for a new resource waits because the buffer is full, and no saturation warning was logged in the last minute
- **THEN** `kubernetes_event_buffer_backpressure_total` MUST increase by 1
- **AND** the saturation warning MUST be logged once

#### Scenario: Merged event is not counted

- **WHEN** an event is merged into a pending entry while the buffer is full
- **THEN** `kubernetes_event_buffer_backpressure_total` MUST NOT increase and no warning MUST be logged for it

### Requirement: Resource Event Buffer Stops With Keel

When Keel's run group stops, the resource event buffer SHALL stop delivering events and discard every pending entry, logging a warning with the number discarded when it is not zero. Every producer waiting on a full buffer MUST return, and every event that arrives after the stop MUST return without being queued, so that the informers can finish stopping.

#### Scenario: Waiting producer is released at stop

- **WHEN** an informer is waiting to queue an event on a full buffer and Keel's run group stops
- **THEN** that informer's event call MUST return without the event being delivered
- **AND** the buffer's delivery loop MUST exit

### Requirement: Provider Submit After Stop

Once a Kubernetes or Helm 3 provider has been stopped, its `Submit` SHALL return an error immediately without queuing the event, and a `Submit` that is waiting on the provider's full event queue MUST return an error when the provider is stopped. Before the stop, `Submit` MUST keep its behavior: it returns `nil` once the event is queued and waits while the queue (100 events) is full.

#### Scenario: Submit after Stop fails fast

- **WHEN** a provider has been stopped and a trigger submits an event
- **THEN** `Submit` MUST return a non-nil error immediately
- **AND** the event MUST NOT be queued

#### Scenario: Stop releases a blocked Submit

- **WHEN** a provider's event queue is full, a trigger is waiting in `Submit`, and the provider is stopped
- **THEN** that `Submit` MUST return a non-nil error

#### Scenario: Other providers still receive the event

- **WHEN** one provider returns an error from `Submit`
- **THEN** the provider registry MUST log the error and still submit the event to every other provider
