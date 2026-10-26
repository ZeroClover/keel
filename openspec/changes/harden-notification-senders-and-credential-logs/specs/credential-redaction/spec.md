## Purpose

Keep credentials that reach Keel through env vars, Kubernetes Secrets or HTTP requests out of its log output and error messages, and define what Keel logs in their place.

## ADDED Requirements

### Requirement: Notification Endpoints Are Logged As Scheme And Host

The `teams`, `discord`, `mattermost` and `webhook` senders SHALL NOT write the path, query, fragment or userinfo of their configured endpoint URL to any log entry or returned error, at any log level. Where an endpoint is identified, only its `scheme://host[:port]` SHALL appear; an endpoint that cannot be parsed into a scheme and host SHALL appear as `[REDACTED]`.

#### Scenario: Configured endpoint is logged without its secret

- **GIVEN** the log level is `debug`
- **AND** `WEBHOOK_ENDPOINT`, `MATTERMOST_ENDPOINT`, `DISCORD_WEBHOOK_URL` or `TEAMS_WEBHOOK_URL` is set to `https://SECRETUSER:SECRETPASS@hooks.example.com/hooks/SECRETPATH?token=SECRETQUERY`
- **WHEN** the matching sender is configured
- **THEN** the captured log output MUST contain `https://hooks.example.com`
- **AND** it MUST NOT contain `SECRETPATH`, `SECRETQUERY`, `SECRETUSER` or `SECRETPASS`

#### Scenario: Invalid endpoint error does not echo the input

- **GIVEN** one of the four endpoint variables is set to a value without both a scheme and a host that contains the string `SECRETVALUE`, such as `SECRETVALUE-not-a-url` or `/SECRETVALUE`
- **WHEN** the matching sender is configured
- **THEN** `Configure` MUST return `false` and a non-nil error
- **AND** neither the error text nor the captured log output at `debug` level MUST contain `SECRETVALUE`

#### Scenario: Network failure error does not carry the full URL

- **GIVEN** one of the four senders is configured with an endpoint whose path contains `SECRETPATH` and whose host refuses connections
- **WHEN** the sender sends a notification
- **THEN** `Send` MUST return a non-nil error
- **AND** the error text MUST NOT contain `SECRETPATH`
- **AND** no log entry the dispatcher writes for that failure MUST contain `SECRETPATH`

### Requirement: Notification Delivery Errors Do Not Echo Response Data

When a `teams`, `discord`, `mattermost` or `webhook` delivery fails, the returned error SHALL be built only from the endpoint's `scheme://host`, the numeric status code with its standard status text, or a transport failure reason that contains only addresses, resolver names and fixed messages. It SHALL NOT contain a `Location` header value, the response's reason phrase, or any other text taken from the response.

#### Scenario: Status error does not carry the redirect target

- **GIVEN** one of the four senders is configured with an endpoint that answers `307` with `Location: https://other.example.com/SECRETLOCATION`, or with the malformed `Location: https://other.example.com/SECRETLOCATION%zz`
- **WHEN** the sender sends a notification
- **THEN** the returned error MUST contain `307`
- **AND** it MUST NOT contain `SECRETLOCATION`

#### Scenario: Status error does not carry the server's reason phrase

- **GIVEN** one of the four senders is configured with an endpoint that answers with the status line `HTTP/1.1 500 SECRETREASON`
- **WHEN** the sender sends a notification
- **THEN** the returned error MUST contain `500`
- **AND** it MUST NOT contain `SECRETREASON`

#### Scenario: Malformed response does not leak its headers

- **GIVEN** one of the four senders is configured with an endpoint whose server answers `307` with a `Location` header that points at a second server, contains `SECRETPATH`, and ends in an invalid header byte
- **WHEN** the sender sends a notification
- **THEN** `Send` MUST return a non-nil error
- **AND** the second server MUST receive no request
- **AND** neither the returned error nor any log entry the dispatcher writes for that failure MUST contain `SECRETPATH`

### Requirement: HTTP API Authentication Failures Do Not Log Credentials

When a request to a route protected by Keel's HTTP authentication fails authentication, Keel SHALL NOT write the attempted password, the presented bearer token, or the `Authorization` header value to any log entry, at any log level. It MAY log the username and the reason for the failure.

#### Scenario: Wrong Basic-auth password is not logged

- **GIVEN** Keel's HTTP authentication is enabled with username `admin` and password `right-password`
- **AND** the log level is `debug`
- **WHEN** a request to a protected route presents Basic auth `admin` / `WRONGPASSWORD`
- **THEN** Keel MUST respond `401 Unauthorized`
- **AND** the captured log output MUST NOT contain `WRONGPASSWORD`

#### Scenario: Rejected bearer token is not logged

- **GIVEN** Keel's HTTP authentication is enabled and the log level is `debug`
- **WHEN** a request to a protected route presents `Authorization: Bearer <token>` where `<token>` is not a valid Keel token
- **THEN** Keel MUST respond `401 Unauthorized`
- **AND** the captured log output MUST NOT contain `<token>`

#### Scenario: Signed token without a username claim is not logged

- **GIVEN** a token signed with Keel's JWT secret whose claims have no `username`
- **WHEN** the token is presented for authentication with the log level at `debug`
- **THEN** authentication MUST fail
- **AND** the captured log output MUST NOT contain the token

### Requirement: Image Pull Secret Data Is Not Logged

When Keel reads an image pull secret referenced by a tracked image, it SHALL NOT write any Secret data value, decoded or raw, to any log entry, at any log level. Log entries about that Secret MAY include its namespace, name, type, data key names and the error reason.

#### Scenario: Undecodable docker config is not logged

- **GIVEN** a tracked image references a `kubernetes.io/dockerconfigjson` Secret whose `.dockerconfigjson` value is malformed JSON containing `SECRETDATA`
- **WHEN** Keel looks up credentials for that image with the log level at `debug`
- **THEN** the lookup MUST skip that Secret
- **AND** the captured log output MUST NOT contain `SECRETDATA`

#### Scenario: Secret missing the expected key is logged by key names only

- **GIVEN** a tracked image references a `kubernetes.io/dockercfg` Secret that has no `.dockercfg` key and has a key `other` whose value is `SECRETDATA`
- **WHEN** Keel looks up credentials for that image with the log level at `debug`
- **THEN** the log entry about that Secret MUST name the key `other`
- **AND** no log entry MUST contain the value of `other` in any form, neither as the string `SECRETDATA` nor as its byte values
