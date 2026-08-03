# OpenClaw Demo

Deploying your own OpenClaw agent is ultimately about taking control of how your AI assistant works, where it runs, and how it fits into your daily workflows. OpenClaw is a self-hosted AI assistant designed to run under your control rather than inside a hosted SaaS platform.

It can connect to messaging interfaces, local tools, and model providers while keeping execution and data closer to your own infrastructure. The ecosystem revolves around a CLI-driven setup flow, an onboarding wizard, and multiple deployment paths — ranging from local installs to containerised or cloud-hosted setups.

This repository documents deploying my own instance of OpenClaw from a practical systems perspective, covering both a local machine install and a cloud deployment on AKS.

---

## Table of Contents

- [What I Am Deploying](#what-i-am-deploying)
- [Deploying on a Local Machine](#deploying-on-a-local-machine)
- [Onboarding](#onboarding)
- [Deploying to the Cloud](#deploying-to-the-cloud)
- [Interacting with the Agent](#interacting-with-the-agent)
- [Security and Operational Considerations](#security-and-operational-considerations)
- [Updating and Maintaining](#updating-and-maintaining)

---

## What I Am Deploying

A local-first AI assistant that runs as a service and exposes interaction through chat interfaces and a gateway architecture. The gateway handles communication between messaging platforms, model providers, and local capabilities.

The deployment is structured across three layers:

| Layer | Name | Responsibility |
|-------|------|----------------|
| 1 | CLI and Runtime | Launches and manages the assistant process |
| 2 | Configuration and Onboarding | Selects model providers and configures integrations |
| 3 | Persistence and Execution | Determines where the assistant runs — laptop, VPS, or container |

Deployment decisions are fundamentally about security, data boundaries, and operational ownership.

---

## Deploying on a Local Machine

The local machine install is the simplest route and is ideal for:

- Personal experimentation and private workflows
- Development and testing of integrations
- Situations where fast onboarding and minimal maintenance overhead are priorities

### Installation

The recommended approach is the official installer script, which handles environment detection, dependency setup, and launching the onboarding wizard automatically:

```bash
curl -fsSL https://openclaw.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

Alternatively, install via npm:

```bash
npm i -g openclaw
```

### Running the Onboarding Wizard

Once installed, launch the onboarding wizard from the CLI:

```bash
openclaw onboard
```

---

## Onboarding

During the onboarding process you will:

1. Select an AI model provider (e.g. OpenAI, Anthropic, Ollama)
2. Configure authentication credentials for your chosen provider
3. Choose how you want to interact with the assistant (CLI, web UI, messaging channel)
4. Optionally connect messaging channels such as Slack or Discord

This process establishes the core runtime state and generates the local configuration files used by the gateway.

Once onboarding is complete, navigate to [http://localhost:18789](http://localhost:18789) to interact with your OpenClaw instance via the web UI.

---

## Deploying to the Cloud

A cloud deployment is beneficial when you need always-on availability and the ability to interact with OpenClaw from any device or location.

### Containerised Deployment (Docker)

A containerised deployment using Docker or a compatible runtime offers:

- **Reproducibility** — consistent behaviour across environments
- **Dependency isolation** — no conflicts with host packages
- **Portability** — easy migration between machines or cloud providers
- **Predictable upgrades** — replace the container image without touching host configuration

### AKS (Azure Kubernetes Service)

Deploying to AKS adds:

- **Scalability** — scale replicas up or down based on demand
- **Managed infrastructure** — Azure handles node upgrades and health monitoring
- **Integration with Azure services** — Key Vault for secrets, Azure Monitor for observability, and managed identities for secure access

---

## Interacting with the Agent

There are several options for interacting with the agent:

- **Web UI** — available at `http://localhost:18789` (or your cloud endpoint)
- **CLI** — direct command-line interaction via `openclaw`
- **Messaging channels** — Slack, Discord, or other supported integrations configured during onboarding

The agent will attempt to complete tasks in a manner similar to a human assistant. Its capabilities depend directly on the level of access you grant it. As a general principle, avoid granting OpenClaw access to critical applications, sensitive files, or production systems unless you have a clear security boundary in place.

---

## Security and Operational Considerations

- **Network binding** — bind services to `localhost` by default and use a secure VPN tunnel when remote access is required
- **User privileges** — run the process as a non-root user to limit the blast radius of any compromise
- **Package hygiene** — keep all packages updated and restrict inbound ports to only what is necessary
- **Secrets management** — treat API keys and messaging tokens as sensitive secrets; do not store them in plaintext configuration files. Use environment variables or a secrets manager such as Azure Key Vault
- **Containerisation scope** — containerisation isolates dependencies but does not eliminate host-level risk; network and volume permissions should be carefully scoped
- **Logging and monitoring** — enable log collection and set up alerts for unexpected behaviour or authentication failures

---

## Updating and Maintaining

Keeping your instance updated is important for feature access, stability, and compatibility with integrations.

- **npm installs** — run `npm update -g openclaw` to pull the latest version
- **Container deployments** — update the image tag in your configuration and re-deploy; avoid using `latest` in production to ensure reproducibility
- **AKS deployments** — use a GitOps workflow or CI/CD pipeline to manage image updates and rollbacks
- **Configuration review** — periodically review your model provider credentials, channel tokens, and access scopes to ensure nothing has drifted from your intended security posture
