# gitea-github-runner

Ephemeral Gitea Actions runner executed on GitHub Actions hosted machines (`ubuntu-latest`, `ubuntu-24.04-arm`, `windows-latest`, `macos-latest`), designed to be triggered via `workflow_dispatch` by `gitea-actions-bridge`.

## Required GitHub Secrets

Configure these in **Settings -> Secrets and variables -> Actions**:

- `GITEA_INSTANCE_URL`: Public URL of your Gitea instance (for example, your Gitea `ROOT_URL`).
- `GITEA_RUNNER_TOKEN`: Runner registration token from your Gitea instance/org/repo (`Actions -> Runners -> Create new Runner`).

## Supported Runners & Gitea Labels

| `inputs.runner` | GitHub Runner | Registered Gitea Labels | Execution Mode |
| --- | --- | --- | --- |
| `ubuntu-latest` | `ubuntu-latest` (x86_64) | `ubuntu-latest`, `ubuntu-latest-host` | Host |
| `ubuntu-24.04-arm` | `ubuntu-24.04-arm` (arm64) | `ubuntu-24.04-arm`, `ubuntu-24.04-arm-host` | Host |
| `windows-latest` | `windows-latest` (x86_64) | `windows-latest` | Host (`windows-latest:host`) |
| `macos-latest` | `macos-latest` (arm64) | `macos-latest` | Host (`macos-latest:host`) |

## Behavior & Guardrails

- Verifies the downloaded `gitea-runner` binary SHA256 against the official `checksums.txt` before execution.
- Runs with `permissions: {}` and uses GitHub Actions' default job timeout (`360` minutes / 6 hours) without blocking parallel jobs.
- Registers a single-use runner with `gitea-runner register --ephemeral` (unsetting `GITEA_RUNNER_TOKEN` and deleting `register.log` before starting the daemon) and runs `gitea-runner daemon --once`, exiting after 1 job.
- All runners execute in `host` mode directly on the ephemeral GitHub VM for speed and preinstalled toolchains; only run trusted Gitea repositories.
- Uses a `180s` idle pickup timeout matching task-pickup log lines (`task <id> repo is`, `task started`, or `received task`); exits `0` when truly idle, or `1` if upstream errors occurred before pickup.
- Includes a post-pickup upstream disconnect guard (`UPSTREAM_FAIL_TIMEOUT_SECONDS=300`, gap reset `360s`, requires ≥ 2 errors) so WAF/network outages abort cleanly with exit `1` instead of waiting for the 6-hour job timeout.
- Keeps raw `gitea-runner` logs local to the temp directory and prints only sanitized lifecycle milestones and fixed error hints (`HTTP-403`, `timeout`, `UpdateLog`, etc.), so Gitea repo/job names, URLs, and server IPs never appear in public GitHub Actions logs.
