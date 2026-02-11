# FinOps Assessment Report: Data Processing EC2 Instance

**Date:** 2026-02-11
**Account:** 212232911689
**Region:** eu-west-1 (Ireland)
**Assessed by:** FinOps Review / Cloud Engineering

---

## 1. Instance Overview

| Attribute             | Value                                       |
|-----------------------|---------------------------------------------|
| **Instance ID**       | `i-0e55e33c85232af55`                       |
| **Name Tag**          | `data_processing`                           |
| **Instance Type**     | `m7g.4xlarge` (16 vCPUs, 64 GB RAM, ARM/Graviton3) |
| **Architecture**      | `arm64` (AWS Graviton3)                     |
| **State**             | Running (continuously since 2025-10-21)     |
| **Availability Zone** | eu-west-1a                                  |
| **Platform**          | Linux/UNIX (Ubuntu 24.04 ARM)               |
| **AMI**               | `ami-0a8e414ec1513e646` (custom `ubuntu-uv-24.04-1734711221`, created 2024-12-20) |
| **Key Pair**          | `expandi-ed25519`                           |
| **IAM Role**          | `dataprocessing_instance_role` (Owner: datateam) |
| **Public IP**         | `52.210.58.98` (Elastic IP)                 |
| **Private IP**        | `172.32.19.34`                              |
| **EBS Optimized**     | Yes                                         |
| **Detailed Monitoring** | **Disabled** (basic 5-min only)           |
| **IMDSv2**            | Required (good)                             |
| **Managed By**        | Terraform (`ClientToken: terraform-20250107133723887500000002`) |

---

## 2. In-Instance Resource Summary (Live Data — 2026-02-11 ~14:53 UTC)

| Resource | Value | Status |
|----------|-------|--------|
| **Total RAM** | 64 GB | See memory analysis below |
| **Used RAM** | 32 GB (50%) | **HIGH — driven by Jupyter kernel leak** |
| **Available RAM** | 28 GB (47%) | Misleadingly OK — swap masks the problem |
| **Swap Total** | 16 GB (`/dev/nvme1n1` partition) | Dedicated swap volume |
| **Swap Used** | **15.4 GB (97%)** | **CRITICAL — nearly full** |
| **Effective Memory Pressure** | **47.4 GB used** (32 GB RAM + 15.4 GB swap) | System is memory-constrained |
| **Root Disk** | 8.1 GB / 30 GB (27%) | Healthy |
| **Data Disk** | 85 GB / 100 GB (86%) | **Approaching full** |
| **Data Disk Filesystem** | btrfs with `compress=zstd:3` | 259 GB logical data compressed to 85 GB |
| **Trash** | **39 GB** reclaimable in `/data/.Trash-1000/` | Easy win |
| **Total Processes** | 379 | High count |
| **Zombie Processes** | 0 | Clean |
| **Uptime** | 97 days (since 2025-11-06) | |
| **Kernel** | Linux 6.14.0-1014-aws aarch64 | Ubuntu 24.04 ARM |
| **earlyoom** | Installed and running | OOM protection active — indicates past memory issues |

### CRITICAL FINDING: 46 Jupyter Kernels Consuming 20.6 GB RAM

The single largest resource problem on this instance is **46 ipykernel processes** collectively consuming **20.6 GB of RAM**:

| Category | Count | Total RSS | Notes |
|----------|-------|-----------|-------|
| **Stale kernels (Feb 4–10)** | **36** | ~6.5 GB | Running 1–7 days, likely abandoned notebooks |
| **Today's kernels** | 10 | ~14.1 GB | Active sessions, includes 1 runaway |
| **Total ipykernel** | **46** | **20.6 GB** | 32% of total RAM |

**Top memory-consuming kernels:**

| PID | Started | RSS | CPU | Status |
|-----|---------|-----|-----|--------|
| 2293423 | Today 14:46 | **11.3 GB** | 26% | **Runaway** — active notebook consuming massive memory |
| 2137509 | Feb 04 | **2.2 GB** | 0% | **Stale 7 days** — likely abandoned |
| 2272140 | Today 11:08 | **1.5 GB** | 0.4% | Active session |
| 2187790 | Feb 05 | **1.1 GB** | 0% | **Stale 6 days** — likely abandoned |
| 2195193 | Feb 06 | 540 MB | 0% | **Stale 5 days** |
| 2186984 | Feb 05 | 325 MB | 0% | **Stale 6 days** |
| 36 others | Feb 04–10 | ~3.6 GB | 0% | All stale, 22–27 MB each minimum |

### Other Memory Consumers

| Process Category | Count | Total RSS | Notes |
|-----------------|-------|-----------|-------|
| VSCode Server | 21 | **4.3 GB** | 2 active VSCode sessions (Pylance is heavy) |
| Jupyter Notebook server | 1 | 320 MB | Running since Feb 04 |
| Grafana | 1 | 119 MB | Running since Nov 2025 |
| Nginx | — | minimal | Reverse proxy for Jupyter |
| CloudWatch Agent | — | minimal | Already installed |
| SSM Agent | — | minimal | Already available for private access |

### Memory Budget Summary

| Component | RAM Used | After Cleanup |
|-----------|----------|---------------|
| Jupyter kernels (46) | 20.6 GB | **~3 GB** (keep only active sessions) |
| VSCode Server | 4.3 GB | 4.3 GB (active use) |
| Jupyter server | 320 MB | 320 MB |
| Grafana | 119 MB | 119 MB |
| System + services | ~2 GB | ~2 GB |
| Kernel/buffers | ~4.7 GB | ~4.7 GB |
| **Total** | **~32 GB** | **~14.4 GB** |
| **Swap used** | **15.4 GB** | **~0 GB** |

**Key insight:** After cleaning up stale kernels, actual memory needs drop to ~14–15 GB. This means a **32 GB instance is viable** — but only if kernel lifecycle management is implemented to prevent the leak from recurring.

### Disk Usage Breakdown (btrfs with zstd compression)

| Directory | Logical Size | Notes |
|-----------|-------------|-------|
| `/data/notebook/` | 186 GB | Main workspace — compressed to ~60 GB on disk |
| `/data/notebook/Reporting/` | 70 GB | Largest notebook subdirectory |
| `/data/notebook/Data Integration & Automations/` | 66 GB | Second largest |
| `/data/notebook/Other scripts/` | 48 GB | Third largest |
| `/data/.Trash-1000/` | **39 GB** | **Deleted files not purged — empty immediately** |
| `/data/data/` | 21 GB | Data files |
| `/data/aws-development-notebook/` | 6.5 GB | Development notebooks |
| `/data/Matching Tool Manual/` | 3 GB | Manual data |
| `/data/datateam-workspace/` | 2.6 GB | Python workspace + venv |

### Running Services

| Service | Purpose | Memory | Notes |
|---------|---------|--------|-------|
| `jupyter.service` | Jupyter Notebook (systemd managed) | 320 MB | Auto-restarts, runs as `ubuntu` user |
| `grafana-server.service` | Grafana dashboards | 119 MB | Running 3+ months |
| `nginx.service` | Reverse proxy for Jupyter (ports 80/443) | minimal | |
| `amazon-cloudwatch-agent.service` | Metrics collection | minimal | Already installed |
| `amazon-ssm-agent` | SSM access | minimal | **Already available — could replace SSH** |
| `earlyoom.service` | OOM protection | minimal | Kills processes before kernel OOM |

---

## 3. Problems Identified

### PROBLEM 1 — 46 Zombie Jupyter Kernels Leaking 20.6 GB RAM (CRITICAL / Performance)

**Finding:** There are **46 ipykernel processes** running on the instance, consuming a combined **20.6 GB of RSS memory**. Of these, **36 are stale** — started between Feb 4–10 and no longer actively used (0% CPU). Kernels are never cleaned up when notebooks are closed or users disconnect.

The worst offender is PID `2293423` (started today at 14:46), consuming **11.3 GB of RAM and 26% CPU** — a single runaway notebook execution.

**Root Cause:** The Jupyter Notebook server (`jupyter.service`) runs as a persistent systemd service with no kernel lifecycle management:
- No `MappingKernelManager.cull_idle_timeout` configured
- No `MappingKernelManager.cull_interval` configured
- Kernels persist indefinitely even when the browser tab is closed
- Users appear to open notebooks, run them, and never shut down kernels

**Impact:**
- 20.6 GB of RAM consumed by mostly-idle processes
- **Swap is 97% full (15.4 GB / 16 GB)** as a direct consequence — the system has been forced to swap
- Swapping degrades performance of ALL processes on the instance, including active data processing jobs
- `earlyoom` service is installed and running, indicating this has been a recurring OOM issue
- This kernel leak is the **primary reason the instance appears to need 64 GB of RAM** — after cleanup, actual needs are ~14–15 GB

---

### PROBLEM 2 — Swap 97% Full — System Under Memory Pressure (CRITICAL / Performance)

**Finding:** The 16 GB swap partition (`/dev/nvme1n1`) is **97% utilized** (15.4 GB used):

| Metric | Value |
|--------|-------|
| RAM Used | 32 GB / 64 GB (50%) |
| Swap Used | **15.4 GB / 16 GB (97%)** |
| Total Virtual Memory Used | **47.4 GB** |
| Available RAM | 28 GB (but misleading — see below) |

The "28 GB available" metric is misleading because Linux counts memory that could be reclaimed from caches, but the **15.4 GB of swapped-out data** represents real process memory that was pushed to disk. If those swapped processes become active again (e.g., user reopens a stale notebook), the system will need to swap pages back in, causing severe performance degradation.

**Impact:** Any burst data processing job that needs significant memory will compete with 20+ GB of stale kernel memory, triggering heavy swap I/O and slowing the job dramatically. This is likely a contributing factor to why batch jobs sometimes spike to 99% CPU — they may be CPU-bound waiting on swap I/O.

---

### PROBLEM 3 — Severely Over-Provisioned CPU (CRITICAL / Cost)

**Finding:** The instance is an `m7g.4xlarge` with **16 vCPUs and 64 GB RAM**, yet the 30-day CPU utilization data reveals an extremely low average:

| Metric           | Value     |
|------------------|-----------|
| **30-Day Average CPU** | **1.3%** |
| **Peak CPU**     | **99.6%** (brief spike on Jan 15; 8 days showed spikes >80%) |
| **Typical Daily Average** | 0.2% — 2.0% |
| **Lowest Daily Avg** | 0.18% (Jan 24) |
| **Highest Daily Avg** | 11.6% (Jan 18 — outlier) |

**Daily CPU Breakdown (30 days):**

| Date | Avg CPU | Max CPU | Pattern |
|------|---------|---------|---------|
| Jan 12 | 1.85% | 97.5% | Brief burst spike |
| Jan 13 | 1.46% | 86.9% | Brief burst spike |
| Jan 14 | 1.22% | 21.0% | Low usage |
| Jan 15 | 2.05% | **99.6%** | Brief burst spike |
| Jan 16 | 0.62% | 13.5% | Low usage |
| Jan 17 | 0.29% | 1.7% | Near idle |
| Jan 18 | **11.60%** | 89.7% | Sustained batch job |
| Jan 19 | 0.97% | 13.3% | Low usage |
| Jan 20 | 0.58% | 10.1% | Low usage |
| Jan 21 | 1.12% | 14.5% | Low usage |
| Jan 22 | 2.05% | 99.5% | Brief burst spike |
| Jan 23 | 0.62% | 99.4% | Brief burst spike |
| Jan 24 | 0.18% | 1.6% | Near idle |
| Jan 25 | 1.33% | 88.4% | Brief burst spike |
| Jan 26 | 1.64% | 87.7% | Brief burst spike |
| Jan 27 | 0.63% | 8.9% | Low usage |
| Jan 28 | 0.95% | 11.1% | Low usage |
| Jan 29 | 0.79% | 11.0% | Low usage |
| Jan 30 | 0.38% | 4.8% | Near idle |
| Jan 31 | 0.20% | 1.4% | Near idle |
| Feb 1 | 0.60% | 11.6% | Low usage |
| Feb 2 | 1.78% | 13.6% | Low usage |
| Feb 3 | 1.44% | 13.4% | Low usage |
| Feb 4 | 0.41% | 9.5% | Low usage |
| Feb 5 | 0.37% | 12.9% | Low usage |
| Feb 6 | 0.20% | 2.0% | Near idle |
| Feb 7 | 0.19% | 1.2% | Near idle |
| Feb 8 | 0.31% | 10.5% | Low usage |
| Feb 9 | 0.64% | 11.4% | Low usage |
| Feb 10 | 0.85% | 48.4% | Moderate spike |
| Feb 11 | 4.22% | 4.7% | Low usage |

**Usage Pattern Analysis:** This is a classic **batch processing workload**. On 8 out of 31 days, CPU spiked above 80%, but these are brief bursts — the daily average never exceeded 11.6% even on the busiest day. On 23 out of 31 days, the average CPU was under 2%. On many days, the instance is effectively idle.

**Impact:** At on-demand pricing (~$0.7276/hr), this instance costs approximately **$524/month ($6,290/year)**. With an average utilization of just 1.3%, the vast majority of this spend is wasted on idle capacity. The instance is using roughly **1/50th** of its available compute capacity on a sustained basis.

---

### PROBLEM 4 — No Reserved Instances or Savings Plans (HIGH / Cost)

**Finding:** The instance has been running continuously since at least **2025-01-07** (Terraform creation date), with the latest launch on **2025-10-21**. There are:
- **Zero** active Reserved Instances in the account
- **No** Savings Plans coverage detected

**Actual Spend (Last 30 days):**

| Period            | Daily Cost | Period Cost |
|-------------------|-----------|-------------|
| Jan 12 – Feb 1   | $17.46/day | **$349.25** |
| Feb 1 – Feb 11   | $17.46/day | **$174.62** |
| **Projected Monthly** | — | **~$524/month** |

**Impact:** The entire compute spend is at full on-demand rates. For a workload running 24/7 for over 13 months, this represents a significant missed savings opportunity of **30-60%** depending on commitment type.

---

### PROBLEM 5 — Data Disk at 86% with 39 GB in Trash (HIGH / Disk)

**Finding:** The 100 GB data volume (`/dev/nvme2n1p1`, btrfs with zstd:3 compression) is at **86% capacity** (85 GB used of 100 GB). There is **39 GB of deleted files sitting in `/data/.Trash-1000/`** that have not been purged.

| Disk Area | Logical Size | Notes |
|-----------|-------------|-------|
| `/data/notebook/` | 186 GB | Compressed to ~60 GB on disk via btrfs zstd |
| `/data/.Trash-1000/` | **39 GB** | Deleted files — can be emptied immediately |
| `/data/data/` | 21 GB | Data files |
| `/data/aws-development-notebook/` | 6.5 GB | Dev notebooks |
| Other | ~6 GB | Workspace, tools, etc. |

**Impact:** At 86% capacity, a single large data processing job could fill the disk and crash running processes. Emptying the Trash alone would drop usage to approximately **55-60%** — a significant safety margin.

---

### PROBLEM 6 — Unencrypted Root EBS Volume (MEDIUM / Security & Compliance)

**Finding:** The instance has **3 EBS volumes attached**, but the root volume is unencrypted:

| Volume ID | Device | Type | Size | IOPS | Encrypted | Name Tag |
|-----------|--------|------|------|------|-----------|----------|
| `vol-0555a9dbb1b6d649b` | `/dev/sda1` (root) | gp3 | 32 GB | 3,000 | **No** | *(none)* |
| `vol-0b37346123ae20c29` | `/dev/sdf` | gp2 | 100 GB | 300 | Yes | `data_processing` |
| `vol-0a4d0644cc2f450e0` | `/dev/sdg` | gp2 | 16 GB | 100 | Yes | `data_processing_swap` |

**Notes:**
- All 3 volumes have `DeleteOnTermination: false` — good for data protection, but creates orphaned volume risk if the instance is terminated
- The root volume is the **only** unencrypted volume — the data and swap volumes are properly encrypted with KMS key `e0325dd0-e848-4090-9e7b-a1119eddf222`

**Impact:** The unencrypted root volume does not meet security best practices and may violate compliance requirements (SOC 2, GDPR, ISO 27001). The OS disk may contain cached credentials, logs, or sensitive configuration data.

---

### PROBLEM 7 — Legacy gp2 Volumes (MEDIUM / Cost & Performance)

**Finding:** Two of the three EBS volumes are still using the **legacy `gp2` volume type**:

| Volume | Type | Size | IOPS (Actual) | IOPS (gp3 Baseline) | Throughput |
|--------|------|------|---------------|---------------------|------------|
| Data (`/dev/sdf`) | **gp2** | 100 GB | 300 (size-based) | 3,000 (free baseline) | 125 MB/s (gp2 limit) |
| Swap (`/dev/sdg`) | **gp2** | 16 GB | 100 (size-based) | 3,000 (free baseline) | 125 MB/s (gp2 limit) |

**Impact:**
- **Performance:** The 100 GB data volume is limited to **300 IOPS** on gp2 (3 IOPS/GB). Migrating to gp3 would give **3,000 baseline IOPS** — a **10x improvement** at no extra cost.
- **Cost:** gp2 costs $0.10/GB/month vs gp3 at $0.08/GB/month. Migrating saves **$2.32/month** on the 116 GB combined, plus delivers significantly better performance.

---

### PROBLEM 8 — Public Internet Exposure (MEDIUM / Security)

**Finding:** The instance has a **public Elastic IP** (`52.210.58.98`) and is attached to 1 security group:

**SG: `data_processing` (sg-044921bc743d3f1d5)**

| Port | Protocol | Source IPs | Description |
|------|----------|-----------|-------------|
| 22 (SSH) | TCP | `13.95.148.101/32`, `213.86.211.62/32`, `72.146.36.228/32` | SSH access from 3 IPs |
| 80 (HTTP) | TCP | `13.95.148.101/32`, `213.86.211.62/32`, `72.146.36.228/32` | Jupyter/Nginx from 3 IPs |
| 443 (HTTPS) | TCP | `13.95.148.101/32`, `213.86.211.62/32`, `72.146.36.228/32` | Nginx HTTPS from 3 IPs |
| **Outbound** | ALL | `0.0.0.0/0` | Unrestricted outbound |

**Assessment:** The inbound rules are **reasonably scoped** — only 3 specific IPs with port-level restrictions. This is significantly better than the Airflow instance's security groups. However:
- `13.95.148.101/32` has **no description** — unclear who/what this IP belongs to
- The instance is still **publicly exposed** when a private approach (VPN, SSM, bastion) would be more secure
- SSH on port 22 is open to the internet (from specific IPs, but still a target for probes)

**Impact:** While the attack surface is limited to 3 known IPs on specific ports, the instance remains directly addressable from the internet. If any of the 3 allowlisted IPs are compromised, the attacker gains SSH, HTTP, and HTTPS access.

---

### PROBLEM 9 — Auto-Generated Terraform Policy Names (LOW / Governance)

**Finding:** The IAM role `dataprocessing_instance_role` has **6 policies** (5 managed + 1 inline):

| Policy Name | Purpose | Scope | Concern |
|-------------|---------|-------|---------|
| `terraform-20250124135102474400000001` | S3 access to `expandi-cyance-tables-backup` | Well-scoped (specific bucket + actions) | **Unreadable auto-generated name** |
| `terraform-20250127112819787400000001` | S3 access to `expandi-visit-backup` | Well-scoped (specific bucket + actions) | **Unreadable auto-generated name; shared across 2 roles** |
| `terraform-20250227160323159300000001` | Secrets Manager access to `data/*` | Mostly well-scoped | **`secretsmanager:ListSecrets` on `Resource: *`**; shared across 2 roles |
| `allow_codeartifact_read` | CodeArtifact read for `expandi-python` | Well-scoped | OK |
| `CloudWatchAgentServerPolicy` | CloudWatch Agent permissions | AWS-managed | OK |
| `kompass-raw-visits-put-objects` (inline) | S3 PutObject to `kompass-raw-visits` | Well-scoped | **Should be converted from inline to managed policy** |

**Overall IAM Assessment:** The permissions are **much better scoped** than the Airflow instance. All S3 policies target specific buckets with specific actions. The main issues are:
1. Three Terraform-generated policy names are unreadable timestamps — impossible to audit at a glance
2. `secretsmanager:ListSecrets` is granted on `Resource: *` (allows listing all secret names in the account)
3. Three policies (`terraform-20250124*`, `terraform-20250127*`, `terraform-20250227*`) are attached to 2 roles each — changes affect both roles
4. The inline policy should be a managed policy for consistency

---

### PROBLEM 10 — Detailed Monitoring Disabled (LOW / Observability)

**Finding:** CloudWatch detailed monitoring is **disabled**. The instance only has basic 5-minute metric granularity.

**Impact:** With only 5-minute intervals, the brief CPU spikes observed in this batch workload may not be accurately captured. The actual peak CPU could be higher or shorter than what the 5-minute samples show. For a data processing instance where burst timing matters for right-sizing decisions, 1-minute granularity would provide much better data.

---

### PROBLEM 11 — Minimal Tagging (LOW / Governance & Cost Allocation)

**Finding:** The instance has only **3 tags**:

| Tag Key | Tag Value |
|---------|-----------|
| Name | data_processing |
| Owner | datateam |
| Terraform | true |

Missing standard tags:
- `Environment` (prod/staging/dev)
- `CostCenter` or `Project`
- `Application` (what application/pipeline runs here?)
- `Schedule` (for start/stop automation — critical for a batch workload)

**Impact:** Without an `Environment` tag, it's unclear if this is production or development. Without a `Schedule` tag, automated start/stop cannot target the instance — which is especially wasteful for a batch workload that is idle most of the time.

---

## 3a. Network & Disk I/O Summary (30-Day CloudWatch Data)

### Network Activity Pattern

| Period | Daily Network In (Avg) | Pattern |
|--------|----------------------|---------|
| High days (Jan 14, Jan 22, Feb 2, Feb 3) | 13–19 GB/day | Bulk data ingestion |
| Medium days | 2–6 GB/day | Moderate processing |
| Idle days (Jan 17, Jan 24, Jan 31, Feb 7) | 12–38 MB/day | Near zero activity |

The network pattern **strongly correlates with CPU spikes** — on days with high CPU, network ingress is also high, confirming this is a batch data processing workload that ingests, processes, and likely uploads data to S3.

### Disk I/O Pattern (100 GB Data Volume)

| Day | Read Ops | Notes |
|-----|----------|-------|
| Jan 14 | 1,426,397 | Heavy disk read (data processing day) |
| Jan 20 | 171,304 | Significant read |
| Jan 22 | 33,140 | Moderate read |
| Most other days | 0–17,000 | Minimal activity |

Disk read activity is **sporadic and bursty**, confirming the instance is idle most of the time.

---

## 4. Suggestions & Recommendations

### RECOMMENDATION 1 — Fix Jupyter Kernel Leak (IMMEDIATE / Critical)

This is the **prerequisite for right-sizing**. Without fixing the kernel leak, the instance will always appear to need 64 GB of RAM.

**Step 1 — Configure automatic kernel culling in Jupyter:**

Add to the Jupyter config (`/home/ubuntu/.jupyter/jupyter_notebook_config.py` or equivalent):
```python
# Cull idle kernels after 1 hour of inactivity
c.MappingKernelManager.cull_idle_timeout = 3600      # seconds
c.MappingKernelManager.cull_interval = 300            # check every 5 minutes
c.MappingKernelManager.cull_connected = True          # cull even if browser tab is open but idle
c.MappingKernelManager.cull_busy = False              # don't cull actively running kernels
```

**Step 2 — Kill all stale kernels immediately:**
```bash
# Kill the 36 stale kernels from Feb 4-10 (confirm with users first)
ps aux | grep ipykernel | grep -v grep | awk '$9 ~ /Feb/ {print $2}' | xargs kill
```

**Step 3 — Investigate the 11.3 GB runaway kernel (PID 2293423):**
- Started today at 14:46, using 11.3 GB RAM and 26% CPU
- This is a single notebook consuming more memory than all other 45 kernels combined
- Likely loading very large DataFrames without cleanup — needs code review

**Step 4 — Add memory limits per kernel (optional, defense-in-depth):**
```python
# In jupyter_notebook_config.py
import resource
c.KernelManager.pre_exec_fn = lambda: resource.setrlimit(
    resource.RLIMIT_AS, (8 * 1024**3, 8 * 1024**3)  # 8 GB per kernel
)
```

**Expected impact:** RAM usage drops from 32 GB to ~14 GB. Swap clears entirely. This unlocks safe right-sizing to 32 GB RAM.

---

### RECOMMENDATION 2 — Empty Trash and Reclaim 39 GB Disk Space (IMMEDIATE / Quick Win)

```bash
rm -rf /data/.Trash-1000/*
```

This immediately drops the data disk from 86% to approximately 55-60%, eliminating the disk-full risk.

---

### RECOMMENDATION 3 — Implement Scheduled Start/Stop (Estimated Savings: $300-400/month)

**This is the single most impactful optimization.** The CPU, network, and disk data clearly show this is a **batch workload that is idle on many days**. On days like Jan 17, Jan 24, Jan 31, Feb 6, and Feb 7, the instance is doing essentially nothing.

**Option A — Scheduled start/stop with AWS Instance Scheduler:**

Based on the observed pattern, data processing jobs appear to run primarily on weekdays with occasional weekend activity. A conservative schedule:

```
Run: Monday–Friday, 06:00–22:00 UTC (16 hours/day)
Weekend: Off (or on-demand trigger)
```

This would reduce running hours from 730/month to ~352/month — a **52% reduction in compute cost**.

| Schedule | Monthly Hours | Monthly Cost | Savings |
|----------|-------------|-------------|---------|
| Current (24/7) | 730 | $524 | — |
| Weekday 16hr | 352 | $256 | **$268/month** |
| Weekday 12hr | 264 | $192 | **$332/month** |

**Option B — Event-driven / on-demand start:**

If jobs are triggered by Airflow (running on the other instance), configure:
1. The Airflow DAG to start this instance before the task (`allow_dataprocessing_start_stop` policy already exists on the Airflow role)
2. A shutdown script/cron to stop the instance after processing completes
3. This could reduce running time to only the hours jobs are actually executing

**Expected impact:** $268–$400/month saved immediately, with zero performance impact on actual workloads.

---

### RECOMMENDATION 4 — Right-Size the Instance (Estimated Savings: $130-$400/month)

**IMPORTANT: Fix the Jupyter kernel leak (Recommendation 1) BEFORE right-sizing.** Without kernel cleanup, the instance will OOM on anything smaller than 64 GB.

**After kernel cleanup**, the live data shows:
- Actual working memory need: ~14–15 GB (active kernels + VSCode + Grafana + system)
- Peak memory during batch jobs: estimated 20–25 GB (based on the 11.3 GB runaway kernel being a worst case)
- CPU: 30-day average of 1.3% on 16 vCPUs

| Option | Instance Type | vCPUs | RAM | On-Demand $/hr | Monthly (24/7) | Monthly (Weekday 16hr) | Trade-off |
|--------|--------------|-------|-----|-----------------|----------------|----------------------|-----------|
| **Current** | `m7g.4xlarge` | 16 | 64 GB | $0.7276 | $524 | — | Massively oversized |
| **A (Recommended)** | `m7g.2xlarge` | 8 | 32 GB | $0.3638 | $262 | $128 | 32 GB comfortable after kernel fix; burst jobs ~2x slower |
| B (Memory-optimized) | `r7g.xlarge` | 4 | 32 GB | $0.2856 | $206 | $100 | Same 32 GB RAM, fewer CPUs; best if memory-bound |
| C (Conservative) | `m7g.xlarge` | 4 | 16 GB | $0.1819 | $131 | $64 | **Requires strict kernel management** — only 16 GB headroom |
| D (Aggressive) | `r7g.large` | 2 | 16 GB | $0.1428 | $103 | $50 | Minimum viable — needs kernel limits enforced |

**Rationale for Option A (`m7g.2xlarge`):**
- After kernel cleanup, steady-state memory is ~14 GB — fits comfortably in 32 GB with headroom for burst processing
- Current 99% CPU spikes would cause jobs to take ~2x longer (acceptable for batch)
- Daily average CPU would be ~2.6% (still very low)
- **Memory safety net:** 32 GB allows for some kernel accumulation before swap pressure returns, giving time to tune cull settings
- If the team's notebooks are more memory-intensive than CPU-intensive, consider **Option B (`r7g.xlarge`)** which gives the same 32 GB RAM at lower cost but with only 4 vCPUs

**Right-sizing sequence:**
1. **Week 1:** Fix kernel leak, empty trash, monitor memory for 1 week with CloudWatch Agent
2. **Week 2:** Validate that steady-state memory stays under 20 GB after kernel culling
3. **Week 3:** Resize to `m7g.2xlarge` (requires instance stop)
4. **Week 4:** Monitor for 1 week — if comfortable, evaluate further reduction to `m7g.xlarge`

---

### RECOMMENDATION 5 — Purchase a Savings Plan or Reserved Instance (Estimated Savings: 30-40% additional)

For whatever instance size you settle on, apply a commitment discount:

| Commitment Type | Term | Payment | Discount vs On-Demand |
|----------------|------|---------|----------------------|
| Compute Savings Plan | 1-year | No Upfront | ~30% |
| Compute Savings Plan | 1-year | All Upfront | ~36% |
| EC2 Instance Savings Plan | 1-year | All Upfront | ~40% |

**Note:** A Compute Savings Plan is recommended over an EC2 Instance Savings Plan because it remains valid even if you change instance types or move to a different instance family in the future.

---

### RECOMMENDATION 6 — Migrate gp2 Volumes to gp3

Both the data and swap volumes should be migrated from `gp2` to `gp3`:

| Volume | Current (gp2) | After Migration (gp3) | IOPS Improvement |
|--------|--------------|----------------------|------------------|
| Data (100 GB) `/dev/sdf` | 300 IOPS, $10.00/mo | 3,000 IOPS, $8.00/mo | **10x** |
| Swap (16 GB) `/dev/sdg` | 100 IOPS, $1.60/mo | 3,000 IOPS, $1.28/mo | **30x** |
| **Total** | $11.60/mo | $9.28/mo | — |

**Savings:** $2.32/month + dramatically better I/O performance.

**Migration:** gp2 → gp3 can be done online via `ModifyVolume` with no downtime.

---

### RECOMMENDATION 7 — Encrypt the Root EBS Volume

The root volume (`vol-0555a9dbb1b6d649b`) is the only unencrypted volume.

**Steps:**
1. Create an encrypted snapshot of the current root volume
2. Create a new encrypted volume from the snapshot
3. Stop the instance, detach the old root, attach the new encrypted root
4. Enable the **account-level default EBS encryption** setting to prevent future unencrypted volumes

**Note:** EBS encryption has no performance impact on Graviton instances and adds zero additional cost.

---

### RECOMMENDATION 8 — Rename Terraform Policies for Auditability

The three auto-generated policy names are unreadable. Rename them:

| Current Name | Recommended Name |
|-------------|-----------------|
| `terraform-20250124135102474400000001` | `dataprocessing-s3-cyance-tables-backup` |
| `terraform-20250127112819787400000001` | `dataprocessing-s3-visit-backup` |
| `terraform-20250227160323159300000001` | `dataprocessing-secrets-manager-data` |

Also:
- Restrict `secretsmanager:ListSecrets` from `Resource: *` to a condition or specific path
- Convert inline policy `kompass-raw-visits-put-objects` to a managed policy

---

### RECOMMENDATION 9 — Consider Removing Public IP Access (SSM Already Available)

While the security group is reasonably scoped (3 IPs, specific ports), the instance doesn't necessarily need public internet exposure:

1. **Use AWS Systems Manager (SSM) Session Manager** for SSH — eliminates port 22 exposure entirely
2. **If Jupyter access is needed**, use an SSM port-forward or an internal load balancer
3. **If fully private**, remove the Elastic IP to save $3.65/month and eliminate the public attack surface entirely

---

### RECOMMENDATION 10 — Enable Detailed Monitoring

1. **Enable detailed monitoring** (1-minute granularity) — cost: ~$3.50/month
2. **Install CloudWatch Agent** for memory and disk metrics — critical before right-sizing
3. **Create alarms:**
   - CPU > 90% sustained for 30 minutes (job running long)
   - Disk utilization > 80% on data volume
   - StatusCheckFailed (instance health)

---

### RECOMMENDATION 11 — Implement Tagging Strategy

Apply the following tags:

```
Environment = production  (or staging/dev — clarify this)
CostCenter  = datateam
Application = data-processing-pipeline
Schedule    = weekday-business-hours  (or event-driven)
```

The `Schedule` tag is especially important — it enables automated start/stop, which is the single largest savings opportunity for this instance.

---

## 5. Cost Impact Summary

### Scenario A: Right-Size + Schedule (Recommended)

| Item | Current Monthly | Recommended Monthly | Monthly Savings |
|------|----------------|--------------------|-----------------|
| EC2 Instance (m7g.2xlarge, weekday 16hr) | $524 | $128 | **$396** |
| Savings Plan (1-yr, no upfront, 30%) | — | -$38 | **$38** |
| EBS Volumes (gp2 → gp3 migration) | $14.16 | $11.84 | **$2.32** |
| Elastic IP (remove if using SSM) | $3.65 | $0 | **$3.65** |
| Detailed Monitoring | $0 | $3.50 | -$3.50 |
| **TOTAL** | **~$542** | **~$105** | **~$437/month** |

**Projected Annual Savings: ~$5,244**

### Scenario B: Right-Size Only (Conservative, No Schedule Change)

| Item | Current Monthly | Recommended Monthly | Monthly Savings |
|------|----------------|--------------------|-----------------|
| EC2 Instance (m7g.2xlarge, 24/7) | $524 | $262 | **$262** |
| Savings Plan (1-yr, no upfront, 30%) | — | -$79 | **$79** |
| EBS + EIP + Monitoring | $17.81 | $15.34 | **$2.47** |
| **TOTAL** | **~$542** | **~$199** | **~$343/month** |

**Projected Annual Savings: ~$4,116**

---

## 6. Priority Action Plan

| Priority | Action | Effort | Impact |
|----------|--------|--------|--------|
| **1** | **Fix Jupyter kernel leak**: Configure `cull_idle_timeout=3600`, kill 36 stale kernels, investigate 11.3 GB runaway | Low | Frees ~17 GB RAM, clears swap, **prerequisite for right-sizing** |
| **2** | **Empty Trash**: `rm -rf /data/.Trash-1000/*` | Low | Recovers ~39 GB disk, drops usage from 86% to ~55% |
| **3** | **Implement scheduled start/stop**: Add `Schedule` tag, configure Instance Scheduler or Airflow-triggered start/stop | Medium | ~$268-400/month saved; zero impact on actual workloads |
| **4** | **Right-size to `m7g.2xlarge`**: Validate memory for 1 week after kernel fix, then resize | Medium | ~$262/month saved (24/7) or ~$134/month saved (with schedule) |
| **5** | **Migrate gp2 → gp3**: Online volume modification, no downtime | Low | 10-30x IOPS improvement + $2.32/month saved |
| 6 | Purchase 1-year Compute Savings Plan | Low | ~30% additional discount on remaining compute |
| 7 | Encrypt root EBS volume | Medium | Compliance alignment |
| 8 | Rename Terraform IAM policies for auditability | Low | Governance improvement |
| 9 | Evaluate removing public IP (SSM already installed) | Medium | Reduced attack surface, $3.65/month saved |
| 10 | Apply full tagging strategy | Low | Cost allocation visibility |
| 11 | Enable detailed monitoring | Low | Better observability for right-sizing validation |

---

## 7. Comparison with Airflow Instance

| Metric | Airflow (`i-0b1fe107f97ebb179`) | Data Processing (`i-0e55e33c85232af55`) |
|--------|------|------|
| Instance Type | m6i.8xlarge (32 vCPU, 128 GB) | m7g.4xlarge (16 vCPU, 64 GB) |
| Architecture | x86_64 (Intel) | arm64 (Graviton3) |
| Avg CPU (30-day) | 8.6% | **1.3%** |
| Monthly Cost | ~$1,121 | ~$524 |
| Security Groups | 3 SGs, all-protocols open to 17 IPs | 1 SG, port-specific rules to 3 IPs |
| IAM Policies | 11 (overly broad) | 6 (well-scoped) |
| EBS Encrypted | **No** | Partial (root only unencrypted) |
| Savings Plan/RI | None | None |
| Workload Type | Always-on orchestrator | **Batch processing (mostly idle)** |
| Key Opportunity | Right-size | **Schedule + right-size** |

**Combined potential savings across both instances: ~$1,358/month (~$16,296/year)**

---

## 8. Appendix: Key Details

### EBS Volume Details

| Volume ID | Device | Type | Size | IOPS | Encrypted | DeleteOnTermination | Created |
|-----------|--------|------|------|------|-----------|--------------------|---------|
| `vol-0555a9dbb1b6d649b` | `/dev/sda1` (root) | gp3 | 32 GB | 3,000 | **No** | No | 2025-01-07 |
| `vol-0b37346123ae20c29` | `/dev/sdf` (data) | gp2 | 100 GB | 300 | Yes | No | 2024-11-21 |
| `vol-0a4d0644cc2f450e0` | `/dev/sdg` (swap) | gp2 | 16 GB | 100 | Yes | No | 2024-12-03 |

### IAM Policy Permissions Summary

| Policy | Actions | Resources |
|--------|---------|-----------|
| `terraform-20250124*` | S3: Get, Put, List, Delete, Multipart | `expandi-cyance-tables-backup` bucket |
| `terraform-20250127*` | S3: Get, Put, List, Delete, Multipart | `expandi-visit-backup` bucket |
| `terraform-20250227*` | SecretsManager: Get, Describe, List | `data/*` secrets (ListSecrets on `*`) |
| `allow_codeartifact_read` | CodeArtifact: Read-only | `expandi-python` domain/repo |
| `CloudWatchAgentServerPolicy` | CW Agent permissions | AWS-managed |
| `kompass-raw-visits-put-objects` (inline) | S3: PutObject | `kompass-raw-visits` bucket |

### Security Group: `data_processing` (sg-044921bc743d3f1d5)

| Rule | Port | Protocol | Sources |
|------|------|----------|---------|
| SSH | 22 | TCP | `13.95.148.101`, `213.86.211.62` (Office Copernico), `72.146.36.228` (VPN) |
| HTTP | 80 | TCP | Same 3 IPs (Jupyter/Nginx) |
| HTTPS | 443 | TCP | Same 3 IPs (Nginx) |
| Outbound | ALL | ALL | `0.0.0.0/0` |

### Elastic IP

| Attribute | Value |
|-----------|-------|
| Public IP | `52.210.58.98` |
| Allocation ID | `eipalloc-0a9287a01fb107a6c` |
| Associated Instance | `i-0e55e33c85232af55` |

---

*Report generated on 2026-02-11 from live AWS data (CloudWatch, EC2, IAM, Cost Explorer) and in-instance SSH inspection.*
*AWS Account: 212232911689, Region: eu-west-1.*
*CloudWatch data period: 2026-01-12 to 2026-02-11 (30 days).*
*Cost Explorer data period: 2026-01-12 to 2026-02-11 (30 days).*
*In-instance data collected: 2026-02-11 ~14:53 UTC via `ssh DataProcessing`.*
