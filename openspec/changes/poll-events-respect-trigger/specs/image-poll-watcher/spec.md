## ADDED Requirements

### Requirement: Tag Selection Uses Only Poll-Triggered Images

When `WatchRepositoryTagsJob` selects tags for a repository, it SHALL consider only tracked images that share the watcher's image identifier AND whose trigger is `poll`. A tracked image with any other trigger MUST NOT have its policy or filter evaluated and MUST NOT cause a poll event, even when it shares the repository with a polled image. This narrows the set of tracked images that `computeEvents` iterates over; the per-image selection steps are unchanged.

#### Scenario: Webhook-only image does not influence the selected tag

- **GIVEN** two tracked images of `registry.example.com/team/app` at tag `main-0`, both with policy `force`
- **AND** image A has trigger `poll` and filter `^main-1$`
- **AND** image B has the default trigger and filter `^main-2$`
- **AND** the registry lists tags `["main-1", "main-2"]`
- **WHEN** the watcher job for `registry.example.com/team/app` runs
- **THEN** exactly one event MUST be submitted
- **AND** that event MUST carry tag `main-1` and `TriggerName` `"poll"`

#### Scenario: No poll-triggered image left emits nothing

- **GIVEN** a watcher job exists for `registry.example.com/team/app`
- **AND** every tracked image of that repository now has the default trigger
- **AND** the registry lists a tag that one of those images' policies would select
- **WHEN** the watcher job runs
- **THEN** no event MUST be submitted
