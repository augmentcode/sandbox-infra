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

## Cluster Configuration

### ⚠️ Important: Build and Client Clusters Must Use the Same CPU

The **build cluster** and **client cluster** must use the **same CPU platform**. This is because:

1. **Build cluster** creates Firecracker VM snapshots when building templates
2. **Client cluster** restores those snapshots when creating sandboxes
3. Firecracker snapshots are CPU-specific (TSC scaling, CPU features)

If the CPUs don't match, you'll see errors like:
```
Could not set TSC scaling within the snapshot: Invalid argument (os error 22)
```

**Correct configuration example:**
```bash
# Both use n2d (AMD) with the same min_cpu_platform
BUILD_CLUSTERS_CONFIG='{"default": {"machine":{"type":"n2d-standard-8","min_cpu_platform":"AMD Milan"}, ...}}'
CLIENT_CLUSTERS_CONFIG='{"default": {"machine":{"type":"n2d-standard-16","min_cpu_platform":"AMD Milan"}, ...}}'
```

**Tips:**
- Use the **newest available CPU platform** for your machine type to avoid GCP scheduling VMs on different generations
- AMD (N2D) tends to have more consistent TSC behavior across generations than Intel
- Other infrastructure (API, server, clickhouse, loki) can use any CPU - only build/client must match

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
