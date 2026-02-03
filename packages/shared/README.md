# E2B Sandbox Template - Augment Base Image

This directory contains the base template configuration for Augment Code's E2B sandboxes.

## Files

| File | Purpose |
|------|---------|
| `Dockerfile` | Defines the sandbox environment (OS, packages, tools) |
| `e2b.toml` | Template configuration (name, CPU, memory) - used for rebuilds |

---

## How Templates Work

E2B templates define the environment that sandboxes run in. The workflow has two phases:

### 1. Creating a New Template (`e2b template create`)

For **first-time** template creation, use `e2b template create` with CLI flags:

```bash
cd ~/e2b/sandbox-infra/packages/shared

# Set environment
export E2B_API_KEY="e2b_..."
export E2B_DOMAIN="sandbox.dev.augmentcode.com"

# Create the template (CLI flags required - e2b.toml is NOT read)
e2b template create augment-base --dockerfile Dockerfile --cpu-count 4 --memory-mb 16384
```

After creation, the CLI generates/updates `e2b.toml` with a `template_id`.

### 2. Rebuilding an Existing Template (`e2b template build`)

For **subsequent rebuilds**, use `e2b template build` which reads from `e2b.toml`:

```bash
cd ~/e2b/sandbox-infra/packages/shared

# Rebuild using e2b.toml configuration
e2b template build
```

---

## Configuration Reference

### e2b.toml

```toml
# Required after first build (auto-generated)
template_id = "abc123xyz"

# Template name/alias (used in SDK to create sandboxes)
template_name = "augment-base"

# Path to Dockerfile (relative to this file)
dockerfile = "Dockerfile"

# Resource allocation
cpu_count = 4           # Number of vCPUs (1-16)
memory_mb = 16384       # RAM in MB (must be even)

# Optional: Commands
start_cmd = "..."       # Command to run on sandbox start
ready_cmd = "..."       # Command that must exit 0 for template to be ready
```

### Dockerfile

The Dockerfile defines the sandbox environment. Key considerations:

- **Base image**: Ubuntu 22.04 recommended
- **No ENTRYPOINT/CMD needed**: E2B sandboxes use their own init system (`envd`)
- **WORKDIR**: Set to where you want commands to run (e.g., `/workspace`)
- **Installed tools**: Available immediately when sandbox starts

---

## Resource Limits

Resources are constrained by **team tiers** in PostgreSQL:

| Resource | Where It's Set | Limit Source |
|----------|----------------|--------------|
| **CPU** | CLI `--cpu-count` or `e2b.toml` | Tier's `max_vcpu` |
| **RAM** | CLI `--memory-mb` or `e2b.toml` | Tier's `max_ram_mb` |
| **Disk** | **Tier only** (not CLI) | Tier's `disk_mb` |

To increase limits, update the tier in PostgreSQL:

```sql
-- Connect to Cloud SQL
gcloud sql connect e2b-postgres --user=postgres --project=YOUR_PROJECT_ID

-- Update tier for larger templates
UPDATE tiers SET 
  disk_mb = 65536,      -- 64 GB
  max_vcpu = 8,         -- Allow up to 8 vCPU
  max_ram_mb = 32768    -- Allow up to 32 GB RAM
WHERE id = 'base_v1';
```

---

## Current Base Image

The `Dockerfile` in this directory includes:

- **OS**: Ubuntu 22.04
- **Docker**: docker-ce, docker-compose, containerd
- **Python**: 3.9, 3.10, 3.11, 3.12 + pip, pytest
- **Go**: 1.24.2
- **Node.js**: 22.x + npm, pnpm
- **Bazel**: via Bazelisk
- **Homebrew**: Linux version
- **uv**: Fast Python package installer
- **Utilities**: git, git-lfs, ripgrep, jq, curl, wget, vim, nano, etc.

---

## Using the Template

Once built, use the template in SDK code:

**Python:**
```python
from e2b import Sandbox

sandbox = Sandbox(
    template="augment-base",
    domain="sandbox.dev.augmentcode.com",
    api_key="e2b_..."
)
```

**JavaScript/TypeScript:**
```javascript
import { Sandbox } from '@e2b/sdk';

const sandbox = new Sandbox({
  template: 'augment-base',
  domain: 'sandbox.dev.augmentcode.com',
  apiKey: 'e2b_...'
});
```

---

## Troubleshooting

| Error | Solution |
|-------|----------|
| `No space left on device` | Increase `disk_mb` in tiers table |
| `CPU can't be higher than X` | Increase `max_vcpu` in tiers table |
| `Memory can't be higher than X` | Increase `max_ram_mb` in tiers table |
| `template_id is required` | Use `e2b template create` for new templates |

