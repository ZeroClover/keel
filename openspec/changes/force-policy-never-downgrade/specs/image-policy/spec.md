## ADDED Requirements

### Requirement: Force Never-Downgrade Rule

A *semver tag* is a tag that `github.com/Masterminds/semver/v3` `NewVersion` parses, the parser the `semver:` policy uses. Under the *never-downgrade rule*, `force` and `force:created` SHALL treat a tag that differs from the current tag as admissible unless both are semver tags and the tag's version is not strictly greater than the current version. If either tag is not a semver tag, the tag MUST be admissible. The current tag is always admissible.

#### Scenario: Older semver tag is rejected

- **GIVEN** a force policy and current tag `7.9.1-1-ubi8`
- **WHEN** the never-downgrade rule evaluates tag `3.0.0`
- **THEN** the tag MUST NOT be admissible

#### Scenario: Lower patch release is rejected

- **GIVEN** a force policy and current tag `8.1.0`
- **WHEN** the never-downgrade rule evaluates tag `8.0.0`
- **THEN** the tag MUST NOT be admissible

#### Scenario: Lower pre-release of the same version is rejected

- **GIVEN** a force policy and current tag `1.2.3-4`
- **WHEN** the never-downgrade rule evaluates tag `1.2.3-3`
- **THEN** the tag MUST NOT be admissible
- **AND** with current tag `1.2.3-3`, tag `1.2.3-4` MUST be admissible

#### Scenario: Release is newer than its pre-release

- **GIVEN** a force policy and current tag `7.9.1-1-ubi8`
- **WHEN** the never-downgrade rule evaluates tags `7.9.1` and `8.0.0`
- **THEN** both tags MUST be admissible

#### Scenario: Equal version spelled differently is rejected

- **GIVEN** a force policy and current tag `1.2.3`
- **WHEN** the never-downgrade rule evaluates tags `v1.2.3` and `1.2`
- **THEN** `v1.2.3` MUST NOT be admissible, because its version equals the current version
- **AND** `1.2` MUST NOT be admissible, because it parses as `1.2.0`, which is lower

#### Scenario: Non-semver tags have no ordering

- **GIVEN** a force policy
- **WHEN** the rule evaluates tag `main` against current tag `latest`, tag `1.2.3` against current tag `latest`, and tag `latest` against current tag `8.3.1`
- **THEN** every one of these tags MUST be admissible

#### Scenario: Current tag is admissible

- **GIVEN** a force policy and current tag `8.1.0`
- **WHEN** the never-downgrade rule evaluates tag `8.1.0`
- **THEN** the tag MUST be admissible

#### Scenario: Both force variants apply the rule

- **WHEN** `keel.sh/policy` is `force` or `force:created`
- **THEN** both the poll watcher's force candidate selection and the external-event admission helper MUST apply the never-downgrade rule for that resource
- **AND** no policy value or option MUST exist that turns the rule off
