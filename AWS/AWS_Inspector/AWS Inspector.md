# AWS Inspector 

---

## 1. What is Amazon Inspector?

Amazon Inspector is AWS's fully managed **continuous vulnerability management** service.

In simple words:

> Inspector looks at **what software is installed** on your workloads, compares it with **lists of known security bugs (CVEs)**, checks **whether the workload is reachable from the internet**, and tells you **what to fix first**.

It finds:

| Problem type | Example |
|---|---|
| OS package vulnerabilities | Old `openssl` on Ubuntu with a known CVE |
| Application library vulnerabilities | Vulnerable `log4j` JAR, old `requests` Python package |
| Container image vulnerabilities | Vulnerable base image layer in an ECR image |
| Lambda dependency vulnerabilities | Old npm package inside a function's zip or layer |
| Code vulnerabilities (Lambda / Code Security) | SQL injection, hardcoded secrets in source code |
| Network reachability issues | EC2 port open to the internet through SG + IGW path |
| OS hardening gaps (CIS scans) | SSH root login allowed, weak password policy |

### The "continuous" part

Old-style scanners run on a schedule. Inspector **rescans automatically** when:

- A **new CVE** relevant to your software is published
- **New software** is installed on an instance
- A **new image** is pushed to ECR
- A **Lambda function** is created or its code/layer is updated
- A **new resource** is launched

You don't schedule vulnerability scans. You turn Inspector on and it keeps watching.

---

## 2. Why Use Amazon Inspector?

| Benefit | What it means in practice |
|---|---|
| Continuous scanning | No "scan Sunday, exposed all week" gap |
| Auto-discovery | New EC2/ECR/Lambda resources are picked up automatically |
| Risk-based priority | Inspector score adjusts the raw CVSS using your environment (e.g. internet exposure) |
| Org-wide view | One delegated admin account sees every member account |
| Native AWS integration | Security Hub, EventBridge, Systems Manager, Organizations |
| Compliance evidence | Supports PCI-DSS, HIPAA, ISO 27001 style vulnerability-management controls |
| SBOM export | Get a software bill of materials for audits |
| Low effort | No scanner servers to run or patch |

---

## 3. Inspector Classic vs Modern Inspector

| Area | Inspector Classic (legacy, retired) | Modern Amazon Inspector (Inspector2) |
|---|---|---|
| Agent | Dedicated Inspector Agent on every EC2 | No Inspector Agent; uses SSM Agent, or no agent at all (agentless snapshots) |
| Scanning | Manual "assessment runs" | Continuous, event-driven |
| Coverage | EC2 only | EC2, ECR images, Lambda, Code Security, CIS scans |
| Network checks | Network reachability rule package | Network reachability findings every 12 hours |
| Multi-account | Limited | AWS Organizations + delegated admin |
| Prioritisation | CVSS only | Inspector score (CVSS adjusted to context) |

```
Classic:  EC2 → Inspector Agent → Manual Assessment Run → Report
Modern:   EC2 → SSM Agent (or EBS snapshot) → Inspector → Continuous Findings
```

---

## 4. Architecture

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/512d6577-f43a-4166-81d4-04467e4e66f6" />

### How data flows

```
               ┌─────────────────────────────┐
               │  CVE Intelligence            │
               │  (NVD, vendor advisories,    │
               │   AWS threat intel)          │
               └──────────────┬──────────────┘
                              │
 ┌──────────────┐   ┌─────────▼─────────┐   ┌──────────────────┐
 │ EC2          │──►│                   │──►│ Security Hub     │
 │ (SSM / EBS   │   │  Amazon Inspector │   ├──────────────────┤
 │  snapshot)   │   │                   │──►│ EventBridge      │──► SSM Patch Manager
 ├──────────────┤   │  1. Discover      │   ├──────────────────┤    Lambda / SNS / Jira
 │ ECR images   │──►│  2. Inventory     │   │ Inspector console│
 ├──────────────┤   │  3. Match CVEs    │   │ (dashboard,      │
 │ Lambda       │──►│  4. Score risk    │   │  SBOM, reports)  │
 └──────────────┘   │  5. Create finding│   └──────────────────┘
                    └───────────────────┘
                              ▲
                 Rescan on: new CVE / change / new resource
```

### Step by step

1. Inspector keeps an updated CVE database from NVD, OS vendor advisories (Ubuntu, Red Hat, Amazon Linux, etc.) and AWS threat intelligence.
2. It discovers EC2 instances, ECR images and Lambda functions in every Region where it's enabled.
3. It builds a **software inventory** for each resource:
   - EC2 → SSM inventory (agent-based) or EBS snapshot read (agentless)
   - ECR → image layers are unpacked and analysed
   - Lambda → deployment package and layers are analysed
4. It compares installed versions against vulnerable version ranges.
5. It adds context (internet reachable? exploit public?) and calculates the **Inspector score**.
6. It creates/updates findings and sends them to Security Hub and EventBridge.
7. Once you patch, the next scan sees the fixed version and the finding moves to **Closed**.

---

## 5. Scan Types at a Glance

| Scan type | Target | What it finds | How it collects data |
|---|---|---|---|
| EC2 scanning | EC2 instances | OS + app package CVEs, network reachability | SSM Agent (agent-based) or EBS snapshots (agentless) |
| ECR enhanced scanning | Container images in ECR | OS + language package CVEs | Image layer analysis, no agent |
| Lambda standard scanning | Lambda functions + layers | Vulnerable third-party packages | Package analysis, no agent |
| Lambda code scanning | Lambda function code | Code flaws (injection, secrets, weak crypto) | Static code analysis, no agent |
| Code Security | Source repositories | SAST, SCA (dependencies), IaC issues | Repo integration (GitHub/GitLab) |
| CIS scans | EC2 OS | CIS benchmark hardening failures | SSM plugin |

Each scan type is turned on **separately per Region**. Turning on "EC2" does not turn on "ECR".

---

## 6. EC2 Scanning — Deep Dive

### 6.1 Three scan modes

| Mode | Which instances | How |
|---|---|---|
| **Agent-based** | SSM managed instances | SSM inventory + Inspector SSM plugin, continuous |
| **Agentless** | Instances *not* managed by SSM | Inspector takes EBS snapshots, reads them, deletes them |
| **Hybrid** (default for new accounts) | Both | Agent-based where SSM works, agentless for the rest |

#### How Inspector decides which mode to use (hybrid)

```
New EC2 instance found
        │
        ▼
Is it SSM managed?  (SSM Agent running + IAM role + network to SSM)
        │
   ┌────┴────┐
  Yes        No
   │          │
   ▼          ▼
Agent-based   Is it eligible for agentless?
scanning      (supported OS, EBS-backed, ext3/ext4/xfs,
(continuous)   < 8 volumes, ≤ 1,200 GB)
                 │
            ┌────┴────┐
           Yes        No
            │          │
            ▼          ▼
     Agentless     Not scanned
     (every 24h)   (shows Unmanaged / Unsupported in coverage)
```

If an instance later becomes SSM managed, Inspector moves it to agent-based scanning automatically. If SSM stops reporting and the inventory goes stale, the instance becomes eligible for agentless scanning again.

### 6.2 Agent-based scanning — how it works internally

When you enable EC2 scanning, Inspector creates **SSM associations** in your account. Their names end with `-do-not-delete`:

| SSM resource | Purpose |
|---|---|
| `InspectorInventoryCollection-do-not-delete` | State Manager association that collects software inventory |
| `InspectorResourceDataSync-do-not-delete` | Sends inventory to an Inspector-owned S3 bucket |
| `InspectorVmScannerDistributor-do-not-delete` | Installs/updates the VM Scanner (Enhanced EC2 Scanning) |
| `InspectorDistributor-do-not-delete` | Installs the Inspector SSM plugin on Windows |
| `InvokeInspectorSsmPlugin-do-not-delete` | Runs Windows scans |
| `InspectorLinuxDistributor-do-not-delete` | Installs the SSM plugin on Linux for deep inspection |
| `InvokeInspectorLinuxSsmPlugin-do-not-delete` | Runs Linux deep inspection scans |

If someone deletes these, Inspector recreates them at the next scan interval. **Don't delete them during clean-up work.**

**When agent-based scans run:**
- When the instance launches
- When new software is installed (Linux and macOS)
- When a new relevant CVE is added (Linux and macOS)
- SSM inventory is re-evaluated every 30 minutes by default

**Requirements for an instance to be "managed":**
1. SSM Agent installed and running
2. An instance profile (IAM role) with **`AmazonSSMManagedInstanceCore`** attached — or SSM **Default Host Management Configuration** turned on
3. Network path to SSM: internet/NAT, or VPC endpoints for private subnets

### 6.3 Enhanced EC2 Scanning (VM Scanner)

An upgraded agent-based engine installed through SSM. AWS recommends it because it gives more consistent results across operating systems and avoids query timeouts on Windows.

**Enable:** Inspector console → **Settings → Scan settings → Start upgrade**.

**VPC endpoints needed for private instances:**
- `com.amazonaws.<region>.inspector2-telemetry` (not available in every Region)
- `com.amazonaws.<region>.s3`
- `com.amazonaws.<region>.ssm`
- `com.amazonaws.<region>.ssmmessages`

### 6.4 Deep inspection (application packages)

Standard OS scanning only checks packages from the OS package manager (`rpm`, `dpkg`). **Deep inspection** also looks inside application folders for language packages.

| Item | Detail |
|---|---|
| OS | **Linux only** (Windows and macOS = OS packages only) |
| Not supported | Bottlerocket |
| Languages (SSM plugin) | Java (`.jar`, `.war`, `.ear`, `.par`), JavaScript, Python |
| Paths | Default paths + up to custom paths you add |
| Agentless difference | Agentless scans check **all** paths, so the same instance can show different findings in agent vs agentless mode |

**Add custom paths:** Inspector console → **General settings → EC2 scanning settings → Deep inspection → Edit**, add paths such as `/opt/app/lib`.

### 6.5 Agentless scanning — how it works internally

```
1. Inspector finds an unmanaged instance (no SSM inventory)
2. Creates snapshots of all attached EBS volumes
   (tagged InspectorScan = <scan-id>)
3. Reads the snapshots using EBS direct APIs
4. Extracts installed software list
5. Deletes the snapshots
6. Generates findings
```

**Eligibility:**
- Supported OS (macOS is **not** supported agentless)
- Instance status is `Unmanaged EC2 instance`, `Stale inventory`, or `No inventory`
- EBS-backed, file system `ext3`, `ext4` or `xfs`
- **Fewer than 8 volumes** and **combined size ≤ 1,200 GB**

**Frequency:** every 24 hours. Newly eligible instances are detected hourly.

**Things to watch in production:**
- Encrypted volumes with a **customer-managed KMS key** — the key policy must allow Inspector's service-linked role to use it, or the scan fails.
- LVM volumes are not readable → instance shows unsupported.
- Snapshots appear briefly in the account; don't build alerting that panics on `InspectorScan` snapshots.

### 6.6 Network reachability scanning

Inspector analyses Security Groups, NACLs, route tables, Internet Gateways, ELBs and ENIs to find **open network paths** to your instances.

- Runs **every 12 hours**
- Produces separate **Network Reachability** findings (e.g. "Port 22 reachable from internet")
- Also feeds into the Inspector score of package findings (internet-exposed = higher priority)

> **Correction to the basic guide:** Inspector does produce network-reachability findings. It doesn't scan VPC configuration as a full compliance check (that's AWS Config / Security Hub), but open-port exposure to EC2 *is* reported.

### 6.7 Excluding EC2 instances

| Method | How |
|---|---|
| Instance tag | Add tag key **`InspectorEc2Exclusion`** (case-insensitive, value optional) |
| Agentless scans | Tag the **KMS key** that encrypts the volume with `InspectorEc2Exclusion` |

Excluded instances get **no findings and no charge**. Note: the SSM plugin may still run unless **instance metadata tag access (IMDS tags)** is allowed on the instance.

---

## 7. ECR Container Image Scanning — Deep Dive

### 7.0 How it works

1. A developer pushes an image to ECR.
2. ECR tells Inspector that a new image exists.
3. Inspector unpacks the image **layer by layer** (a container image is a stack of file system layers).
4. In each layer it reads the OS package database (e.g. `/var/lib/dpkg/status`, the rpm database, Alpine `apk` database) and language files (`package-lock.json`, `requirements.txt`, `.jar` files, `go.sum`, etc.).
5. It builds the software list and checks it against CVEs.
6. In continuous mode, it **keeps the software list**. When a new CVE is published, it compares the new CVE with the stored list. The image is not pulled again, so nothing has to be pushed again.

### 7.1 Basic vs Enhanced scanning

ECR has two scanning options. Inspector powers **Enhanced** scanning.

| Feature | Basic scanning (ECR native) | Enhanced scanning (Inspector) |
|---|---|---|
| OS packages | ✅ | ✅ |
| Programming language packages | ❌ | ✅ |
| Continuous rescan on new CVE | ❌ | ✅ |
| Findings in Security Hub via Inspector | ❌ | ✅ |
| Cost | Free | Billed by Inspector |
| Configured in | ECR console | Inspector console (or ECR → Private registry → Scanning) |

### 7.2 Scan frequency options

| Option | Behaviour |
|---|---|
| **Scan on push** | Image scanned **only once**, when pushed |
| **Continuous scanning** | Scanned on push, then rescanned whenever a relevant new CVE appears |

### 7.3 What triggers a scan

- New image pushed
- New CVE relevant to the image (continuous mode only)
- Image restored from `ARCHIVED` to `ACTIVE`

### 7.4 How long images are monitored

Continuous scanning does not watch every image forever. It monitors images that were **pushed** within the push-date duration, **used** (last in-use date) within the window, or **scanned** within the rescan duration. Defaults depend on when you activated ECR scanning:

| Activated | Push date duration | Rescan duration | Rescan based on |
|---|---|---|---|
| On/after 15 Oct 2026 | 7 days | 7 days | Last in-use date |
| 16 May 2024 – 14 Oct 2026 | 14 days | 14 days | Last in-use date |
| Before 16 May 2024 | 90 days | 90 days | Last pull date |

**Change it:** Inspector console → **General settings → ECR scanning settings → Edit** (choose push date and rescan duration).

> **Why this matters:** An old image that is still running in EKS but hasn't been pulled/used recently can drop out of monitoring. Pick durations that cover your longest-running images.

### 7.5 Initial scan on activation

When you first enable ECR scanning, Inspector scans images **pushed in the last 7 days** with status `ACTIVE`. Older images aren't scanned until they're pushed again or fall inside the monitoring window.

### 7.6 Running-container mapping

Inspector can show which ECS tasks / EKS pods are running a vulnerable image.
- Needs `AWSReadOnlyAccess` and `AWSInspector2ReadOnlyAccess`
- Mapping can take **up to 36 hours** for new images/accounts, then refreshes every 24 hours

### 7.7 ECR limits & gotchas

- **Archived images** are not scanned. When an image is archived, its findings close and are deleted after 3 days.
- Media type `application/vnd.docker.distribution.manifest.list.v2+json` (Docker manifest list) is **not supported**.
- A **registry policy** that denies `ecr:*` or `PutRegistryScanningConfiguration` breaks enabling/disabling scans.
- Basic-scan settings can only be changed from ECR, not Inspector.

---

## 8. Lambda Scanning — Deep Dive

### 8.1 Two Lambda scan types

| Type | What it checks | Example finding |
|---|---|---|
| **Lambda standard scanning** | Third-party dependencies in the function package and layers | `lodash` version with prototype-pollution CVE |
| **Lambda code scanning** | Your own function code (static analysis) | Hardcoded AWS key, SQL injection, log injection |

Code scanning needs standard scanning turned on.

### 8.2 How standard scanning works

1. A function is created or its code/layers change.
2. Inspector reads the deployment package (zip or container image) and every attached layer.
3. It finds dependency files for the runtime (e.g. `package.json`/`node_modules` for Node.js, `site-packages` for Python, `.jar` for Java).
4. It checks those library versions against CVEs. The function is **never invoked**, so scanning has no effect on the running app.

### 8.3 How code scanning works

1. Inspector takes the function's own source code (not the libraries).
2. It runs static analysis using code-security rules (no code is executed).
3. It looks for patterns such as user input going straight into a SQL query, hardcoded keys, or weak encryption.
4. Findings show the file and line number with a suggested fix.

### 8.4 When Lambda scans run

- When a function is created or its code/layer is updated
- When a new relevant CVE is published (standard scanning)
- Functions are monitored while they're active (recently invoked or updated); stale functions that haven't been invoked or updated for a long period (90 days per AWS docs) drop out of monitoring

### 8.5 Excluding a Lambda function

Add a tag to the function:

| Tag key | Tag value | Effect |
|---|---|---|
| `InspectorExclusion` | `LambdaStandardScanning` | Skip standard scanning |
| `InspectorCodeExclusion` | `LambdaCodeScanning` | Skip code scanning |

> Verify the exact tag keys in the "Excluding functions from Lambda scans" doc page before relying on them in production.

### 8.6 Supported runtimes — see [Section 11.4](#114-lambda-runtimes)

---

## 9. Inspector Code Security (Shift-Left)

Scans source code **before** deployment by connecting to your source code provider (GitHub, GitLab).

**How it works:**

1. You connect GitHub or GitLab to Inspector.
2. On a push, pull request or schedule, Inspector reads the repository.
3. It runs the three checks listed in the table below.
4. Results go back to the pull request and to the Inspector console, **before** anything is deployed.

| Scan | Detects |
|---|---|
| SAST (static application security testing) | Code flaws in your own code |
| SCA (software composition analysis) | Vulnerable open-source dependencies |
| IaC scanning | Misconfigurations in infrastructure-as-code templates |

**Console:** Inspector → **Code Security** → connect a source code provider → choose repositories → choose scan configuration (on push / scheduled / on pull request).

Value: catches vulnerabilities at pull-request time, so fewer bad images reach ECR at all.

---

## 10. CIS Benchmark Scans (EC2)

Separate from CVE scanning. Checks the **OS configuration** against **CIS Benchmarks** (hardening standards).

**How it works:**

1. You create a scan configuration that targets instances by tag key-value and runs once, or daily / weekly / monthly.
2. At the scheduled time, Inspector uses SSM to run its plugin on each matching instance.
3. The plugin checks OS settings (SSH config, password policy, file permissions, audit logging) against CIS benchmark rules.
4. Each check is marked Passed, Failed or Skipped per instance. There's no CVE matching here; it's a configuration check.

| Item | Detail |
|---|---|
| Levels | **Level 1** — basic hardening, little impact. **Level 2** — stricter, for high-security / regulated workloads (includes Level 1) |
| Architecture | Designed for **x86_64**; some checks may skip on ARM (Graviton) |

**Requirements per instance:**
- Supported OS + SSM managed
- Instance profile with **`AmazonSSMManagedInstanceCore`** and **`AmazonInspector2ManagedCisPolicy`**
- Private subnets: VPC endpoints for `inspector2`, `s3`, `ssm`, `ssmmessages`
- Deep inspection **not** required

**Console steps:**
1. Inspector console → **CIS scans** → **Create scan**
2. Enter a name, choose **Level 1** or **Level 2**
3. Choose target OS platform
4. Add **target tags** (e.g. `Environment = Prod`)
5. Choose **one-time** or **recurring** schedule
6. (Org admin) choose target accounts
7. **Create** → after the run, open the scan to see per-check and per-instance results; download the report if needed

---

## 11. Supported vs Unsupported — OS, Images, Runtimes

> Source: AWS "Operating systems and programming languages supported by Amazon Inspector" page, checked 5 Dec 2026.

### 11.1 EC2 — supported operating systems

| OS | Versions | Agent-based | Agentless |
|---|---|---|---|
| AlmaLinux | 8, 9, 10 | ✅ | ✅ |
| Amazon Linux 2023 | AL2023 | ✅ | ✅ |
| Bottlerocket | 1.7.0+ | ✅ (no deep inspection) | ✅ |
| Debian | 12 Bookworm, 13 Trixie | ✅ | ✅ |
| Fedora | 43, 44 | ✅ | ✅ |
| Oracle Linux | 8, 9, 10 | ✅ | ✅ |
| RHEL | 8, 9, 10 | ✅ | ✅ |
| Rocky Linux | 8, 9, 10 | ✅ | ✅ |
| SLES | 15.7, 16.0 | ✅ | ✅ |
| Ubuntu | 18.04, 20.04, 22.04, 24.04, 26.04 | ✅ | ✅ |
| Windows Server | 2016, 2019, 2022, 2025 | ✅ | ✅ |
| macOS | 10.14 – 15, 26 (Tahoe) | ✅ | ❌ |

**Ubuntu note:** a reboot is needed before an upgraded kernel/package shows as fixed in active findings.

### 11.2 EC2 — discontinued OS (end-of-life)

Inspector **still scans** these, but raises a **CRITICAL finding** telling you to migrate. Findings stop **12 months after** the end date.

| OS | Discontinued versions (end date) |
|---|---|
| **Amazon Linux 2** | **30 Jun 2026** ⚠️ — very common in older fleets |
| Amazon Linux 1 (2012) | 31 Dec 2021 |
| CentOS | 7 (30 Jun 2024), 8 (31 Dec 2021) |
| Debian | 8, 9, 10, **11 Bullseye (31 Aug 2026)** |
| RHEL | 6 (30 Jun 2020), 7 (30 Jun 2024) |
| Oracle Linux | 6 (1 Mar 2021), 7 (31 Dec 2024) |
| Ubuntu | 12.04, 14.04, **16.04 (1 Apr 2026)**, all interim releases up to 25.10 |
| SLES | 12.x, 15 – 15.6 (15.6 ended 31 Dec 2025) |
| Fedora | 33 – 42 |
| OpenSUSE Leap | 15.2 – 15.6 |
| Photon OS | 2, 3 |
| Windows Server | 2012, 2012 R2 (10 Oct 2023) |
| MinimOS | 22 Oct 2026 |

> **Practical impact:** If a client still runs Amazon Linux 2, CentOS 7 or Ubuntu 16.04, expect a CRITICAL "OS end of life" finding on every such instance, and expect CVE findings for that OS to stop after 12 months — which means *silence later is not safety*.

### 11.3 ECR — supported container base OS

| Base OS | Versions | Basic | Enhanced (Inspector) |
|---|---|---|---|
| AlmaLinux | 8, 9, 10 | ✅ | ✅ |
| Alpine Linux | 3.22, 3.23, 3.24 | ✅ | ✅ |
| Amazon Linux 2023 | — | ✅ | ✅ |
| Azure Linux | 3 | ✅ | ✅ |
| BusyBox | — | ✅ | ✅ |
| Debian | 12, 13 | ✅ | ✅ |
| Fedora | 43, 44 | ✅ | ✅ |
| Fedora | 45 | ✅ | ❌ |
| Oracle Linux | 8, 9, 10 | ✅ | ✅ |
| Photon OS | 4, 5 | ✅ | ✅ |
| RHEL | 8, 9, 10 | ✅ | ✅ |
| Rocky Linux | 8, 9, 10 | ✅ | ✅ |
| SLES | 15.7, 16.0 | ✅ | ✅ |
| Ubuntu | 18.04 – 26.04 LTS | ✅ | ✅ |
| Windows Server | 2019, 2022, 2025 | ✅ | ❌ |

**Hardened / minimal images:**

| Image family | Basic | Enhanced |
|---|---|---|
| Chainguard | ✅ | ✅ |
| Wolfi | ✅ | ✅ |
| Echo 2 | ✅ | ✅ |
| CleanStart | ✅ | ❌ |
| Hummingbird OS | ✅ | ❌ |

**Not covered in ECR:**
- Alpine 3.21 and older (discontinued), Debian 11 and older, CentOS
- Windows container images under enhanced scanning
- Docker manifest list media type
- Distroless images with no package database may show few or no OS findings — Inspector can only report what it can identify

**ECR language support:** C#, Go, Go toolchain, Java (+ JDK), JavaScript, PHP, Python, Ruby, Rust.

### 11.4 Lambda runtimes

| Language | Standard scanning (dependencies) | Code scanning (your code) |
|---|---|---|
| Python | 3.7 – 3.14 | 3.7 – 3.14 |
| Node.js | 12.x, 14.x, 16.x, 18.x, 20.x, 22.x, 24.x | 12.x – 22.x (**not 24.x**) |
| Java | 8, 8.al2, 11, 17, 21, 25 | 8, 8.al2, 11, 17, 21, 25 |
| .NET | 6, 8, 10 | 6, 8 (**not 10**) |
| Ruby | 2.7, 3.2, 3.3 | 2.7, 3.2, 3.3 |
| Go | go1.x | ❌ |
| Custom runtime | `provided.al2`, `provided.al2023` | ❌ |

**Unsupported Lambda runtimes** (show as *unsupported* in coverage, no findings):
- `nodejs26`
- `ruby3.4`, `ruby4.0`
- **Any PHP runtime**
- Code scanning: `nodejs24.x`, `.NET 10`, Go, custom runtimes

> **Watch-out:** Newer runtimes often land in Lambda before Inspector supports them. A team upgrading to the newest runtime can silently lose coverage. Check the Lambda coverage tab after every runtime upgrade.

### 11.5 Programming language coverage by scan method

| Scan method | Languages |
|---|---|
| EC2 agentless / VM Scanner | C#, Go, Java, JavaScript, PHP, Python, Ruby, Rust |
| EC2 SSM plugin deep inspection (Linux) | Java (`.jar/.war/.ear/.par`), JavaScript, Python |
| ECR | C#, Go, Go toolchain, Java, Java JDK, JavaScript, PHP, Python, Ruby, Rust |
| Lambda | Go, Java, .NET, Node.js, Python, Ruby (by runtime) |

### 11.6 Other limitations

- **Toolchain vulnerabilities** (e.g. bugs in the Go or Rust compiler itself) are not scanned as a rule.
- Linux OS detection covers packages from the **default `rpm`/`dpkg` repositories**. Software installed by `make install`, copied binaries, or unpacked tarballs may not be detected.
- **Machine image (AMI) scanning** supports the same OS list as EC2 except macOS; file systems must be `ext3`, `ext4`, `ntfs` or `xfs`. LVM → `UNSUPPORTED_OS`.
- **CIS checks** target x86_64; ARM may skip checks.

---

## 12. What Inspector Does NOT Scan

| Service | Scanned? | Use instead |
|---|---|---|
| Amazon S3 | ❌ | Macie (sensitive data), Config / Security Hub (public access) |
| RDS / Aurora | ❌ | AWS manages engine patching; RDS recommendations + Config rules |
| DynamoDB, Redshift, ElastiCache | ❌ | Config rules, Security Hub controls |
| IAM | ❌ | IAM Access Analyzer |
| VPC config (as compliance) | ❌ (only reachability to EC2) | Config, Network Access Analyzer |
| WAF, Shield, CloudFront, API Gateway, Route 53 | ❌ | Security Hub controls, Firewall Manager |
| EFS, FSx | ❌ | Config, Macie (where applicable) |
| EKS / ECS control plane | ❌ | AWS-managed; GuardDuty EKS protection, Security Hub |
| EKS worker nodes | ✅ as **EC2** instances | Scanned as normal EC2 |
| Fargate tasks | ❌ directly | Scan the ECR **image** they run |
| Malware / runtime threats | ❌ | GuardDuty (incl. Malware Protection) |
| Penetration testing | ❌ | Third-party / manual pentest |

---

## 13. Agent-Based vs Agentless — The Corrected View

### Analogy

- **Agent-based** = a guard inside the building: sees everything live, but you must hire one per building.
- **Agentless** = photographing the building once a day and studying the photo: no guard needed, but you only see what was there when the photo was taken.

### How it maps to Inspector

| | Agent-based (SSM) | Agentless (EBS snapshot) |
|---|---|---|
| Needs SSM Agent | ✅ | ❌ |
| Needs IAM instance profile | ✅ `AmazonSSMManagedInstanceCore` | ❌ |
| Scan timing | Continuous (inventory every 30 min, on change, on new CVE) | Every 24 hours |
| Deep inspection paths | Default + custom paths | All paths |
| macOS | ✅ | ❌ |
| Volume limits | None | < 8 volumes, ≤ 1,200 GB total |
| CPU/RAM on instance | Small (SSM agent + plugin) | None |
| Side effects | SSM associations in your account | Temporary EBS snapshots |
| CIS scans | ✅ | ❌ |

**ECR and Lambda** scanning are always agentless — nothing runs on any instance.

**Recommendation:** Use **hybrid mode**. Fix SSM on important instances (for continuous scans and CIS), and let agentless catch everything else.

---

## 14. Findings — Types, Score and Lifecycle

### 14.1 Finding types

| Type | Resource | Example |
|---|---|---|
| Package Vulnerability | EC2, ECR, Lambda | CVE-XXXX-YYYY in `openssl 3.0.2` |
| Code Vulnerability | Lambda, Code Security | Hardcoded credentials |
| Network Reachability | EC2 | TCP 3389 open from internet |

### 14.2 What a package finding contains

| Field | Meaning |
|---|---|
| Finding ARN / ID | Unique ID |
| Resource | Instance ID / image digest / function ARN |
| Vulnerability ID | CVE / vendor advisory ID |
| Package name + installed version | What is vulnerable |
| Fixed in version | Version to upgrade to (if a fix exists) |
| Severity | Critical / High / Medium / Low / Informational / Untriaged |
| Inspector score | Context-adjusted score |
| CVSS (NVD / vendor) | Base score |
| EPSS score | Probability the CVE gets exploited in the next 30 days |
| Exploit available | Whether public exploit code exists |
| Fix available | Yes / No / Partial |
| Network path (EC2) | Whether internet-reachable |
| Remediation | What to do |
| First seen / Last seen / Updated | Timeline |

### 14.3 Inspector score — how prioritisation works

```
Base CVSS score
   + Is the resource reachable from the internet?
   + What attack vector does the CVE need (network vs local)?
   = Inspector score (shown with a breakdown in the finding)
```

Example: a CVE with CVSS 9.8 that needs network access, on an instance in a **private subnet with no inbound path** → Inspector may lower the score. The same CVE on a public instance stays Critical.

**Prioritise using:** Inspector score + **Exploit available = Yes** + **EPSS** high + **Fix available = Yes**.

### 14.4 Finding statuses

| Status | Meaning |
|---|---|
| **Active** | Vulnerability present right now |
| **Suppressed** | Matches a suppression rule; hidden from default view |
| **Closed** | Fixed (or resource deleted/excluded). Closed findings are removed after about 7 days |

There's no "mark as fixed" button — Inspector closes a finding only after a rescan confirms the fix.

---

## 15. Suppression Rules

Use suppression rules to hide accepted or not-applicable risk, e.g. a dev account, a CVE with a documented exception, or low-severity findings in test.

**Console steps:**
1. Inspector console → **Suppression rules** → **Create rule**
2. Enter name + **reason** (auditors will read this)
3. Add filter criteria (e.g. *Account ID*, *Resource tag Environment = dev*, *Vulnerability ID*, *Severity = Low*)
4. **Save**

Notes:
- Suppressed findings still exist and can be viewed by changing the status filter.
- Suppression **does not reduce cost** — the resource is still scanned. To stop scanning, use exclusion tags.
- In Organizations, only the **delegated admin** creates suppression rules, and they apply to all members.
- Keep rules narrow. A rule like "Severity = Critical" hides real risk.

---

## 16. SBOM Export

A **Software Bill of Materials** lists every package in your workloads. Auditors and regulators increasingly ask for it.

| Item | Detail |
|---|---|
| Formats | **CycloneDX 1.4** or **SPDX 2.3** (JSON) |
| Scope | EC2, ECR images, Lambda — filter by account, resource type, tags, ECR repo, etc. |
| Destination | An **S3 bucket** you own, encrypted with a **KMS key** you specify |

**Console steps:**
1. Inspector console → **Export SBOMs**
2. Choose format (CycloneDX or SPDX)
3. Add filters (e.g. resource type = ECR image, repo name)
4. Choose S3 bucket + prefix and KMS key
5. **Export** → files appear in the bucket

Prerequisite: the S3 bucket policy and KMS key policy must allow Inspector to write and encrypt.

Findings reports (CSV/JSON) can be exported the same way from **Findings → Export findings**.

---

## 17. Coverage and Scan Status Values

**Console:** Inspector → **Account management** / **Resources coverage** → EC2 / ECR / Lambda tabs.

Common EC2 statuses and what they mean:

| Status | Meaning | Fix |
|---|---|---|
| Actively monitoring | Scanned fine | — |
| Unmanaged EC2 instance | No SSM connection | Install/start SSM Agent, attach role, or rely on agentless (hybrid) |
| No inventory | SSM connected but inventory not collected | Check SSM inventory association, permissions |
| Stale inventory | Inventory older than expected | Check agent health / network |
| Unsupported OS | OS not on the list or EOL | Upgrade OS |
| Excluded by tag | `InspectorEc2Exclusion` tag present | Remove tag if scanning wanted |
| Pending initial scan | New, not scanned yet | Wait |
| Internal error / Pending disable | Service-side | Wait / retry; open support case if persistent |

ECR and Lambda tabs show similar statuses (e.g. *Unsupported runtime*, *Scan eligibility expired*, *Unsupported media type*).

**Coverage % is the first number to check in any audit.** A clean findings page with 40% coverage means 60% of resources were never looked at.

---

## 18. Console Setup — Step by Step

### 18.1 Single account

1. Sign in → open **Amazon Inspector** console → pick the Region.
2. Click **Get started** → **Activate Inspector**. (A 15-day free trial applies to new accounts.)
3. Go to **Account management** → select your account → **Activate** → tick:
   - Amazon EC2 scanning
   - Amazon ECR scanning
   - AWS Lambda standard scanning
   - AWS Lambda code scanning (optional)
4. **EC2 settings:** **General settings → EC2 scanning settings**
   - Scan mode → **Hybrid**
   - Deep inspection → add custom app paths if needed
5. **ECR settings:** **General settings → ECR scanning settings**
   - Scan frequency → **Continuous**
   - Push date / rescan duration → match your image lifecycle
6. **Prepare EC2 for agent-based:**
   - Systems Manager → **Fleet Manager** → confirm instances show as managed
   - If not: attach IAM role with `AmazonSSMManagedInstanceCore` (EC2 → Actions → Security → Modify IAM role), or enable **Default Host Management Configuration** in Systems Manager
   - Private subnets: create VPC endpoints `ssm`, `ssmmessages`, `s3` (gateway), `inspector2-telemetry` (Enhanced)
7. (Optional) **Settings → Scan settings → Start upgrade** for Enhanced EC2 Scanning.
8. Wait for the first scans (minutes to a few hours). Check **Resources coverage**.
9. Review **Dashboard** → **Findings** → **By vulnerability / By instance / By container image / By Lambda function**.
10. Repeat steps 1–7 in **every Region** you use.

### 18.2 Verify it works (quick test)

1. Launch a test EC2 with an older AMI (e.g. Ubuntu 20.04 image not updated).
2. Make it SSM managed.
3. Within ~an hour, check Inspector → Findings → filter by instance ID.
4. Patch it (Systems Manager → Patch Manager → **Patch now**).
5. Re-check: findings move from **Active** to **Closed**.
6. Terminate the test instance.

---

## 19. Multi-Account Setup (AWS Organizations)

1. In the **management account** → Inspector console → **General settings → Delegated administrator** → enter the Security/Audit account ID → **Delegate**.
2. Sign in to the **delegated admin account** → Inspector → **Account management**.
3. Turn on **Automatically activate Inspector for new member accounts** and choose scan types.
4. Select existing accounts → **Activate** → choose scan types.
5. Do this **in every Region** — delegation is per Region.
6. Configure scan mode, ECR durations, suppression rules and CIS scans **from the delegated admin**; they apply org-wide.

Limits: one delegated admin per organization per Region; member accounts can't disable scanning that the admin turned on.

---

## 20. Integrations and Automation

| Service | How Inspector uses it |
|---|---|
| **Security Hub** | Findings auto-sent; central view across GuardDuty, Config, Macie |
| **EventBridge** | Every new/updated/closed finding is an event → trigger workflows |
| **SNS** | Email/Slack-type alerts via EventBridge rule targets |
| **Systems Manager** | Inventory (agent-based), Patch Manager for remediation |
| **Organizations** | Delegated admin, auto-enable for new accounts |
| **ECR** | Enhanced scanning engine |
| **CloudTrail** | Audit of Inspector API calls (who disabled scanning, who created suppression rules) |
| **S3 + KMS** | Findings and SBOM exports |
| CI/CD (CodeBuild, Jenkins, GitHub Actions) | Inspector SBOM generator / scan API to fail builds on critical CVEs |

### Example automation (console-built EventBridge rule)

```
Inspector finding (Severity = CRITICAL, Status = ACTIVE, Resource = EC2)
        ↓  EventBridge rule
SNS topic → email security team
        +
SSM Automation / Patch Manager → patch instance (non-prod only, or with approval)
        ↓
Inspector rescans → finding Closed
```

**EventBridge console:** Rules → Create rule → Event source *AWS events* → Service **Amazon Inspector** → Event type **Inspector2 Finding** → edit pattern to filter `severity: CRITICAL` → target SNS topic.

> **Production caution:** Don't auto-patch production without a maintenance window and approval. Automatic reboots after kernel patches can cause outages.

---

## 21. Real-World Scenarios

**A — New EC2 fleet launched.** Instances with SSM are scanned on launch. Instances without SSM are picked up by agentless within ~24 hours (hybrid mode). Findings appear without anyone running a scan.

**B — New critical CVE published (e.g. in a compression library).** Inspector re-evaluates every EC2, active ECR image and Lambda that has the library. New findings appear without re-running anything. Use **Findings → By vulnerability** to see blast radius across all accounts.

**C — CI/CD pushes a new image.** Enhanced scanning scans on push. An EventBridge rule on CRITICAL findings for that repo can alert or block promotion to prod.

**D — Lambda with an old dependency.** Standard scanning flags it with the fixed version. Code scanning additionally flags any hardcoded secret in the handler.

**E — Same CVE, two instances.** Private instance with no inbound path gets a lower Inspector score than the public one with port 443 open. Patch the public one first.

**F — Public S3 bucket.** Inspector won't flag it. Config / Security Hub / Macie will.

**G — EKS cluster.** Worker nodes are scanned as EC2. Pod images are scanned via ECR. Control plane is AWS-managed and not scanned. Use running-container mapping to see which pods run a vulnerable image.

**H — Old Amazon Linux 2 fleet.** Each instance gets a CRITICAL "end of life OS" finding. Plan migration to AL2023 — after 12 months past EOL, CVE findings stop and the fleet looks "clean" when it isn't.

**I — Team upgrades Lambda to an unsupported runtime.** Function moves to *Unsupported* in coverage; findings stop. Coverage review catches it.

**J — Instance with 10 EBS volumes and no SSM.** Not eligible for agentless (≥ 8 volumes). Shows unmanaged with no findings. Fix SSM for that instance.

---

## 22. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| EC2 shows *Unmanaged* | No SSM Agent / role / network | Attach `AmazonSSMManagedInstanceCore`, check agent running, VPC endpoints |
| EC2 *No inventory* | Inventory association failing | Systems Manager → State Manager → check `InspectorInventoryCollection-do-not-delete` status |
| Agentless scan never happens | Not hybrid mode, too many/large volumes, LVM, or KMS key denies Inspector | Switch to hybrid; check volume limits; update KMS key policy |
| *Unsupported OS* | EOL or unlisted OS | Upgrade OS |
| ECR image not scanned | Pushed before activation (>7 days), outside rescan window, archived, or manifest list type | Re-push image; increase durations |
| ECR scanning won't enable | Registry policy denies ECR scanning actions | Fix registry permissions |
| Lambda *Unsupported* | Runtime not supported (PHP, nodejs26, ruby3.4…) | Use supported runtime, or accept gap |
| Finding stays Active after patch | No rescan yet, or reboot needed (Ubuntu kernel) | Reboot; wait for next inventory (≈30 min) |
| Different findings agent vs agentless | Agentless checks all paths; agent only default + custom | Add custom deep-inspection paths |
| CIS scan skipped checks | ARM instance or missing `AmazonInspector2ManagedCisPolicy` | Attach policy; accept ARM gaps |
| Findings disappeared | Resource deleted, excluded, or OS > 12 months EOL | Check coverage, not just findings |

---

## 23. Cost Model

Pay per resource scanned, per month. Pricing differs per Region — check the **Amazon Inspector pricing page** for current numbers.

| Charge dimension | Billed by |
|---|---|
| EC2 scanning | Average number of instances scanned per month (agent-based and agentless are priced differently) |
| ECR enhanced scanning | Images scanned on push + rescans |
| Lambda standard scanning | Average number of functions per month |
| Lambda code scanning | Average number of functions per month (extra) |
| CIS scans | Per instance per scan |
| Code Security | Per repository / scan (see pricing page) |

**Free trial:** 15 days for new accounts — use the console's **Usage** page during the trial to estimate monthly cost before it ends.

**Cost control:**
- Exclude test/sandbox instances with `InspectorEc2Exclusion` (excluded = not charged)
- Exclude non-prod Lambda with `InspectorExclusion`
- Tighten ECR push/rescan durations and clean old images with ECR lifecycle policies
- Remember: **suppression does not save money**, exclusion does

---


