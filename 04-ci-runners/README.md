# 04 · CI runners

> 🚧 Write-up in progress

Self-hosted GitHub Actions runners in the lab that deploy my three production apps whenever their `main` branch changes.

| App | Repo | Runs on |
|---|---|---|
| Portfolio website | [portfolio-website](https://github.com/USERNAME/portfolio-website) | TODO |
| Claude AI Trader | [claude-ai-trader](https://github.com/USERNAME/claude-ai-trader) | TODO |
| Local AI | [local-ai-lab](https://github.com/USERNAME/local-ai-lab) | local-ai VM (GTX 1070 Ti) |

## Goal
<!-- Why self-hosted instead of GitHub-hosted runners? e.g. deploying into a private network without opening inbound ports. -->

## Design
<!-- One runner or one per server? Runner labels, and how each app's workflow targets the right one. Diagram: push → GitHub → runner → server. -->

## Build
<!-- Runner VM/LXC setup, registration, running it as a service, the deploy user and its permissions. -->

## Security
<!-- Self-hosted runners on public repos can run code from fork pull requests. Document what you did: deploy only on push to main, require approval for fork PR workflows, least-privilege deploy user, secrets in GitHub Actions secrets. -->

## Results
<!-- Screenshot of a successful workflow run and the runner listed as idle in GitHub. -->

## Lessons learned
<!-- What broke, what you'd do differently. -->

## Configs
<!-- Runner service file, example workflow. The real deploy workflows live in each app's .github/workflows/. -->
