## ADDED Requirements

### Requirement: Service Account Token Readable By Non-Root Image User
The primary Dockerfile's runtime image SHALL contain the directories `/run/secrets` and `/run/secrets/kubernetes.io`, owned by root with mode `0755`, so that the image's non-root user can traverse to the service account token mounted at `/var/run/secrets/kubernetes.io/serviceaccount` regardless of the mode with which the container runtime would create missing mount-point directories.

#### Scenario: Directories are present in the built image
- **WHEN** the primary Dockerfile image is built
- **THEN** `/run/secrets` and `/run/secrets/kubernetes.io` exist in the image as directories owned by `root` with mode `0755`

#### Scenario: Token is readable under a restrictive runtime umask
- **WHEN** a pod runs the image as its default non-root user on a node whose container runtime creates missing mount-point parent directories as root-owned with mode `0700` (for example, containerd under umask `077` with the native snapshotter) while leaving the image's own files and the projected service account volume accessible
- **THEN** the process can read `/var/run/secrets/kubernetes.io/serviceaccount/token`
