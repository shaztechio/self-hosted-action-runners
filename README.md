# self-hosted-action-runners
Instructions on how to self host your own Github Actions runners.

## Guides
- [TerraMaster F4-424 Pro (TOS 7): Windows & Linux GitHub Actions Runner Guide](tos7_github_actions_runner_guide.md) (imported from `https://gist.github.com/shazron/e4c60caafd6f384e4ed5e43f61259dfb`)
- [On-Demand Clamshell MacBook Pro macOS CI Runner](macbook_wake_blacksmith_fallback_ci_guide.md) (imported from `https://gist.github.com/shazron/4a4638059c2a052053202c183e1760ce`)

## Extracted Templates & Config Files
- [`workflows/mac-ci.yml`](workflows/mac-ci.yml) — GitHub Actions workflow with MacBook Pro wake-on-demand and cloud fallback (copy to `.github/workflows/mac-ci.yml` in target private repos)
- [`docker/compose.yml`](docker/compose.yml) — Docker Compose file for the TOS 7 `linux-x64` runner (`myoung34/github-runner`)
- [`windows/autounattend.xml`](windows/autounattend.xml) — Unattended Windows answer file for KVM/VirtIO installation on TOS 7
