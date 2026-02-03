# Self-Hosting E2B on GCP (with Cloud DNS & Private Networking)

This guide provides a streamlined approach to self-hosting E2B on GCP using Google Cloud DNS instead of Cloudflare, with optional private networking configurations.

## Prerequisites

### Tools

| Tool | Purpose |
|------|---------|
| [Terraform v1.5.7](https://developer.hashicorp.com/terraform/install/versions) | Infrastructure as Code (last MPL-licensed version) |
| [Packer](https://developer.hashicorp.com/packer/tutorials/docker-get-started/get-started-install-cli) | Build orchestrator disk images |
| [gcloud CLI](https://cloud.google.com/sdk/docs/install) | GCP management |
| [Go](https://go.dev/doc/install) | Build binaries |
| [Docker](https://docs.docker.com/engine/install/) | Container builds |

### Accounts

| Account | Purpose |
|---------|---------|
| GCP Project | Host infrastructure |
| PostgreSQL (Cloud SQL or any PostgreSQL) | Metadata storage |
| **Google Cloud DNS** | DNS management (replaces Cloudflare) |
| Grafana/Posthog (optional) | Monitoring |

---

## Quick Steps

```bash
1. Create GCP project (ensure quotas: 2500GB SSD, 24+ CPUs)
2. Create .env.{prod|staging|dev} from .env.template
3. make set-env ENV=prod
4. make login-gcloud
5. make init                    # Run twice if race condition error
6. make build-and-upload
7. make copy-public-builds
8. Configure secrets in GCP Secrets Manager
9. make plan-without-jobs && make apply
10. Configure remaining secrets
11. make plan && make apply     # After TLS cert issued
12. cd packages/shared && make prep-cluster
```

---

## GCP Services Used by E2B

E2B uses the following GCP services under the hood:

### Compute & Networking
| Service | Purpose |
|---------|---------|
| **Compute Engine** | VMs for Nomad server/client nodes running Firecracker microVMs |
| **Instance Groups** | Managed groups for API and orchestrator nodes |
| **VPC Network** | Private network for cluster communication |
| **Cloud Load Balancing** | External/Internal HTTPS load balancer for traffic routing |
| **Cloud NAT** | Outbound internet access for nodes without public IPs |
| **Cloud Router** | Required for Cloud NAT |
| **Firewall Rules** | Network security and access control |

### Security & Identity
| Service | Purpose |
|---------|---------|
| **Secret Manager** | Store sensitive config (API tokens, DB credentials, JWT secrets) |
| **Cloud Armor** | DDoS protection, rate limiting, IP allowlisting |
| **Certificate Manager** | TLS/SSL certificate provisioning and management |
| **IAM** | Service accounts and permissions |

### Storage
| Service | Purpose |
|---------|---------|
| **Cloud Storage (GCS)** | Firecracker kernels, rootfs, orchestrator binaries, template builds |
| **Artifact Registry** | Docker container images for E2B services |
| **Persistent Disk (SSD)** | VM boot disks and data storage |

### DNS & Certificates
| Service | Purpose |
|---------|---------|
| **Cloud DNS** | DNS zone and record management (with modifications below) |
| **Certificate Manager** | Wildcard TLS certificates with DNS-01 validation |

### Monitoring & Logging
| Service | Purpose |
|---------|---------|
| **Cloud Monitoring (Stackdriver)** | Metrics and alerting |
| **Cloud Logging** | Centralized log collection |
| **OS Config** | VM configuration management |

---

## Terraform Modifications Required

### 1. Replace Cloudflare with Google Cloud DNS

**File: `infra/iac/provider-gcp/nomad-cluster/network/main.tf`**

#### Remove (lines 1-16, 87-133):

```hcl
# REMOVE: Cloudflare provider block
terraform {
  required_providers {
    cloudflare = { ... }
  }
}

data "google_secret_manager_secret_version" "cloudflare_api_token" { ... }
provider "cloudflare" { ... }

# REMOVE: All cloudflare_* resources
data "cloudflare_zone" "domain" { ... }
resource "cloudflare_record" "dns_auth" { ... }
resource "cloudflare_record" "a_star" { ... }
# ... and cloudflare_record resources for additional domains
```

#### Add (replace with):

```hcl
# ======== GOOGLE CLOUD DNS ====================

resource "google_dns_managed_zone" "e2b" {
  name        = "${var.prefix}e2b-zone"
  dns_name    = "${local.root_domain}."
  description = "E2B DNS zone"
  labels      = var.labels
  
  # For private-only access, uncomment:
  # visibility = "private"
  # private_visibility_config {
  #   networks {
  #     network_url = var.network_self_link
  #   }
  # }
}

# Wildcard A record for sandbox routing
resource "google_dns_record_set" "wildcard" {
  name         = local.is_subdomain ? "*.${local.subdomain}.${local.root_domain}." : "*.${local.root_domain}."
  managed_zone = google_dns_managed_zone.e2b.name
  type         = "A"
  ttl          = 300
  rrdatas      = [google_compute_global_forwarding_rule.https.ip_address]
}

# DNS authorization record for SSL certificate
resource "google_dns_record_set" "dns_auth" {
  name         = google_certificate_manager_dns_authorization.dns_auth.dns_resource_record[0].name
  managed_zone = google_dns_managed_zone.e2b.name
  type         = google_certificate_manager_dns_authorization.dns_auth.dns_resource_record[0].type
  ttl          = 300
  rrdatas      = [google_certificate_manager_dns_authorization.dns_auth.dns_resource_record[0].data]
}

# Root domain A record
resource "google_dns_record_set" "root" {
  name         = "${var.domain_name}."
  managed_zone = google_dns_managed_zone.e2b.name
  type         = "A"
  ttl          = 300
  rrdatas      = [google_compute_global_forwarding_rule.https.ip_address]
}
```

**File: `infra/iac/provider-gcp/nomad-cluster/network/variables.tf`**

#### Remove:
```hcl
variable "cloudflare_api_token_secret_name" {
  type = string
}
```

#### Add:
```hcl
variable "network_self_link" {
  type        = string
  description = "Self-link of the VPC network (required for private DNS zones)"
  default     = ""
}
```

---

### 2. (Optional) Switch to Internal Load Balancer for Private Access

This completely removes public internet exposure. Only accessible from within your VPC or peered networks.

**File: `infra/iac/provider-gcp/nomad-cluster/network/main.tf`**

Change line 316 and 333:
```hcl
# FROM:
load_balancing_scheme = "EXTERNAL_MANAGED"

# TO:
load_balancing_scheme = "INTERNAL_MANAGED"
```

**File: `infra/iac/provider-gcp/nomad-cluster/network/ingress.tf`**

Change lines 26 and 55:
```hcl
# FROM:
load_balancing_scheme = "EXTERNAL_MANAGED"

# TO:
load_balancing_scheme = "INTERNAL_MANAGED"
```

**Additional changes for internal LB** (add to `main.tf`):

```hcl
# Internal LB requires a proxy-only subnet
resource "google_compute_subnetwork" "proxy_only" {
  name          = "${var.prefix}proxy-only-subnet"
  ip_cidr_range = "10.129.0.0/23"  # Adjust as needed
  region        = var.gcp_region
  network       = var.network_name
  purpose       = "REGIONAL_MANAGED_PROXY"
  role          = "ACTIVE"
}
```

> **Note:** Internal LBs must be regional, not global. You'll need to convert `google_compute_global_forwarding_rule` to `google_compute_forwarding_rule` and use regional target proxies.

---

### 3. (Alternative) Cloud Armor IP Allowlist (Simpler Private Access)

Keep external LB but restrict access via Cloud Armor. Add to `main.tf`:

```hcl
# Add IP allowlist rule to each security policy
resource "google_compute_security_policy_rule" "ip_allowlist" {
  for_each        = local.health_checked_backends
  security_policy = google_compute_security_policy.default[each.key].name
  action          = "allow"
  priority        = "100"  # Higher priority than other rules

  match {
    versioned_expr = "SRC_IPS_V1"
    config {
      src_ip_ranges = [
        "10.0.0.0/8",           # Internal GCP ranges
        "172.16.0.0/12",        # Private ranges
        "YOUR_OFFICE_IP/32",    # Your specific IPs
      ]
    }
  }

  description = "Allow only internal/known IPs"
}

# Default deny rule
resource "google_compute_security_policy_rule" "deny_all" {
  for_each        = local.health_checked_backends
  security_policy = google_compute_security_policy.default[each.key].name
  action          = "deny(403)"
  priority        = "2147483647"

  match {
    versioned_expr = "SRC_IPS_V1"
    config {
      src_ip_ranges = ["*"]
    }
  }

  description = "Deny all other traffic"
}
```

---

## Updated Secret Requirements

| Secret Name | Source |
|-------------|--------|
| `e2b-postgres-connection-string` | Your PostgreSQL connection string (Cloud SQL or any PostgreSQL) |
| `e2b-supabase-jwt-secrets` | (Optional) Only needed if using Dashboard with Supabase Auth |
| ~~`e2b-cloudflare-api-token`~~ | **Not needed with Cloud DNS** |

---

## Cloud SQL PostgreSQL Setup

You can use Cloud SQL for PostgreSQL to keep everything within GCP.

### Create Cloud SQL Instance

```bash
# Set variables
PROJECT_ID="your-project-id"
REGION="us-west1"
INSTANCE_NAME="e2b-postgres"
DB_PASSWORD="$(openssl rand -base64 24)"

# Create instance with Private IP support
gcloud sql instances create $INSTANCE_NAME \
  --project=$PROJECT_ID \
  --database-version=POSTGRES_15 \
  --tier=db-custom-2-4096 \
  --region=$REGION \
  --storage-type=SSD \
  --storage-size=10GB \
  --availability-type=ZONAL \
  --network=default

# Set password
gcloud sql users set-password postgres \
  --instance=$INSTANCE_NAME \
  --password=$DB_PASSWORD \
  --project=$PROJECT_ID

# Create database
gcloud sql databases create e2b --instance=$INSTANCE_NAME --project=$PROJECT_ID

# Get private IP
PRIVATE_IP=$(gcloud sql instances describe $INSTANCE_NAME \
  --format="value(ipAddresses[0].ipAddress)" \
  --project=$PROJECT_ID)

echo "Connection string: postgresql://postgres:${DB_PASSWORD}@${PRIVATE_IP}:5432/e2b"
echo "Save this password securely: $DB_PASSWORD"
```

### Private Service Access Setup

Private Service Access creates a VPC peering connection between your VPC and Google's managed services network, allowing E2B VMs to reach Cloud SQL via private IP.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Your GCP Project                               │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                        Your VPC (default)                         │   │
│  │                                                                   │   │
│  │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │   │
│  │   │ E2B Server   │  │ E2B Client   │  │ E2B API      │           │   │
│  │   │ 10.128.0.x   │  │ 10.128.0.x   │  │ 10.128.0.x   │           │   │
│  │   └──────┬───────┘  └──────┬───────┘  └──────┬───────┘           │   │
│  │          └─────────────────┼─────────────────┘                    │   │
│  │                            │                                      │   │
│  │              ┌─────────────▼─────────────┐                        │   │
│  │              │  Private Service Access    │                        │   │
│  │              │  (VPC Peering)             │                        │   │
│  │              └─────────────┬─────────────┘                        │   │
│  └────────────────────────────┼──────────────────────────────────────┘   │
│                               │                                          │
│  ┌────────────────────────────▼──────────────────────────────────────┐   │
│  │              Google-Managed Services Network                       │   │
│  │   ┌───────────────────────────────────────────────────────────┐   │   │
│  │   │                  Cloud SQL (PostgreSQL)                    │   │   │
│  │   │                  Private IP: 10.x.x.x                      │   │   │
│  │   └───────────────────────────────────────────────────────────┘   │   │
│  └───────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Enable Private Service Access

```bash
PROJECT_ID="your-project-id"

# 1. Allocate an IP range for Google managed services
gcloud compute addresses create google-managed-services-default \
  --global \
  --purpose=VPC_PEERING \
  --prefix-length=16 \
  --network=default \
  --project=$PROJECT_ID

# 2. Create the private connection (VPC peering)
gcloud services vpc-peerings connect \
  --service=servicenetworking.googleapis.com \
  --ranges=google-managed-services-default \
  --network=default \
  --project=$PROJECT_ID

# 3. Enable private IP on your Cloud SQL instance
gcloud sql instances patch e2b-postgres \
  --network=default \
  --project=$PROJECT_ID
```

---

## First-Time Setup: Handling PostgreSQL Access

During initial setup, your **local machine** needs to connect to PostgreSQL for one step only: `make prep-cluster`. Here's how to handle this securely.

### What Connects to PostgreSQL?

| Command | Runs From | Needs DB Access? |
|---------|-----------|------------------|
| `make init` | Local machine | ❌ No (GCP APIs only) |
| `make build-and-upload` | Local machine | ❌ No (builds containers) |
| `make plan` | Local machine | ❌ No (Terraform only) |
| `make apply` | Local machine | ❌ No (Terraform only) |
| **`make prep-cluster`** | Local machine | ✅ **Yes** (seeds database) |
| **`make seed-db`** | Local machine | ✅ **Yes** (seeds database) |
| db-migrator job | GCP VMs | ✅ Yes (runs inside cluster) |

> **Important:** Terraform does NOT connect to PostgreSQL. Database migrations run via a db-migrator container inside your GCP cluster, which has private IP access.

### Option A: Temporary Public Access (Recommended for Simplicity)

```
Setup Phase:
  Your Machine ──(Public IP)──▶ Cloud SQL
  E2B VMs ──────(Private IP)──▶ Cloud SQL

After Setup:
  Your Machine ────X (blocked)
  E2B VMs ──────(Private IP)──▶ Cloud SQL
```

**Steps:**

```bash
# 1. Enable Public IP temporarily
gcloud sql instances patch e2b-postgres \
  --assign-ip \
  --authorized-networks=0.0.0.0/0 \
  --project=$PROJECT_ID

# 2. Get public IP for connection string
PUBLIC_IP=$(gcloud sql instances describe e2b-postgres \
  --format="value(ipAddresses.filter(type:PRIMARY).ipAddress)" \
  --project=$PROJECT_ID)

# 3. Use public IP in .env file for initial setup
POSTGRES_CONNECTION_STRING=postgresql://postgres:YOUR_PASSWORD@${PUBLIC_IP}:5432/e2b

# 4. Complete all setup steps including:
#    make init, make apply, cd packages/shared && make prep-cluster

# 5. After prep-cluster succeeds, disable public IP
gcloud sql instances patch e2b-postgres \
  --no-assign-ip \
  --project=$PROJECT_ID

# 6. Update .env to use private IP for future operations
PRIVATE_IP=$(gcloud sql instances describe e2b-postgres \
  --format="value(ipAddresses[0].ipAddress)" \
  --project=$PROJECT_ID)
# Update POSTGRES_CONNECTION_STRING to use $PRIVATE_IP
```

### Option B: Cloud SQL Auth Proxy (Most Secure)

Connect securely from your local machine without any public IP exposure.

```bash
# 1. Download the Cloud SQL Auth Proxy
curl -o cloud-sql-proxy \
  https://storage.googleapis.com/cloud-sql-connectors/cloud-sql-proxy/v2.8.0/cloud-sql-proxy.linux.amd64
chmod +x cloud-sql-proxy

# 2. Authenticate (uses your gcloud credentials)
gcloud auth application-default login

# 3. Start the proxy (runs in background)
./cloud-sql-proxy $PROJECT_ID:$REGION:e2b-postgres &

# 4. Use localhost in your connection string
POSTGRES_CONNECTION_STRING=postgresql://postgres:YOUR_PASSWORD@localhost:5432/e2b

# 5. Run prep-cluster
cd packages/shared && make prep-cluster

# 6. Stop the proxy when done
pkill cloud-sql-proxy
```

### Option C: Restrict to Your IP Only

```bash
# Get your public IP
MY_IP=$(curl -s ifconfig.me)

# Allow only your IP
gcloud sql instances patch e2b-postgres \
  --assign-ip \
  --authorized-networks=$MY_IP/32 \
  --project=$PROJECT_ID
```

### Recommendation

Use **Option A** for the simplest setup:
1. Enable public IP with `0.0.0.0/0` temporarily
2. Complete all setup steps
3. Disable public IP immediately after
4. Your E2B cluster continues working via Private Service Access

---

## Cross-Project VPC Access (if using Internal LB)

If you need to access E2B from other GCP projects:

```hcl
# In your client project, set up VPC peering
resource "google_compute_network_peering" "to_e2b" {
  name         = "peer-to-e2b"
  network      = google_compute_network.client_vpc.self_link
  peer_network = "projects/E2B_PROJECT_ID/global/networks/E2B_VPC_NAME"
}

# In E2B project, accept the peering
resource "google_compute_network_peering" "from_client" {
  name         = "peer-from-client"
  network      = google_compute_network.e2b_vpc.self_link
  peer_network = "projects/CLIENT_PROJECT_ID/global/networks/CLIENT_VPC_NAME"
}
```

---

## SDK Usage

### Python
```python
from e2b import Sandbox

sandbox = Sandbox(domain="your-domain.com")
```

### JavaScript/TypeScript
```javascript
import { Sandbox } from "@e2b/sdk";

const sandbox = new Sandbox({
  domain: "your-domain.com",
});
```

### CLI
```bash
E2B_DOMAIN=your-domain.com e2b <command>
```

---

## Decision Matrix

| Approach | Effort | Public Internet? | Use When |
|----------|--------|------------------|----------|
| Cloud DNS + External LB | Low | Yes | Quick start, will add restrictions later |
| Cloud DNS + Cloud Armor IP Allowlist | Medium | Yes (filtered) | Need external access from known IPs |
| Cloud DNS + Internal LB | High | No | Full private access, VPC-only |

---

## Troubleshooting

If any problems arise, open [a Github Issue on the repo](https://github.com/e2b-dev/infra/issues).

### Common Issues

1. **TLS Certificate not issuing**: Ensure DNS records are correctly propagated. Check Certificate Manager in GCP Console.

2. **Quota errors**: Request quota increases for Persistent Disk SSD (2500GB) and CPUs (24+).

3. **VPC Peering not working**: Ensure both sides of the peering are configured and routes are exported/imported.

4. **Internal LB not accessible**: Verify proxy-only subnet is created and firewall rules allow traffic from your source ranges.

---

## Setup Log: sandbox.dev.augmentcode.com

This section documents the actual setup steps taken for deploying E2B with the domain `sandbox.dev.augmentcode.com`.

### Environment

| Item | Value |
|------|-------|
| E2B GCP Project | `sandbox-env-dev-485817` |
| Parent DNS Project | `system-services-dev` |
| Domain | `sandbox.dev.augmentcode.com` |
| Parent DNS Zone | `dev-zone` (manages `dev.augmentcode.com`) |

---

### DNS Delegation Setup

#### How DNS Delegation Works

The NS record doesn't point to a GCP project directly - it points to **nameservers**. The delegation says:

> "For any DNS queries about `sandbox.dev.augmentcode.com` and anything under it, go ask these nameservers instead."

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Query: api.sandbox.dev.augmentcode.com                                  │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  Step 1: Ask dev.augmentcode.com (in system-services-dev)               │
│                                                                          │
│  Response: "I have an NS record that says:                              │
│             sandbox → ns-cloud-a1.googledomains.com                      │
│             Go ask THOSE servers instead."                               │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  Step 2: Ask ns-cloud-a1.googledomains.com                              │
│                                                                          │
│  These nameservers serve the zone created in sandbox-env-dev-485817.    │
│                                                                          │
│  Response: "api.sandbox.dev.augmentcode.com → 34.x.x.x"                 │
└─────────────────────────────────────────────────────────────────────────┘
```

The **nameservers are the bridge** - they're assigned to your zone in the E2B project, and you tell the parent zone to delegate to them.

#### Step 1: Set Domain in E2B Environment

```bash
# In .env.prod
DOMAIN_NAME=sandbox.dev.augmentcode.com
```

#### Step 2: Run E2B Terraform (Creates the DNS Zone)

```bash
cd infra
make set-env ENV=prod
make init
make apply
```

This creates a Cloud DNS zone in `sandbox-env-dev-485817`.

#### Step 3: Get Nameservers from E2B Project

```bash
# List zones to find the zone name
gcloud dns managed-zones list --project=sandbox-env-dev-485817

# Get nameservers (replace ZONE_NAME with actual name, e.g., "e2b-zone")
gcloud dns managed-zones describe ZONE_NAME \
  --format="value(nameServers)" \
  --project=sandbox-env-dev-485817
```

Example output:
```
ns-cloud-a1.googledomains.com.
ns-cloud-a2.googledomains.com.
ns-cloud-a3.googledomains.com.
ns-cloud-a4.googledomains.com.
```

#### Step 4: Create NS Delegation in Parent Zone

```bash
# Replace nameservers with actual values from Step 3
gcloud dns record-sets create sandbox.dev.augmentcode.com. \
  --zone=dev-zone \
  --type=NS \
  --ttl=300 \
  --rrdatas="ns-cloud-a1.googledomains.com.,ns-cloud-a2.googledomains.com.,ns-cloud-a3.googledomains.com.,ns-cloud-a4.googledomains.com." \
  --project=system-services-dev
```

#### Step 5: Verify DNS Delegation

```bash
# Check NS records
dig NS sandbox.dev.augmentcode.com

# After E2B is deployed, check A records
dig api.sandbox.dev.augmentcode.com
dig +short sandbox.dev.augmentcode.com
```

#### Quick One-Liner (Combines Steps 3-4)

```bash
# Get nameservers and create delegation
NS=$(gcloud dns managed-zones describe ZONE_NAME \
  --format="value(nameServers)" \
  --project=sandbox-env-dev-485817 | tr '\n' ',' | sed 's/,$//')

gcloud dns record-sets create sandbox.dev.augmentcode.com. \
  --zone=dev-zone \
  --type=NS \
  --ttl=300 \
  --rrdatas="$NS" \
  --project=system-services-dev
```

---

### What Gets Created

| Record | Type | Purpose |
|--------|------|---------|
| `sandbox.dev.augmentcode.com` | A | Root domain → Load Balancer |
| `*.sandbox.dev.augmentcode.com` | A | Wildcard → Load Balancer |
| `_acme-challenge.sandbox.dev.augmentcode.com` | CNAME | TLS certificate validation |

This enables:
- `api.sandbox.dev.augmentcode.com` → E2B API
- `nomad.sandbox.dev.augmentcode.com` → Nomad UI
- `{sandbox-id}.sandbox.dev.augmentcode.com` → Individual sandboxes

---

### Issues Encountered and Solutions

#### 1. Boot Disk Size Too Small for Swap File

**Symptom:** Nomad build and client nodes fail to start. Startup script logs show:
```
fallocate: fallocate failed: No space left on device
```

**Root Cause:** The default boot disk size (100GB) is too small for the startup script's swap file creation (100GB swap on 100GB disk).

**Solution:** Increase boot disk size in `.env.dev`:
```bash
# Before
FC_ORCHESTRATOR_NODE_BOOT_DISK_SIZE=100
CLIENT_CLUSTER_BOOT_DISK_SIZE=100

# After
FC_ORCHESTRATOR_NODE_BOOT_DISK_SIZE=200
CLIENT_CLUSTER_BOOT_DISK_SIZE=200
```

Then run `make plan && make apply` to recreate the instances.

---

#### 2. Database Connection Using Public IP Instead of Private IP

**Symptom:** API services fail to connect to Cloud SQL. Logs show connection timeouts.

**Root Cause:** The connection string in GCP Secrets Manager was using Cloud SQL's public IP instead of the private IP.

**Solution:** Always use the **private IP** for the `e2b-postgres-connection-string` secret:

```bash
# Get the PRIVATE IP (not public!)
gcloud sql instances describe e2b-postgres \
  --format="value(ipAddresses.filter(type=PRIVATE).ipAddress)" \
  --project=$PROJECT_ID

# Connection string should use private IP (10.x.x.x), not public (34.x.x.x)
postgresql://postgres:PASSWORD@10.x.x.x:5432/e2b
```

---

#### 3. Template Build Fails with "No Space Left on Device" or CPU/RAM Limits

**Symptom:** Building templates with `e2b template create` fails:
```
dpkg: error processing archive ... (--unpack):
cannot copy extracted data ... failed to write (No space left on device)
```

Or when specifying CPU/RAM:
```
CPU can't be higher than X
Memory can't be higher than X MiB
```

**Root Cause:** The default tier (`base_v1`) has resource limits that may be too low for your workloads.

**Solution:** Since you're self-hosting, you can directly update the `tiers` table in PostgreSQL:

```sql
-- Connect to Cloud SQL
gcloud sql connect e2b-postgres --user=postgres --project=$PROJECT_ID

-- View current tier configuration
SELECT id, name, disk_mb, max_vcpu, max_ram_mb, concurrent_instances FROM tiers;

-- Update tier for higher resource limits (e.g., 64GB disk, 8 vCPU, 32GB RAM)
UPDATE tiers SET
  disk_mb = 65536,           -- 64 GB
  max_vcpu = 8,              -- Allow up to 8 vCPU
  max_ram_mb = 32768         -- Allow up to 32 GB RAM
WHERE id = 'base_v1';

-- Verify
SELECT id, name, disk_mb, max_vcpu, max_ram_mb FROM tiers;
```

**Understanding Tier Limits:**

| Resource | Set Via | Source |
|----------|---------|--------|
| CPU | CLI `--cpu-count` or `e2b.toml` | Validated against tier's `max_vcpu` |
| RAM | CLI `--memory-mb` or `e2b.toml` | Validated against tier's `max_ram_mb` |
| **Disk** | **Tier only** | Comes from tier's `disk_mb` |

**Recommended Tier Configurations:**

| Use Case | disk_mb | max_vcpu | max_ram_mb |
|----------|---------|----------|------------|
| **Minimal** (default) | 512 | 2 | 512 |
| **Development** | 10240 (10GB) | 4 | 8192 (8GB) |
| **Standard Agent** | 32768 (32GB) | 4 | 16384 (16GB) |
| **Heavy Agent** | 65536 (64GB) | 8 | 32768 (32GB) |
| **ML/Large Builds** | 102400 (100GB) | 16 | 65536 (64GB) |

**Creating Custom Tiers:**

```sql
-- Create a high-resource tier for agent workloads
INSERT INTO tiers (id, name, disk_mb, concurrent_instances, max_length_hours, max_vcpu, max_ram_mb, concurrent_template_builds)
VALUES ('agent_tier', 'Agent Workloads', 65536, 100, 24, 16, 65536, 10);

-- Assign a team to the new tier
UPDATE teams SET tier = 'agent_tier' WHERE id = 'YOUR_TEAM_UUID';
```

---

#### 4. DNS Records in system-services-dev Need Updating

**Context:** If you previously had DNS records pointing to a different project or IP, you need to update them.

**Solution:** Update DNS records in the parent zone to point to the new load balancer IP:

```bash
# Get the new load balancer IP
LB_IP=$(gcloud compute forwarding-rules describe e2b-https-forwarding-rule \
  --global \
  --format="value(IPAddress)" \
  --project=sandbox-env-dev-485817)

# If you have direct A records in the parent zone (not using NS delegation), update them:
gcloud dns record-sets update sandbox.dev.augmentcode.com. \
  --zone=dev-zone \
  --type=A \
  --ttl=300 \
  --rrdatas="$LB_IP" \
  --project=system-services-dev
```

However, with proper NS delegation (recommended), the parent zone only needs NS records pointing to the E2B project's nameservers - the A records are managed in the E2B project's zone.

---

#### 5. Database Migrations Not Applied

**Symptom:** API returns errors about missing tables or columns.

**Solution:** Run database migrations:

```bash
cd infra
make migrate
```

This runs the db-migrator job in Nomad to apply all schema changes.

---

### Creating Custom Templates

Templates define the environment that sandboxes run in. For detailed documentation, see `packages/shared/README.md`.

#### Template Workflow

**Step 1: Update tier limits** (if you need higher resources than defaults):

```sql
-- Connect to Cloud SQL
gcloud sql connect e2b-postgres --user=postgres --project=YOUR_PROJECT_ID

-- Update tier for larger templates (e.g., 4 CPU, 16GB RAM, 64GB disk)
UPDATE tiers SET
  disk_mb = 65536,      -- 64 GB
  max_vcpu = 8,         -- Allow up to 8 vCPU
  max_ram_mb = 32768    -- Allow up to 32 GB RAM
WHERE id = 'base_v1';
```

**Step 2: Create or customize a Dockerfile**

Key considerations for E2B Dockerfiles:
- **No ENTRYPOINT/CMD needed**: E2B sandboxes use their own init system (`envd`)
- **WORKDIR**: Set to where you want commands to run (e.g., `/workspace`)
- **Tools**: Install everything you need - it's available when sandbox starts

**Step 3: Create the template** using CLI flags (for new templates):

```bash
export E2B_API_KEY="e2b_..."
export E2B_DOMAIN="sandbox.dev.augmentcode.com"

# First-time creation - e2b.toml is NOT read, use CLI flags
e2b template create my-template --dockerfile Dockerfile --cpu-count 4 --memory-mb 16384
```

**Step 4: For rebuilds**, use `e2b template build` which reads from `e2b.toml`:

```bash
# After initial creation, e2b.toml is generated with template_id
e2b template build
```

#### Template Commands Reference

| Command | Purpose | Reads e2b.toml? |
|---------|---------|-----------------|
| `e2b template create <name>` | Create NEW template | ❌ No - uses CLI flags |
| `e2b template build` | Rebuild EXISTING template | ✅ Yes |
| `e2b template list` | List all templates | N/A |
| `e2b template delete <id>` | Delete a template | N/A |

#### e2b.toml Configuration

After running `e2b template create`, an `e2b.toml` file is generated:

```toml
template_id = "abc123xyz"    # Auto-generated, required for rebuilds
template_name = "my-template"
dockerfile = "Dockerfile"
cpu_count = 4
memory_mb = 16384
```

---

### Testing the Setup

#### Using the E2B SDK

```python
from e2b import Sandbox

# Create a sandbox
sbx = Sandbox(
    template="base",
    domain="sandbox.dev.augmentcode.com",
    api_key="e2b_YOUR_API_KEY"
)

# Run a command
result = sbx.commands.run("echo 'Hello from E2B!'")
print(result.stdout)

# List all running sandboxes
sandboxes = Sandbox.list(
    domain="sandbox.dev.augmentcode.com",
    api_key="e2b_YOUR_API_KEY"
)
print(f"Running sandboxes: {len(sandboxes)}")

# Clean up
sbx.kill()
```

#### Using the E2B CLI

```bash
# Set environment variables
export E2B_API_KEY=e2b_YOUR_API_KEY
export E2B_DOMAIN=sandbox.dev.augmentcode.com

# Build a template
e2b template create --name my-template --dockerfile ./Dockerfile

# List templates
e2b template list

# Create a sandbox
e2b sandbox create --template my-template
```

#### Test Script

A test script is available at `infra/scripts/test_sandbox.py`:

```bash
# Install dependencies
pip install e2b python-dotenv

# Run tests
python infra/scripts/test_sandbox.py -t base
python infra/scripts/test_sandbox.py -t my-template -c "ls -la"
python infra/scripts/test_sandbox.py -l  # List only
```

---

### Summary of Configuration Changes Made

| File/Setting | Change | Reason |
|--------------|--------|--------|
| `.env.dev` → `DOMAIN_NAME` | Set to `sandbox.dev.augmentcode.com` | Correct domain for the environment |
| `.env.dev` → `FC_ORCHESTRATOR_NODE_BOOT_DISK_SIZE` | `100` → `200` | Swap file needs more space |
| `.env.dev` → `CLIENT_CLUSTER_BOOT_DISK_SIZE` | `100` → `200` | Swap file needs more space |
| GCP Secret `e2b-postgres-connection-string` | Use private IP (`10.x.x.x`) | VMs can't reach public IP |
| Database `tiers.disk_mb` | `512` → `65536` | Templates need more disk space (64GB) |
| Database `tiers.max_vcpu` | `2` → `8` | Allow higher CPU templates |
| Database `tiers.max_ram_mb` | `512` → `32768` | Allow higher RAM templates (32GB) |
| Parent DNS zone | Added NS delegation | Route DNS to E2B project's zone |



