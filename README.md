# OpenRiti skills

A library of skills for working with OpenRiti (formerly OpenChoreo).

## About

[Skills](https://agentskills.io/) are a lightweight technique for adding relevant context to your agents. This repo contains skills for working with OpenRiti. Pick the one that matches your role and how you operate.

## Skills in this repo

| Skill | For | Prerequisites |
| :--- | :--- | :--- |
| [`openriti-setup`](skills/openriti-setup) | Installing OpenRiti onto Kubernetes — local k3d, a hosted cluster (k3s/GKE/EKS/AKS/DOKS/self-managed), or a multi-cluster topology. | `helm` ≥ 3, `kubectl`; `k3d` for the local path; cluster credentials for hosted targets. |
| [`migrate-to-openriti`](skills/migrate-to-openriti) | Planning a migration of an existing app (Helm chart, Kustomize overlay, Docker Compose, or raw Kubernetes YAML) onto OpenRiti. Plans only — never applies. | Node ≥ 18 for the preview server; the renderer for your source (`helm`, `kustomize` / `kubectl kustomize`, or `kompose`); a browser. |
| [`openriti-developer`](skills/openriti-developer) | Application developers shipping services on OpenRiti. | [OpenRiti MCP server](https://openriti.dev/docs/ai/mcp-servers/) configured. |
| [`openriti-platform-engineer`](skills/openriti-platform-engineer) | Platform engineers running OpenRiti. | [OpenRiti MCP server](https://openriti.dev/docs/ai/mcp-servers/) configured; `kubectl` + Helm available. |
| [`openriti-developer-gitops`](skills/openriti-developer-gitops) | Application developers working from an OpenRiti GitOps repo. | [`occ`](https://openriti.dev/docs/getting-started/cli-installation.md) configured against the cluster; the repo already scaffolded; `git`. |
| [`openriti-platform-engineer-gitops`](skills/openriti-platform-engineer-gitops) | Platform engineers managing OpenRiti via Git. | [`occ`](https://openriti.dev/docs/getting-started/cli-installation.md) configured against the cluster; [Flux CD](https://fluxcd.io/) in the cluster; `git`. |

## Installation

Browse and install skills with the `skills` CLI:

```sh
# Interactively browse and install skills.
npx skills add openriti-platform/skills --list

# Install a specific skill (e.g., openriti-developer).
npx skills add openriti-platform/skills --skill openriti-developer
```

### Upgrading from the OpenChoreo skill names

The skills were renamed with the project. Each skill name that had `openchoreo` in it now has `openriti` instead, so `openchoreo-developer` is now `openriti-developer` and `migrate-to-openchoreo` is now `migrate-to-openriti`. `npx skills update` can't follow a renamed skill, so if you installed one under its old name, remove it and add it again under the new name:

```sh
# Remove the old skill (add -g if you installed it globally).
npx skills remove openchoreo-developer

# Install it under its new name.
npx skills add openriti-platform/skills --skill openriti-developer
```

### Agent Plugins

This repo is also an [Agent Plugins](https://agent-plugins.org/) package: a root [`plugin.json`](plugin.json) plus the skills under `skills/`. Clients that support the standard can install the whole repo as one plugin from `https://github.com/openriti-platform/skills`; see your client's documentation for how.

The plugin ships skills only. Skills that use the OpenRiti MCP server still need it configured in your client, as described in [Configuring MCP Servers with AI Assistants](https://openriti.dev/docs/ai/mcp-servers/).

## Support

Report issues at [github.com/openriti-platform/skills/issues](https://github.com/openriti-platform/skills/issues), or ask in [#openriti](https://cloud-native.slack.com/channels/openriti) on the CNCF Slack ([join here](https://slack.cncf.io/)).

## Privacy

These skills are instructions and helper scripts that run locally in your coding agent. They collect no data and send nothing to OpenRiti maintainers. Your agent talks to the OpenRiti installation you configure, and some helper scripts download public documentation from `openriti.dev` and `raw.githubusercontent.com`. OpenRiti is a CNCF project, covered by the [Linux Foundation Privacy Policy](https://www.linuxfoundation.org/legal/privacy-policy).
