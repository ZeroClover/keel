## ADDED Requirements

### Requirement: Helm 3 Release Listing

When the Helm 3 provider lists releases, it SHALL return, per namespace and release name, the highest non-`superseded` revision, and only if its status is `deployed` or `failed`; while storage is unchanged this equals Helm's default list across all namespaces with no limit. It MUST select revisions by Helm storage labels and MUST NOT read or decode `superseded` revisions.

#### Scenario: Superseded history is not read

- **GIVEN** release `apps/web` has revisions 1–9 with status `superseded` and revision 10 with status `deployed`
- **WHEN** the Helm 3 provider lists releases
- **THEN** the result MUST contain `apps/web` revision 10
- **AND** revisions 1–9 MUST NOT be requested from Helm storage

#### Scenario: Latest failed revision is listed

- **GIVEN** release `apps/api` has revision 1 `deployed` and revision 2 `failed`
- **WHEN** the Helm 3 provider lists releases
- **THEN** the result MUST contain `apps/api` revision 2 and no other revision of `apps/api`

#### Scenario: Release with a pending latest revision is not listed

- **GIVEN** release `apps/worker` has revision 2 `deployed` and revision 3 `pending-upgrade`
- **WHEN** the Helm 3 provider lists releases
- **THEN** the result MUST NOT contain `apps/worker`

#### Scenario: Uninstalled release is not listed

- **GIVEN** release `apps/old` was uninstalled with `--keep-history`, so its latest revision is `uninstalled`
- **WHEN** the Helm 3 provider lists releases
- **THEN** the result MUST NOT contain `apps/old`

#### Scenario: Same name in two namespaces

- **GIVEN** release `web` exists in namespaces `a` (revision 2 `deployed`) and `b` (revision 1 `deployed`)
- **WHEN** the Helm 3 provider lists releases
- **THEN** the result MUST contain both `a/web` revision 2 and `b/web` revision 1

### Requirement: Helm 3 Release Listing Failure Is Not Fatal

Once the Helm action configuration has been initialized, a failure to list Helm releases (an unreachable Kubernetes API server or an error from a Helm storage query) SHALL be logged at error level and returned to the caller, and MUST NOT terminate the Keel process. Releases are listed again at the next discovery or the next event.

#### Scenario: API server unreachable during discovery

- **GIVEN** the Helm 3 provider is enabled
- **WHEN** the Kubernetes API server is unreachable while Helm releases are listed during tracked-image discovery
- **THEN** Keel MUST log the error at error level and keep running
- **AND** images tracked by the Kubernetes provider MUST still be discovered in the same pass
- **AND** Helm release images MUST be discovered again at the first later discovery whose listing succeeds

#### Scenario: Storage error while handling an event

- **GIVEN** the Helm 3 provider is enabled
- **WHEN** a Helm storage query returns an error while the Helm 3 provider lists releases to handle an image event
- **THEN** the Helm 3 provider MUST log the failure and skip that event
- **AND** Keel MUST keep running and keep processing later events
