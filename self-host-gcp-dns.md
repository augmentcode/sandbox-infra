# Self-hosting E2B on Google Cloud with GCP DNS

This guide is for self-hosting E2B using **Google Cloud DNS** instead of Cloudflare for DNS management.

## Prerequisites

**Tools**

- [Packer](https://developer.hashicorp.com/packer/tutorials/docker-get-started/get-started-install-cli#installing-packer)
  - Used for building the disk image of the orchestrator client and server

- [Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli) (v1.5.x)
  - We ask for v1.5.x because starting from v1.6 Terraform [switched](https://github.com/hashicorp/terraform/commit/b145fbcaadf0fa7d0e7040eac641d9aef2a26433) their license from Mozilla Public License to Business Source License.
  - The last version of Terraform that supports Mozilla Public License is **v1.5.7**
    - Binaries are available [here](https://developer.hashicorp.com/terraform/install/versions#binary-downloads)
    - You can also install it via [tfenv](https://github.com/tfutils/tfenv)
      ```sh
      brew install tfenv
      tfenv install 1.5.7
      tfenv use 1.5.7
      ```

- [Google Cloud CLI](https://cloud.google.com/sdk/docs/install)
  - Used for managing the infrastructure on Google Cloud
  - Be sure to authenticate:
    ```sh
    gcloud auth login
    gcloud auth application-default login
    ```

- [Golang](https://go.dev/doc/install)

- [Docker](https://docs.docker.com/engine/install/)


**Accounts**

- GCP account + project
- Domain managed in Google Cloud DNS (or ability to delegate a subdomain)
- PostgreSQL database (Cloud SQL or Supabase)

**Optional**

Recommended for monitoring and logging
- Grafana Account & Stack
- Posthog Account

## Steps

1. Go to `console.cloud.google.com` and create a new GCP project
    > Make sure your Quota allows you to have at least 2500G for `Persistent Disk SSD (GB)` and at least 24 for `CPUs`

2. Create `.env.prod`, `.env.staging`, or `.env.dev` from [`.env.template`](.env.template). You can pick any of them. Make sure to fill in the values. All are required if not specified otherwise.
    > For PostgreSQL, you can use Cloud SQL or Supabase. See [Cloud SQL Setup](#cloud-sql-setup) below.

3. Run `make set-env ENV={prod,staging,dev}` to start using your env

4. Run `make login-gcloud` to login to `gcloud`

5. Run `make init`. If this errors, run it a second time--it's due to a race condition on Terraform enabling API access for the various GCP services. APIs enabled:
   - [Secret Manager API](https://console.cloud.google.com/apis/library/secretmanager.googleapis.com)
   - [Certificate Manager API](https://console.cloud.google.com/apis/library/certificatemanager.googleapis.com)
   - [Compute Engine API](https://console.cloud.google.com/apis/library/compute.googleapis.com)
   - [Artifact Registry API](https://console.cloud.google.com/apis/library/artifactregistry.googleapis.com)
   - [Cloud DNS API](https://console.cloud.google.com/apis/library/dns.googleapis.com)
   - [OS Config API](https://console.cloud.google.com/apis/library/osconfig.googleapis.com)
   - [Stackdriver Monitoring API](https://console.cloud.google.com/apis/library/monitoring.googleapis.com)
   - [Stackdriver Logging API](https://console.cloud.google.com/apis/library/logging.googleapis.com)

6. Run `make build-and-upload`

7. Run `make copy-public-builds`. This will copy kernel and rootfs builds for Firecracker to your bucket.

8. **(Optional)** Create Posthog API keys in GCP Secrets Manager for monitoring.
   > Note: Unlike the Cloudflare version, you do NOT need to create a `cloudflare-api-token` secret.

9. Run `make plan-without-jobs` and then `make apply`

10. **Create DNS delegation** (see [DNS Delegation Setup](#dns-delegation-setup) below)

11. Fill out the following secrets in GCP Secrets Manager:
    - `e2b-postgres-connection-string`
    - `e2b-supabase-jwt-secrets` (optional - only needed if using [E2B Dashboard](https://github.com/e2b-dev/dashboard) with Supabase Auth)

12. Wait for TLS certificate to be issued (10-30 minutes). Check status in GCP Console → Certificate Manager.

13. Run `make plan` and then `make apply`

14. Setup data in the cluster by running `make prep-cluster` in `packages/shared` to create an initial user, team, and build a base template.

---

## DNS Delegation Setup

When using GCP DNS, Terraform creates a new DNS zone for your domain. You need to delegate this zone from your parent domain.

### Step 1: Get the nameservers from your E2B project

After `make apply` completes:

```bash
# List zones to find the zone name
gcloud dns managed-zones list --project=YOUR_E2B_PROJECT_ID

# Get nameservers (replace ZONE_NAME with actual name)
gcloud dns managed-zones describe ZONE_NAME \
  --format="value(nameServers)" \
  --project=YOUR_E2B_PROJECT_ID
```

Example output:
```
ns-cloud-a1.googledomains.com.
ns-cloud-a2.googledomains.com.
ns-cloud-a3.googledomains.com.
ns-cloud-a4.googledomains.com.
```

### Step 2: Create NS delegation in parent zone

If your parent zone is in another GCP project:

```bash
gcloud dns record-sets create YOUR_SUBDOMAIN.YOUR_DOMAIN. \
  --zone=PARENT_ZONE_NAME \
  --type=NS \
  --ttl=300 \
  --rrdatas="ns-cloud-a1.googledomains.com.,ns-cloud-a2.googledomains.com.,ns-cloud-a3.googledomains.com.,ns-cloud-a4.googledomains.com." \
  --project=PARENT_PROJECT_ID
```

### Step 3: Verify DNS delegation

```bash
# Check NS records
dig NS YOUR_SUBDOMAIN.YOUR_DOMAIN

# After TLS cert is issued, check A records
dig api.YOUR_SUBDOMAIN.YOUR_DOMAIN
```

---

## Cloud SQL Setup

If using Cloud SQL instead of Supabase:

```bash
# Create instance with private IP on the default network
gcloud sql instances create e2b-postgres \
  --database-version=POSTGRES_15 \
  --tier=db-custom-2-4096 \
  --region=YOUR_REGION \
  --network=default \
  --project=YOUR_PROJECT_ID

# Create database
gcloud sql databases create e2b \
  --instance=e2b-postgres \
  --project=YOUR_PROJECT_ID

# Set password
gcloud sql users set-password postgres \
  --instance=e2b-postgres \
  --password=YOUR_SECURE_PASSWORD \
  --project=YOUR_PROJECT_ID
```

### Getting the Connection String

**Important:** Use the **Private IP** address for the connection string, not the public IP.

The E2B VMs run on the `default` VPC network. To allow them to connect to Cloud SQL:

1. Ensure Cloud SQL is configured with a private IP on the same network (`default`)
2. Get the private IP address:

```bash
gcloud sql instances describe e2b-postgres \
  --project=YOUR_PROJECT_ID \
  --format="value(ipAddresses.filter(type=PRIVATE).ipAddress)"
```

3. Use the **private IP** in your connection string:

```
postgresql://postgres:PASSWORD@PRIVATE_IP:5432/e2b
```

> ⚠️ **Common Mistake:** Using the public IP (`34.x.x.x`) instead of the private IP (`10.x.x.x`) will cause connection timeouts because the VMs are not in the authorized networks for public access. Always use the private IP for VM-to-Cloud SQL connectivity.

---

## Interacting with the cluster

See [self-host.md](self-host.md#interacting-with-the-cluster) for SDK and CLI usage.

---

## Team Tier Configuration (CPU, RAM, Disk Limits)

Since you're self-hosting E2B, you have full control over resource limits by directly modifying the `tiers` table in PostgreSQL. This is where CPU, RAM, and disk limits are defined for all teams.

### Understanding Tiers

E2B uses a **tier system** to control resource limits:
- Each **team** is assigned to a **tier** (default: `base_v1`)
- The tier defines maximum CPU, RAM, and disk for templates/sandboxes
- When building a template, you can specify CPU and RAM via CLI, but **disk size comes from the tier**

| Resource | Set Via | Source |
|----------|---------|--------|
| CPU | CLI `--cpu-count` or `e2b.toml` | Validated against tier's `max_vcpu` |
| RAM | CLI `--memory-mb` or `e2b.toml` | Validated against tier's `max_ram_mb` |
| **Disk** | **Tier only** | Comes from tier's `disk_mb` |

### Viewing Current Tier Configuration

```sql
-- Connect to your Cloud SQL instance
SELECT id, name, disk_mb, max_vcpu, max_ram_mb, concurrent_instances, max_length_hours
FROM tiers;
```

### Updating Tier Limits

To support larger templates (e.g., 4 CPU, 16GB RAM, 64GB disk):

```sql
-- Update the base_v1 tier with higher limits
UPDATE tiers SET
  disk_mb = 65536,           -- 64 GB
  max_vcpu = 8,              -- Allow up to 8 vCPU
  max_ram_mb = 32768         -- Allow up to 32 GB RAM
WHERE id = 'base_v1';

-- Verify the change
SELECT id, name, disk_mb, max_vcpu, max_ram_mb FROM tiers;
```

### Creating a Custom Tier

For different workload types, you can create additional tiers:

```sql
-- Create a high-resource tier for agent workloads
INSERT INTO tiers (id, name, disk_mb, concurrent_instances, max_length_hours, max_vcpu, max_ram_mb, concurrent_template_builds)
VALUES ('agent_tier', 'Agent Workloads', 65536, 100, 24, 16, 65536, 10);

-- Assign a team to the new tier
UPDATE teams SET tier = 'agent_tier' WHERE id = 'YOUR_TEAM_UUID';
```

### Recommended Tier Configurations

| Use Case | disk_mb | max_vcpu | max_ram_mb |
|----------|---------|----------|------------|
| **Minimal** (default) | 512 | 2 | 512 |
| **Development** | 10240 (10GB) | 4 | 8192 (8GB) |
| **Standard Agent** | 32768 (32GB) | 4 | 16384 (16GB) |
| **Heavy Agent** | 65536 (64GB) | 8 | 32768 (32GB) |
| **ML/Large Builds** | 102400 (100GB) | 16 | 65536 (64GB) |

### Common Symptoms of Insufficient Limits

**Disk too small:**
```
dpkg: error processing archive ... (--unpack):
cannot copy extracted data ... failed to write (No space left on device)
```

**CPU/RAM exceeds tier limit:**
```
CPU can't be higher than X
Memory can't be higher than X MiB
```

### Connecting to Cloud SQL

```bash
# Option 1: From Cloud Shell
gcloud sql connect YOUR_INSTANCE_NAME --user=postgres --database=postgres

# Option 2: From a GCE VM (using private IP)
PGPASSWORD="your-password" psql -h PRIVATE_IP -U postgres -d postgres

# Option 3: Using Cloud SQL Auth Proxy (from local machine)
./cloud-sql-proxy PROJECT_ID:REGION:INSTANCE_NAME &
PGPASSWORD="your-password" psql -h localhost -U postgres -d postgres
```

---

## Creating Custom Templates

Templates define the environment that sandboxes run in. See `packages/shared/README.md` for detailed documentation.

### Quick Start

**1. Update tier limits** (if needed for higher resources):

```sql
UPDATE tiers SET disk_mb = 65536, max_vcpu = 8, max_ram_mb = 32768 WHERE id = 'base_v1';
```

**2. Create or customize a Dockerfile** in your working directory.

**3. Create the template** using CLI flags:

```bash
export E2B_API_KEY="e2b_..."
export E2B_DOMAIN="your-domain.com"

# First-time creation (CLI flags required)
e2b template create my-template --dockerfile Dockerfile --cpu-count 4 --memory-mb 16384
```

**4. For rebuilds**, use `e2b template build` which reads from the generated `e2b.toml`.

### Template Commands Reference

| Command | Purpose | Reads e2b.toml? |
|---------|---------|-----------------|
| `e2b template create <name>` | Create NEW template | ❌ No - uses CLI flags |
| `e2b template build` | Rebuild EXISTING template | ✅ Yes |
| `e2b template list` | List all templates | N/A |
| `e2b template delete <id>` | Delete a template | N/A |

---

## Troubleshooting

If any problems arise, open [a Github Issue on the repo](https://github.com/e2b-dev/infra/issues).

### Common Issues

1. **TLS Certificate not issuing**: Ensure DNS delegation is correct. Check with `dig NS your.domain.com`

2. **Quota errors**: Request quota increases for Persistent Disk SSD (2500GB) and CPUs (24+)

3. **DNS not resolving**: Verify NS records in parent zone point to correct nameservers

4. **`make init` fails with permission denied**: Enable required APIs and grant IAM permissions:
   ```bash
   gcloud services enable dns.googleapis.com artifactregistry.googleapis.com \
     --project=YOUR_PROJECT_ID
   ```

5. **Template build fails with "No space left on device"**: Increase the `disk_mb` in the `tiers` table. See [Team Tier Configuration](#team-tier-configuration-cpu-ram-disk-limits) above.

6. **CPU/RAM exceeds tier limit**: Update `max_vcpu` and `max_ram_mb` in the `tiers` table. See [Team Tier Configuration](#team-tier-configuration-cpu-ram-disk-limits) above.

7. **Nomad nodes not registering / startup script fails**: The default boot disk size (100GB) may be too small for the swap file. Increase disk sizes in your `.env` file:
   ```bash
   FC_ORCHESTRATOR_NODE_BOOT_DISK_SIZE=200
   CLIENT_CLUSTER_BOOT_DISK_SIZE=200
   ```
   Then run `make plan && make apply`.

8. **Database connection timeouts**: Make sure you're using Cloud SQL's **private IP** (10.x.x.x), not the public IP (34.x.x.x), in the `e2b-postgres-connection-string` secret:
   ```bash
   gcloud sql instances describe YOUR_INSTANCE \
     --format="value(ipAddresses.filter(type=PRIVATE).ipAddress)" \
     --project=YOUR_PROJECT_ID
   ```

9. **Missing database tables**: Run migrations with `make migrate` to apply all schema changes.

---

## Make Commands Cheat Sheet

- `make init` - setup the terraform environment
- `make plan` - plans the terraform changes
- `make apply` - applies the terraform changes (run `make plan` first)
- `make plan-without-jobs` - plans terraform changes without provisioning nomad jobs
- `make plan-only-jobs` - plans terraform changes only for provisioning nomad jobs
- `make destroy` - destroys the cluster
- `make build-and-upload` - builds and uploads docker images, binaries, and cluster disk image
- `make copy-public-builds` - copies kernel and firecracker versions from public bucket
- `make migrate` - runs database migrations
- `make switch-env ENV={prod,staging,dev}` - switches the environment

---

## Differences from Cloudflare Version

| Aspect | Cloudflare Version | GCP DNS Version |
|--------|-------------------|-----------------|
| DNS Provider | Cloudflare | Google Cloud DNS |
| API Token Secret | Required (`e2b-cloudflare-api-token`) | Not needed |
| DNS Setup | Automatic (domain already on Cloudflare) | Manual NS delegation required |
| TLS Validation | Via Cloudflare DNS | Via GCP DNS records |

The Terraform code creates a `google_dns_managed_zone` and `google_dns_record_set` resources instead of `cloudflare_zone` and `cloudflare_record` resources.

---

## Using the E2B SDK with Self-Hosted Instance

### Python SDK

```bash
pip install e2b
```

```python
from e2b import Sandbox

# Create a sandbox pointing to your self-hosted instance
sbx = Sandbox(
    template="base",
    domain="YOUR_DOMAIN",  # e.g., "sandbox.dev.augmentcode.com"
    api_key="e2b_YOUR_API_KEY"
)

# Run commands
result = sbx.commands.run("echo 'Hello from self-hosted E2B!'")
print(result.stdout)

# Clean up
sbx.kill()
```

### E2B CLI

```bash
export E2B_API_KEY=e2b_YOUR_API_KEY
export E2B_DOMAIN=YOUR_DOMAIN

# Build a template
e2b template create --name my-template --dockerfile ./Dockerfile

# List templates
e2b template list
```


- Supabase's Docker setup expects to manage its own PostgreSQL
- You'd need to run Supabase's bundled PostgreSQL container with proper backup strategy

If you need self-hosted Supabase, see the [Supabase self-hosting docs](https://supabase.com/docs/guides/self-hosting/docker) and consider running their PostgreSQL container with persistent volumes instead of Cloud SQL

