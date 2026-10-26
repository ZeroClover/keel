## ADDED Requirements

### Requirement: Tag Listing After a Cursor Tag

When `Opts.After` is set, `DefaultClient.Get` SHALL request `/v2/<name>/tags/list?last=<After>` and follow its pagination links. It returns that cursor result only when the checks in "Cursor Result Requires Non-Lexical Order" pass, and otherwise every tag, as `Get` does when `After` is empty, or an error, as that requirement states. The `Client` interface MUST NOT change. The HTTPS-to-HTTP retry for insecure registries applies to the cursor listing too.

#### Scenario: Cursor listing follows pagination

- **GIVEN** a registry that returns `["pr-1", "pr-2"]` for `last=v1.0.0` with a `Link` to `last=pr-2`, and `["v1.1.0"]` for `last=pr-2`
- **WHEN** `Get` is called with `After: "v1.0.0"`
- **THEN** the requested cursors MUST be `v1.0.0` then `pr-2`
- **AND** the returned tags MUST be `["pr-1", "pr-2", "v1.1.0"]`

#### Scenario: Empty After keeps the plain listing

- **WHEN** `Get` is called with `After: ""`
- **THEN** the client MUST list every tag without a `last` parameter on the first request

### Requirement: Cursor Result Requires Non-Lexical Order

A cursor result SHALL be used only when the registry is shown not to list tags in ascending byte order: a returned tag sorts before `After`, or else the first page of the plain listing is not sorted. A sorted first page MUST lead to a full listing. An empty cursor result is used only if a manifest request for `After` succeeds. A 404 leads to a full listing. Any other error, including one from the first-page request, MUST be returned without a full listing.

#### Scenario: Push-order registry returns only later tags

- **GIVEN** a registry that lists tags in push order `["v1.0.0", "main", "pr-1", "v1.1.0", "v1.0.1"]` and treats `last` as a position in that order
- **WHEN** `Get` is called with `After: "v1.0.0"`
- **THEN** the returned tags MUST be `["main", "pr-1", "v1.1.0", "v1.0.1"]`

#### Scenario: Push-order registry whose later tags all sort higher

- **GIVEN** the same push-order registry
- **WHEN** `Get` is called with `After: "pr-1"`, so the cursor result `["v1.1.0", "v1.0.1"]` contains no tag that sorts before `pr-1`
- **THEN** the client MUST read the first page of the plain listing, which is not sorted
- **AND** the returned tags MUST be `["v1.1.0", "v1.0.1"]`

#### Scenario: Push-order registry with nothing newer

- **GIVEN** the same push-order registry
- **WHEN** `Get` is called with `After: "v1.0.1"`
- **THEN** the returned tag list MUST be empty

#### Scenario: Unknown cursor tag falls back to every tag

- **GIVEN** the same push-order registry, which returns no tags for an unknown cursor and 404 for its manifest
- **WHEN** `Get` is called with `After: "v0.9.0"`
- **THEN** the returned tags MUST be every tag of the repository

#### Scenario: Lexical registry falls back to every tag

- **GIVEN** a registry that lists `["v1.0.0", "v1.10.0", "v1.9.0", "v1.9.1"]` in ascending byte order and treats `last` lexically
- **WHEN** `Get` is called with `After: "v1.0.0"`
- **THEN** the returned tags MUST be `["v1.0.0", "v1.10.0", "v1.9.0", "v1.9.1"]`

#### Scenario: Lexical registry with the cursor sorting last

- **GIVEN** a lexical registry that lists `["v1.0.0", "v1.10.0", "v1.9.0"]`
- **WHEN** `Get` is called with `After: "v1.9.0"`, so the cursor result is empty
- **THEN** the returned tags MUST be `["v1.0.0", "v1.10.0", "v1.9.0"]`, so `v1.10.0` is not missed

#### Scenario: Manifest error is returned instead of a full walk

- **GIVEN** a push-order registry whose cursor result for `After` is empty and whose manifest request for `After` returns HTTP 429
- **WHEN** `Get` is called with that `After`
- **THEN** `Get` MUST return an error
- **AND** the client MUST NOT list every tag

#### Scenario: First-page error is returned instead of a full walk

- **GIVEN** a registry whose cursor result for `After` contains no tag sorting before `After`, and whose plain first-page request returns HTTP 429
- **WHEN** `Get` is called with that `After`
- **THEN** `Get` MUST return an error
- **AND** the client MUST NOT list every tag
