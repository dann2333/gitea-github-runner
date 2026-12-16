# gitea-github-runner

Ephemeral Gitea Actions runner executed on GitHub Actions hosted machines (`ubuntu-latest`, `ubuntu-24.04-arm`, `windows-latest`, `macos-latest`), designed to be triggered via `workflow_dispatch` by `gitea-actions-bridge`.

## Required GitHub Secrets

Configure these in **Settings -> Secrets and variables -> Actions**:

- `GITEA_INSTANCE_URL`: Public URL of your Gitea instance (for example, your Gitea `ROOT_URL`).
- `GITEA_RUNNER_TOKEN`: Runner registration token from your Gitea instance/org/repo (`Actions -> Runners -> Create new Runner`).

## Supported Runners & Gitea Labels

| `inputs.runner` | GitHub Runner | Registered Gitea Labels | Execution Mode |
| --- | --- | --- | --- |
| `ubuntu-latest` | `ubuntu-latest` (x86_64) | `ubuntu-latest`, `ubuntu-latest-host` | Docker (`node:22-bookworm`) / Host |
| `ubuntu-24.04-arm` | `ubuntu-24.04-arm` (arm64) | `ubuntu-24.04-arm`, `ubuntu-24.04-arm-host` | Docker (`node:22-bookworm`) / Host |
| `windows-latest` | `windows-latest` (x86_64) | `windows-latest` | Host (`windows-latest:host`) |
| `macos-latest` | `macos-latest` (arm64) | `macos-latest` | Host (`macos-latest:host`) |

## Behavior

- Registers a single-use runner with `gitea-runner register --ephemeral` and runs `gitea-runner daemon --once`.
- Exits automatically after completing 1 job.
- Includes a `180s` pickup timeout guard so if a queued Gitea job is cancelled before the runner connects, the GitHub runner exits cleanly instead of idling for 6 hours.
