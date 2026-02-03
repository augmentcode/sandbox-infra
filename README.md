![E2B Infra Preview Light](/readme-assets/infra-light.png#gh-light-mode-only)
![E2B Infra Preview Dark](/readme-assets/infra-dark.png#gh-dark-mode-only)

# E2B Infrastructure

[E2B](https://e2b.dev) is an open-source infrastructure for AI code interpreting. In our main repository [e2b-dev/e2b](https://github.com/e2b-dev/E2B) we are giving you SDKs and CLI to customize and manage environments and run your AI agents in the cloud.

This repository contains the infrastructure that powers the E2B platform.

## Self-hosting

Read the [self-hosting guide](./self-host.md) to learn how to set up the infrastructure on your own. The infrastructure is deployed using Terraform.

Supported cloud providers:
- 🟢 GCP
- 🚧 AWS
- [ ] Azure
- [ ] General linux machine

## GCP Projects

| Environment | Project ID |
|-------------|------------|
| **Dev** | `sandbox-env-dev-485817` |

## Environment Configuration

The `.env` files are stored in GCP Secret Manager (not in git). To download for a given environment:

```bash
# Download .env.dev
gcloud secrets versions access latest --secret=e2b-env-dev --project=sandbox-env-dev-485817 > .env.dev

# Set the environment
make set-env ENV=dev
```

**Note:** You need the **Secret Manager Secret Accessor** role on the project to download secrets.

## Creating Templates

Templates define the sandbox environment (OS, packages, tools). See:
- [`packages/shared/README.md`](./packages/shared/README.md) - Template creation guide
- [`self-host.md`](./self-host.md#creating-custom-templates) - Quick start for self-hosted deployments
