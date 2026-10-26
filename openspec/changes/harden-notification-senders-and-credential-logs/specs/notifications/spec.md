## ADDED Requirements

### Requirement: HTTP Sender Success Statuses

The `teams`, `discord`, `mattermost` and `webhook` senders SHALL report a notification as delivered when, and only when, the endpoint answers the POST with a status code from 200 to 299 inclusive. Any other status SHALL be returned to the dispatcher as a send error that names the status.

#### Scenario: Any 2xx status is a successful delivery

- **GIVEN** one of the `teams`, `discord`, `mattermost` or `webhook` senders is configured with an endpoint
- **WHEN** the endpoint answers the notification POST with `200`, `201`, `202` or `204`
- **THEN** the sender's `Send` MUST return no error, so the dispatcher sees a successful delivery

#### Scenario: Non-2xx status is a failed delivery

- **GIVEN** one of the `teams`, `discord`, `mattermost` or `webhook` senders is configured with an endpoint
- **WHEN** the endpoint answers the notification POST with `400` or `500`
- **THEN** the sender's `Send` MUST return an error that contains the status code and states that a 2xx status was expected

### Requirement: HTTP Sender Redirect Handling

The `teams`, `discord`, `mattermost` and `webhook` senders SHALL NOT follow HTTP redirects. A `3xx` answer to the notification POST SHALL be a failed delivery reported like any other non-2xx status, and the sender MUST NOT send any request to the redirect target.

#### Scenario: Redirect is reported, not followed

- **GIVEN** one of the `teams`, `discord`, `mattermost` or `webhook` senders is configured through its environment variable with an endpoint that answers `307 Temporary Redirect` with a `Location` header pointing at a second server
- **WHEN** the sender sends a notification
- **THEN** `Send` MUST return an error that contains `307` and states that a 2xx status was expected
- **AND** the second server MUST receive no request

#### Scenario: Body-less GET after 302 no longer counts as delivered

- **GIVEN** a configured `webhook` sender whose endpoint answers `302 Found` with a `Location` header pointing at a server that answers every request with `200`
- **WHEN** the sender sends a notification
- **THEN** `Send` MUST return an error that contains `302`
- **AND** the redirect target MUST receive no request
