# FinOps Assessment Report: Airflow EC2 Instance

**Date:** 2026-02-11
**Account:** 212232911689
**Region:** eu-west-1 (Ireland)
**Assessed by:** FinOps Review / Cloud Engineering

---

## 1. Instance Overview

| Attribute             | Value                                       |
|-----------------------|---------------------------------------------|
| **Instance ID**       | `i-0b1fe107f97ebb179`                       |
| **Name Tag**          | `airflow`                                   |
| **Instance Type**     | `m6i.8xlarge` (32 vCPUs, 128 GB RAM)        |
| **State**             | Running (continuously since 2025-11-27)     |
| **Availability Zone** | eu-west-1a                                  |
| **Platform**          | Linux/UNIX                                  |
| **AMI**               | `ami-0bc691261a82b32bc` (Ubuntu, created from 8 GB snapshot) |
| **Key Pair**          | `expandi`                                   |
| **IAM Role**          | `airflow_instance_role` (Owner: datateam)   |
| **Public IP**         | `52.50.227.14` (Elastic IP)                 |
| **Private IP**        | `172.32.24.195`                             |
| **EBS Optimized**     | Yes                                         |
| **Detailed Monitoring** | **Disabled** (basic 5-min only)           |
| **IMDSv2**            | Required (good)                             |

---

## 2. Problems Identified

### PROBLEM 1 — Severely Over-Provisioned Instance (HIGH / Cost)

**Finding:** The instance is an `m6i.8xlarge` with **32 vCPUs and 128 GB RAM**, yet the 30-day CPU utilization data shows:

| Metric           | Value     |
|------------------|-----------|
| **Average CPU**  | **8.6%**  |
| **Peak CPU**     | **47.2%** (single spike on Feb 1; typical peaks are 14-17%) |
| **Lowest Avg**   | 6.5%      |

Over the entire 30-day window, average CPU never exceeded ~12% on any single day. The instance is using roughly **1/10th** of its available compute capacity on a sustained basis.

**Impact:** At on-demand pricing (~$1.536/hr), this instance costs approximately **$1,121/month ($13,450/year)** — the majority of which is wasted on idle capacity.

---

### PROBLEM 2 — No Reserved Instances or Savings Plans (HIGH / Cost)

**Finding:** The instance has been running continuously since at least **2025-08-23** (original creation) and was last restarted on 2025-11-27. There are:
- **Zero** active Reserved Instances in the account
- **No** Savings Plans coverage detected

**Impact:** The entire compute spend is at full on-demand rates. For a workload running 24/7 for over 5 months, this represents a significant missed savings opportunity of **30-60%** depending on commitment type.

**Actual Spend (Last 30 days):**

| Period            | Blended Cost |
|-------------------|-------------|
| Jan 12 – Feb 1   | **$821.76** |
| Feb 1 – Feb 11   | **$410.88** |
| **Projected Monthly** | **~$1,230/month** |

---

### PROBLEM 3 — Public Internet Exposure with Broad Security Group Rules (HIGH / Security)

**Finding:** The instance has a **public Elastic IP** (`52.50.227.14`) and is attached to **3 security groups** with the following concerns:

**SG: `default` (sg-00dba854683c8fe74)**
- Allows **ALL protocols, ALL ports** (`IpProtocol: -1`) inbound from **17 individual IP addresses** spread across multiple countries (Germany, Netherlands, Spain, Italy, etc.)
- This means any IP in the allow-list has full unrestricted access to every port on the instance
- Some descriptions are vague (e.g., `"-"`, `"DEV"`, `"VPN"`) making audit difficult
- Outbound: **All traffic to 0.0.0.0/0** (unrestricted)

**SG: `AccountInsight` (sg-056d9b8277c4b50d1)**
- Allows **ALL protocols, ALL ports** from `172.31.0.0/16` (entire /16 subnet — 65,536 IPs)
- Also allows all traffic from 4 additional individual IPs (with personal name references like "Dragan IP")
- **No outbound rules defined** (defaults to deny-all outbound, but this should be explicitly confirmed)

**SG: `matching-tool-sg` (sg-086ce07052398b4d7)**
- Allows TCP port 8501 from 2 specific IPs (reasonably scoped)
- Outbound: **All traffic to 0.0.0.0/0**

**Impact:** The combination of a public IP + all-protocols-open security groups creates an unnecessarily large attack surface. If any of the 17+ whitelisted IPs are compromised, the attacker has full network access to all services on the instance.

---

### PROBLEM 4 — Unencrypted EBS Volume (MEDIUM / Security & Compliance)

**Finding:** The root EBS volume (`vol-0f115f0bf3649acd9`) is a 200 GB `gp3` volume with:
- **Encryption: Disabled**
- DeleteOnTermination: true (data loss risk if instance is terminated)

| Attribute    | Value     |
|-------------|-----------|
| Volume Type | gp3       |
| Size        | 200 GB    |
| IOPS        | 3,000     |
| Throughput  | 125 MB/s  |
| Encrypted   | **No**    |

**Impact:** Unencrypted volumes do not meet security best practices and may violate compliance requirements (SOC 2, GDPR, ISO 27001). Data at rest is not protected.

---

### PROBLEM 5 — Overly Permissive IAM Role (MEDIUM / Security)

**Finding:** The `airflow_instance_role` has **11 policies attached** (10 managed + 1 inline):

| Policy Name | Concern |
|-------------|---------|
| `CloudWatchFullAccess` | **AWS-managed policy granting full CloudWatch access** — overly broad; should be scoped to specific actions |
| `CloudWatchAgentServerPolicy` | Acceptable for CW agent |
| `IntegrationPolicyEC2toS3LinkedinFlow` | Custom S3 integration — scope not audited |
| `IntegrationPolicyEC2tuS3ExpandiVisitBackup` | Custom S3 integration — typo in name (`tu` vs `to`) |
| `IntegrationPolicyEC2tuS3ExpandiCyanceTablesBackup` | Custom S3 integration — same typo pattern |
| `IntegrationPolicyBucketS3IntentDataPipeline` | Custom S3 integration — scope not audited |
| `allow_dataprocessing_start_stop` | EC2 start/stop permissions |
| `terraform-20250127112819787400000001` | Auto-generated Terraform policy — unclear scope |
| `terraform-20250227160323159300000001` | Auto-generated Terraform policy — unclear scope |
| `AllowS3PutObjectExpandiIntent` (inline) | Inline policy — should be converted to managed |

**Impact:** 11 policies on a single role violates least-privilege principles. Auto-generated Terraform policy names make auditing difficult. `CloudWatchFullAccess` grants permissions far beyond what a CW agent needs.

---

### PROBLEM 6 — Insufficient Tagging (MEDIUM / Governance & Cost Allocation)

**Finding:** The instance has only **1 tag**:

| Tag Key | Tag Value |
|---------|-----------|
| Name    | airflow   |

Missing standard tags:
- `Environment` (prod/staging/dev)
- `CostCenter` or `Project`
- `Team` / `Owner` (the IAM profile has `Owner: datateam` but the instance does not)
- `Application`
- `ManagedBy` (Terraform/Manual)
- `Schedule` (for start/stop automation)

**Impact:** Without proper tagging, cost allocation reports cannot attribute spend correctly, automation (like scheduled start/stop) cannot target the instance, and ownership is unclear for incident response.

---

### PROBLEM 7 — DAGs Folder Bloated with 10,430 Non-Python Files (CRITICAL / Performance & Disk)

**Finding:** The Airflow DAGs folder (`/home/ubuntu/airflow/dags/`) is **128 GB** and contains **10,616 total files**, of which **10,430 are non-Python files** that should never be in a DAGs directory:

| File Type | Count | Notes |
|-----------|-------|-------|
| `.ipynb` (Jupyter notebooks) | **5,137** | Samsung SDR report dumps 107 output notebooks into `dags/samsung_sdr_report/logs/` |
| `.csv` data files | **208** | Raw data stored inside DAGs folder |
| `.pickle` files | **139** | Serialized Python objects |
| `.jar` (Java archives) | **1,428** | Talend JARs in `business_capacity_pipeline/` and `tgtool/` |
| Other non-DAG files | ~3,518 | Miscellaneous data, logs, temp files |

**Worst offender — `intent_data_pipeline_new/`:** This single subdirectory is **112 GB**, with a `upload_temp/` folder containing bulk data files that have accumulated over time.

**Disk is at 82% capacity** (157 GB used of 193 GB) — primarily because of data files stored inside the DAGs folder.

The Airflow scheduler's DagFileProcessorManager **actively attempts to parse these non-Python files**, including JAR files:
```
airflow scheduler - DagFileProcessor .../business_capacity_pipeline/biz/lib/javacsv-2.0.jar
airflow scheduler - DagFileProcessor .../business_capacity_pipeline/em/lib/jackson-core-asl-1.9.15-TALEND.jar
airflow scheduler - DagFileProcessor .../business_capacity_pipeline/em/lib/jackson-core-2.11.4.jar
```

The existing `.airflowignore` only excludes **specific `.py` files** — it does NOT exclude `.jar`, `.ipynb`, `.csv`, `.pickle`, or data directories.

**Impact:** The scheduler wastes CPU cycles and memory attempting to parse thousands of non-DAG files every scan cycle (every 300 seconds). This is a root cause of unnecessary memory and CPU consumption. It also creates a disk-full risk — at 82%, a single large data pipeline run could fill the volume and crash Airflow.

---

### PROBLEM 8 — Runaway ipykernel Process Consuming 4.2 GB RAM and 76% CPU (HIGH / Performance)

**Finding:** A Jupyter ipykernel process spawned by an Airflow task is consuming extreme resources:

```
PID 3807428 — 76.3% CPU, 3.2% MEM (4,283 MB RSS), running for 3+ hours
Command: python -m ipykernel_launcher -f /tmp/tmpwlkgjdfq.json --HistoryManager.hist_file=:memory:
```

| Metric | Value |
|--------|-------|
| RSS Memory | **4,283 MB (4.2 GB)** |
| CPU Usage | **76.3%** (sustained) |
| Runtime | 3 hours 28 minutes (still running) |
| Parent Process | `airflow task runner: jabmo_pipeline jabmo_reporting` |
| Grandparent | `airflow task supervisor` for `jabmo_pipeline` |

This single process is the **largest memory consumer** on the instance — consuming more than the webserver, scheduler, all workers, and PostgreSQL combined. It is spawned by the `jabmo_pipeline` DAG's `jabmo_reporting` task, which appears to execute a Jupyter notebook via `papermill` or a similar notebook executor.

**Impact:** This process alone uses 37% of total instance RSS memory. If multiple such tasks run concurrently, they could exhaust available RAM. The sustained 76% CPU on a single core also contributes to the overall CPU utilization spikes seen in CloudWatch.

---

### PROBLEM 9 — 32 Pre-Spawned LocalExecutor Workers with 7 Stale Executors (MEDIUM / Performance)

**Finding:** The Airflow configuration has `parallelism = 32`, spawning **32 LocalExecutor worker processes** at startup, each consuming ~114 MB RSS:

| Component | Count | Total Memory |
|-----------|-------|-------------|
| LocalExecutor workers | 32 | ~3,648 MB (~3.6 GB) |
| LocalExecutor executors | 7 (some running since Feb 2) | ~818 MB |
| Gunicorn webserver workers | 8 | ~1,109 MB |
| PostgreSQL | multiple | ~566 MB |
| Scheduler | 2 processes | ~310 MB |
| **Subtotal (Airflow infra)** | — | **~6.4 GB** |

Additionally, there are **7 executor processes**, some dating back to Feb 2 (9 days old), which may indicate executor processes are not being cleaned up properly.

There is also **1 zombie (defunct) process**: `[airflow serve-l] <defunct>` (PID 1026339).

**Impact:** 32 pre-spawned workers is matched to the 32 vCPUs but is excessive for the actual workload. After right-sizing, `parallelism` should be reduced proportionally.

---

### PROBLEM 10 — Detailed Monitoring Disabled (LOW / Observability)

**Finding:** CloudWatch detailed monitoring is **disabled**. The instance only has basic 5-minute metric granularity.

**Impact:** With only 5-minute intervals, short CPU/memory spikes can be missed, making it harder to right-size the instance accurately or detect anomalies. For a production Airflow orchestrator, 1-minute granularity is recommended.

---

## 3. In-Instance Resource Summary (Live Data — 2026-02-11)

| Resource | Value | Status |
|----------|-------|--------|
| **Total RAM** | 123 GB | Over-provisioned |
| **Used RAM** | 11.4 GB (9.3%) | Low utilization confirms over-sizing |
| **Page Cache** | 48.5 GB | Linux file cache from scanning 128 GB DAGs folder |
| **Available RAM** | 112 GB | 91% available — massive waste |
| **Disk Used** | 157 GB / 193 GB (82%) | Approaching full |
| **DAGs Folder** | 128 GB (10,616 files) | 112 GB is temp data in one pipeline |
| **Total Processes** | 434 | High count, includes 32 idle workers |
| **Zombie Processes** | 1 | Defunct `airflow serve-l` |
| **Swap** | 0 B (not configured) | No swap safety net |

### Top Memory Consumers

| Process | RSS | CPU | Notes |
|---------|-----|-----|-------|
| ipykernel (jabmo_reporting) | **4,283 MB** | 76.3% | Runaway notebook execution |
| systemd-journald | 215 MB | 0% | System journal |
| Airflow task runner (jabmo) | 184 MB | 0% | Parent of ipykernel |
| Gunicorn workers (x8) | 1,109 MB total | 0% | Webserver |
| Airflow scheduler | 310 MB | 17-19% | DagFileProcessorManager + processors |
| PostgreSQL | 566 MB | 0% | Database |
| LocalExecutor workers (x32) | 3,648 MB | 0% | Mostly idle |

---

## 4. Suggestions & Recommendations

### RECOMMENDATION 1 — Clean Up the DAGs Folder and Fix .airflowignore (IMMEDIATE / Critical)

This is the single most impactful operational fix. The DAGs folder contains **128 GB of data** and **10,430 non-DAG files** that the scheduler is wasting resources trying to parse.

**Step 1 — Update `.airflowignore` immediately:**

Add these patterns to `/home/ubuntu/airflow/dags/.airflowignore`:
```
*.jar
*.ipynb
*.csv
*.pickle
*.zip
*.class
*.log
*.txt
*.json
*.parquet
*.gz
upload_temp
logs
__pycache__
```

**Step 2 — Move bulk data out of the DAGs folder:**

| Directory | Size | Action |
|-----------|------|--------|
| `intent_data_pipeline_new/upload_temp/` | **112 GB** | Move to S3 or a separate data volume. Update pipeline to read/write from S3 instead. |
| `samsung_sdr_report/logs/` (107 notebooks) | ~500 MB | Move output notebooks to S3 or `/home/ubuntu/airflow/output/`. Stop writing into `dags/`. |
| `ip_pipeline/` | 4.3 GB | Audit — move data files to S3 |
| `accountinsight_pipeline/` | 3.6 GB | Audit — move data files to S3 |
| `exads_pipeline/` | 3.5 GB | Audit — move data files to S3 |
| `business_capacity_pipeline/*/lib/*.jar` | ~700 MB | Move JARs to `/home/ubuntu/airflow/lib/` or `/opt/talend/lib/` |

**Step 3 — Reduce `parsing_processes` and scheduler scan interval:**

In `airflow.cfg`:
```ini
# Reduce from 2 to 1 once non-DAG files are excluded
parsing_processes = 2  # Keep at 2, but they'll be much faster after cleanup

# Increase scan interval since DAGs don't change frequently
dag_dir_list_interval = 600  # Increase from 300 to 600 seconds
```

**Expected impact:** Scheduler CPU usage will drop significantly. Disk will drop from 82% to ~25% usage. Page cache bloat (48.5 GB) will clear naturally.

---

### RECOMMENDATION 2 — Fix the jabmo_pipeline Notebook Execution (HIGH / Performance)

The `jabmo_pipeline.jabmo_reporting` task spawns an ipykernel process that consumes **4.2 GB RAM and 76% CPU** for hours.

1. **Add memory and timeout limits** to the task in the DAG definition:
   ```python
   jabmo_reporting = PapermillOperator(
       task_id='jabmo_reporting',
       execution_timeout=timedelta(hours=2),
       # ... existing params
   )
   ```

2. **Investigate the notebook code** — a 4 GB memory footprint and 3+ hour runtime suggests:
   - Large DataFrames loaded entirely into memory (use chunked processing or Dask)
   - Data not being released after processing (add explicit `del df; gc.collect()`)
   - Possible infinite loop or exponential data growth

3. **Consider converting the notebook to a Python script** — notebook execution via ipykernel adds overhead and is harder to monitor/debug in production.

---

### RECOMMENDATION 3 — Reduce LocalExecutor Parallelism (MEDIUM / Resource Efficiency)

Current configuration spawns 32 workers matching the 32 vCPUs, but most sit idle:

```ini
# Current (in airflow.cfg)
parallelism = 32
max_active_tasks_per_dag = 16
max_active_runs_per_dag = 16
```

**After right-sizing to a smaller instance**, reduce proportionally:

```ini
# Recommended (for m6i.2xlarge with 8 vCPUs)
parallelism = 8
max_active_tasks_per_dag = 4
max_active_runs_per_dag = 4
```

Also clean up the 7 stale executor processes and the 1 zombie process by restarting the Airflow scheduler.

---

### RECOMMENDATION 4 — Right-Size the Instance (Estimated Savings: $700-900/month)

Based on the 30-day utilization profile (avg 8.6% CPU, peak 47%):

| Option | Instance Type | vCPUs | RAM | On-Demand $/hr | Monthly Cost | Savings vs Current |
|--------|--------------|-------|-----|-----------------|-------------|-------------------|
| **A (Recommended)** | `m6i.2xlarge` | 8 | 32 GB | $0.384 | ~$280 | **~$840/month (75%)** |
| B (Conservative) | `m6i.4xlarge` | 16 | 64 GB | $0.768 | ~$561 | **~$560/month (50%)** |
| C (ARM Migration) | `m7g.2xlarge` | 8 | 32 GB | $0.326 | ~$238 | **~$883/month (79%)** |

**Rationale for Option A:** At `m6i.2xlarge`, the current average CPU load would be ~34% (healthy headroom), and peak loads of ~47% would still fit comfortably. If Airflow workloads are memory-bound rather than CPU-bound, consider `r6i.2xlarge` (8 vCPUs, 64 GB) at ~$0.504/hr (~$368/month).

**Action:** Install the CloudWatch Agent to collect memory utilization data before finalizing. Validate with a 1-week trial on `m6i.4xlarge` first, then further reduce.

---

### RECOMMENDATION 5 — Purchase a Savings Plan or Reserved Instance (Estimated Savings: 30-40% additional)

For a workload running 24/7 continuously:

| Commitment Type | Term | Payment | Discount vs On-Demand |
|----------------|------|---------|----------------------|
| Compute Savings Plan | 1-year | No Upfront | ~30% |
| Compute Savings Plan | 1-year | All Upfront | ~36% |
| EC2 Instance Savings Plan | 1-year | All Upfront | ~40% |
| Reserved Instance (Standard) | 1-year | All Upfront | ~40% |

**Combined with right-sizing (Option A + 1-year Savings Plan):**
- Current cost: ~$1,230/month
- After right-sizing to `m6i.2xlarge`: ~$280/month
- After 1-year Savings Plan (30% off): **~$196/month**
- **Total savings: ~$1,034/month (~$12,400/year)**

---

### RECOMMENDATION 6 — Harden Security Group Rules

1. **Replace all-protocol rules with port-specific rules:**
   - Identify the actual ports Airflow needs (typically: 8080 for webserver, 5555 for Flower, 5432 for Postgres, 22 for SSH)
   - Replace `IpProtocol: -1` rules with specific TCP port rules

2. **Consolidate and clean up IP allowlists:**
   - Audit all 17+ individual IPs in the `default` SG — remove stale entries
   - Replace individual IPs with a VPN/bastion host approach
   - Remove vague descriptions like `"-"` and document each entry properly

3. **Remove the `default` VPC security group** from the instance — create a dedicated `airflow-sg` with least-privilege rules

4. **Consider removing the public IP** entirely and accessing via VPN, SSM Session Manager, or a bastion host

---

### RECOMMENDATION 7 — Enable EBS Encryption

1. Create an encrypted snapshot of the current volume
2. Create a new encrypted volume from the snapshot
3. Swap the volumes (requires instance stop)
4. Enable the **account-level default EBS encryption** setting to prevent future unencrypted volumes

**Note:** EBS encryption has no performance impact on `m6i` instances and adds zero additional cost.

---

### RECOMMENDATION 8 — Tighten IAM Permissions

1. **Replace `CloudWatchFullAccess`** with `CloudWatchAgentServerPolicy` only (already attached — just remove the full access one)
2. **Audit Terraform-generated policies** (`terraform-2025*`) — review their actual permissions and rename for clarity
3. **Convert inline policy** (`AllowS3PutObjectExpandiIntent`) to a managed policy for consistency
4. **Review all S3 integration policies** — ensure they follow least-privilege (specific bucket ARNs, specific actions only)
5. **Fix naming inconsistencies** (e.g., `EC2tuS3` should be `EC2toS3`)

---

### RECOMMENDATION 9 — Implement Tagging Strategy

Apply the following tags immediately:

```
Environment = production
CostCenter  = datateam
Application = airflow
ManagedBy   = terraform
Owner       = datateam
Schedule    = always-on   (or define start/stop windows if applicable)
```

Enforce tagging via:
- AWS Organizations SCP (deny instance launch without required tags)
- Terraform `default_tags` block

---

### RECOMMENDATION 10 — Enable Detailed Monitoring & Alarms

1. **Enable detailed monitoring** (1-minute granularity) — cost: ~$3.50/month
2. **Install CloudWatch Agent** for memory and disk metrics
3. **Create alarms:**
   - CPU > 80% sustained for 15 minutes (scale-up alert)
   - CPU < 10% sustained for 24 hours (right-sizing alert)
   - StatusCheckFailed (instance health)
   - Disk utilization > 80%

---

## 5. Cost Impact Summary

| Item | Current Monthly | Recommended Monthly | Monthly Savings |
|------|----------------|--------------------|-----------------|
| EC2 Instance (right-size to m6i.2xlarge) | $1,121 | $280 | **$841** |
| Savings Plan (1-yr, no upfront, 30%) | — | -$84 | **$84** |
| EBS Volume (200 GB gp3, no change) | $18.40 | $18.40 | $0 |
| Detailed Monitoring | $0 | $3.50 | -$3.50 |
| Elastic IP (in use) | $3.65 | $3.65 | $0 |
| **TOTAL** | **~$1,143** | **~$222** | **~$921/month** |

**Projected Annual Savings: ~$11,052**

---

## 6. Priority Action Plan

| Priority | Action | Effort | Impact |
|----------|--------|--------|--------|
| **1** | **Clean DAGs folder**: update `.airflowignore`, move 112 GB of temp data to S3 | Medium | Scheduler performance restored, disk freed from 82% to ~25% |
| **2** | **Fix jabmo_pipeline notebook**: add timeouts, investigate 4.2 GB memory leak | Medium | Eliminates largest memory/CPU consumer |
| **3** | **Right-size to `m6i.4xlarge`** (interim), then `m6i.2xlarge` after validation | Medium | ~$560-841/month saved |
| 4 | Reduce `parallelism` from 32 to 8, restart scheduler to clear stale executors/zombies | Low | ~3.6 GB memory freed from idle workers |
| 5 | Purchase 1-year Compute Savings Plan | Low | ~30% additional savings |
| 6 | Restrict SG rules to specific ports, remove `default` SG | Medium | Reduced attack surface |
| 7 | Encrypt EBS volume | Medium | Compliance alignment |
| 8 | Apply tagging strategy | Low | Cost allocation visibility |
| 9 | Remove `CloudWatchFullAccess`, audit IAM policies | Low | Least-privilege compliance |
| 10 | Enable detailed monitoring + CloudWatch Agent | Low | Better observability |

---

## 7. Appendix: Key Files and Paths

| Item | Path / Value |
|------|-------------|
| Airflow Config | `/home/ubuntu/airflow/airflow.cfg` |
| DAGs Folder | `/home/ubuntu/airflow/dags/` (128 GB, 10,616 files) |
| .airflowignore | `/home/ubuntu/airflow/dags/.airflowignore` |
| Largest Data Dir | `/home/ubuntu/airflow/dags/intent_data_pipeline_new/upload_temp/` (112 GB) |
| Jupyter Notebooks | 5,137 `.ipynb` files scattered across DAGs |
| Java Archives | 1,428 `.jar` files in `business_capacity_pipeline/` and `tgtool/` |
| Airflow Python Env | `/home/ubuntu/.pyenv/versions/3.9.18/envs/airflow233/` |
| SSH Access | `ssh Airflow` (key: `~/.ssh/aws-airflow.pem`) |

---

*Report generated on 2026-02-11 from live AWS data and in-instance inspection.*
*AWS Account: 212232911689, Region: eu-west-1.*
*CloudWatch data period: 2026-01-12 to 2026-02-11 (30 days).*
*In-instance data collected: 2026-02-11 ~14:30 UTC.*
