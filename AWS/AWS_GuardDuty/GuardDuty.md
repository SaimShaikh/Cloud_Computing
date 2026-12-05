
# Amazon GuardDuty — 

---

## 1. What is GuardDuty?

Amazon GuardDuty is a **managed threat detection service**. It continuously watches the activity in your AWS account and tells you when something looks like an attack, a compromise, or malicious behaviour.

### Think of it like this

Imagine your AWS account is an office building:

| Office building | AWS account |
|---|---|
| Visitor log at reception | CloudTrail (who called which API) |
| CCTV of people entering/leaving | VPC Flow Logs (network traffic) |
| Phone call records | DNS logs (which websites/domains were contacted) |
| Security guard watching all of these | **GuardDuty** |

The guard doesn't lock doors (that's IAM, Security Groups, WAF). The guard **watches what is happening** and raises an alarm when something is wrong — for example, an employee badge being used at 3 am from another country, or someone from inside the building calling a known criminal phone number.

### What GuardDuty is NOT

| GuardDuty is not… | Use instead |
|---|---|
| A firewall (it doesn't block traffic) | Security Groups, NACLs, AWS WAF, Network Firewall |
| A vulnerability scanner (it doesn't find missing patches) | Amazon Inspector |
| A configuration checker (it doesn't say "your bucket is public") | AWS Config, Security Hub |
| An antivirus that removes malware | Your own response process (GuardDuty only detects) |
| A log storage service | CloudTrail trails, CloudWatch Logs, S3 |

---

## 2. The Problem GuardDuty Solves

Without GuardDuty, to detect an attack yourself you would need to:

1. Turn on CloudTrail, VPC Flow Logs and DNS query logging in every account and Region
2. Store all of those logs (often terabytes per month)
3. Build or buy a SIEM to search them
4. Write detection rules for hundreds of attack types
5. Keep threat intelligence lists (bad IPs, bad domains) updated daily
6. Build "normal behaviour" baselines for every user and server
7. Have people watching alerts 24×7

GuardDuty does steps 1–6 for you. You turn it on, and the analysis starts immediately.

### Real numbers that show why this matters

- Leaked access keys pushed to public GitHub are often abused by automated bots **within minutes**.
- A compromised EC2 running a cryptominer can add **thousands of dollars** to a bill in days.
- Ransomware on S3 can delete or encrypt data faster than anyone notices manually.

GuardDuty's job is to shorten the time between "attack starts" and "someone knows about it".

---

## 3. How GuardDuty Works — The Big Picture

<img width="1288" height="950" alt="image" src="https://github.com/user-attachments/assets/1b32cd82-e98b-4748-bfa6-f4f55551f729" />


### Step by step

| Step | What happens | Plain explanation |
|---|---|---|
| 1 | You enable GuardDuty in a Region | A **detector** is created — the "on switch" for that account + Region |
| 2 | GuardDuty connects to data sources | It reads CloudTrail, VPC Flow Logs and DNS logs **directly from AWS's internal pipelines** |
| 3 | It learns normal behaviour | Over days/weeks it learns which users call which APIs, from where, at what time |
| 4 | Each event is analysed | Compared with threat intel, ML baselines and known attack rules |
| 5 | Related events are linked | Extended Threat Detection connects small events into one bigger attack story |
| 6 | A finding is created | Includes severity, what was affected, who did it, evidence |
| 7 | Finding is delivered | Console, Security Hub, EventBridge (for alerts/automation) |
| 8 | Repeated activity | Same finding's **count** goes up instead of creating duplicates |

### Important point: "independent data stream"

GuardDuty does **not** read from your CloudTrail trail or your flow-log bucket. It reads an independent copy.

What this means:
- You can enable GuardDuty even if you never turned on CloudTrail trails or VPC Flow Logs.
- If an attacker deletes your trail or flow logs to hide, **GuardDuty still sees the activity** — and the act of deleting the trail is itself detected.
- GuardDuty doesn't add storage cost to your S3 for these logs.

---

## 4. How GuardDuty Detects Threats — The Three Methods

### 4.1 Threat intelligence (known bad things)

GuardDuty keeps lists of known-malicious items:

| List type | Example | What triggers a finding |
|---|---|---|
| Malicious IPs | Botnet servers, scanners, Tor exit nodes | Your EC2 connects to it, or an API call comes from it |
| Malicious domains | Phishing, malware download, crypto-mining pools | Your EC2 does a DNS lookup for it |
| Command & control (C2) servers | Servers that control infected machines | Your instance talks to one = it's probably infected |
| Malware file hashes | Known malware fingerprints | Used by Malware Protection when scanning files |

Sources: AWS's own security intelligence plus third-party partner feeds. Lists update continuously — you don't manage them.

**Example:** Your web server suddenly connects to `pool.minexmr.com`. That domain is a crypto-mining pool. → Finding `CryptoCurrency:EC2/BitcoinTool.B!DNS`.

### 4.2 Machine learning & anomaly detection (unusual for you)

Threat lists only catch *known* bad actors. Attackers often use new IPs. So GuardDuty also learns what is **normal for your account** and flags deviations.

It builds baselines such as:
- Which IAM users/roles call which APIs
- From which IP ranges, countries, ASNs (internet providers)
- At what times of day
- Which user agents (console, CLI, SDK, Terraform)
- How much data each EC2 normally sends out
- Which ports instances normally use

**Example:**
```
Normal:   Role "ci-deploy" calls ecs:UpdateService from AWS CodeBuild IPs
          in ap-south-1, ~20 times/day.
Today:    Same role calls iam:CreateUser, iam:AttachUserPolicy and
          ec2:RunInstances (GPU type) in sa-east-1, from a residential IP.
Result:   Anomaly findings (unusual API, unusual location, unusual Region)
```

> **Learning period:** ML baselines need time. In the first 1–2 weeks after enabling, anomaly findings can be noisy or missing. Don't judge GuardDuty on day one.

### 4.3 Rule-based detection (known attack patterns)

Some actions are suspicious no matter who does them:

| Action | Why it's suspicious |
|---|---|
| CloudTrail logging stopped/deleted | Attackers hide their tracks |
| Root user making API calls | Root should almost never be used |
| S3 Block Public Access turned off | Often the first step of data exposure |
| Password policy weakened | Makes brute force easier |
| EC2 instance doing outbound port scans | Infected or misused instance |
| EC2 instance credentials used from outside AWS | Credentials stolen from instance metadata |

The last one is very important: **`UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`** — the temporary credentials of an EC2 role are being used from an IP outside AWS. This usually means an SSRF bug or a compromised server leaked its credentials.

---

## 5. Foundational Data Sources — In Detail

These three are **always on** when GuardDuty is enabled. You can't turn them off separately.

### 5.1 CloudTrail management events

**What it is:** A record of every control-plane API call — creating, changing or deleting AWS resources, and logins.

**Examples of events:** `ConsoleLogin`, `CreateUser`, `AttachRolePolicy`, `RunInstances`, `AuthorizeSecurityGroupIngress`, `StopLogging`, `PutBucketPolicy`.

**What GuardDuty detects from it:**

| Threat | Example |
|---|---|
| Credential compromise | API calls from Tor / malicious IP / unusual country |
| Privilege escalation | User suddenly attaches `AdministratorAccess` to itself |
| Persistence | New IAM users or access keys created unusually |
| Defense evasion | CloudTrail stopped, GuardDuty disabled, logging deleted |
| Discovery / recon | Burst of `List*`, `Describe*`, `Get*` calls |
| Resource hijacking | Unusual `RunInstances` of large/GPU types in unused Regions |
| Credential exfiltration | EC2 role credentials used from outside AWS or from another account |

**Not included:** CloudTrail **data events** (like S3 `GetObject`). Those come from protection plans (see Part 2).

### 5.2 VPC Flow Logs

**What it is:** Records of network connections for EC2 network interfaces: source IP, destination IP, port, protocol, bytes, accept/reject.

**What GuardDuty detects from it:**

| Threat | Example |
|---|---|
| Malware / botnet | Instance talks to a known C2 server |
| Cryptomining | Traffic to mining pools on mining ports |
| Outbound attacks | Your instance port-scanning or brute-forcing others (SSH/RDP) |
| Inbound brute force | Many SSH/RDP connection attempts to your instance |
| Data exfiltration | Unusually large outbound data transfer |
| Unusual ports | Instance suddenly using a port it never used |
| Tor usage | Instance connecting to Tor entry/exit nodes |

**Note:** GuardDuty reads flow log data for EC2 traffic. Flow logs from instances already covered by the Runtime Monitoring agent aren't charged separately.

### 5.3 DNS logs

**What it is:** Every domain name lookup made by your EC2 instances through the **AWS-provided DNS resolver** (Route 53 Resolver).

**What GuardDuty detects from it:**

| Threat | Example |
|---|---|
| Malware callbacks | Lookup of a known malware domain |
| Phishing | Lookup of a known phishing domain |
| Cryptomining | Lookup of mining pool domains |
| DGA domains | Random-looking domains like `xk2j9qpz7.biz` generated by malware |
| DNS exfiltration | Data hidden inside very long DNS queries |
| DNS rebinding | Domain resolving to internal IPs |

> **Important:** If your instances use **your own DNS server** (e.g. on-prem AD DNS, custom BIND server, third-party DNS like 8.8.8.8 directly), GuardDuty **can't see** those lookups. DNS-based findings will be missing for those instances.

### 5.4 Summary table

| Data source | Watches | Typical finding prefix |
|---|---|---|
| CloudTrail management events | Who did what in AWS | `UnauthorizedAccess:IAMUser/…`, `Stealth:IAMUser/…`, `PrivilegeEscalation:…` |
| VPC Flow Logs | Network traffic of EC2 | `Backdoor:EC2/…`, `Recon:EC2/…`, `UnauthorizedAccess:EC2/…` |
| DNS logs | Domain lookups of EC2 | `Trojan:EC2/…!DNS`, `CryptoCurrency:EC2/…!DNS` |

---

## 6. Extended Threat Detection & Attack Sequences

### 6.1 The problem

Real attacks happen in stages. Each stage alone may look harmless or low severity:

```
Stage 1  Recon           A few Describe/List calls          → Low
Stage 2  Initial access  Login from a new IP                 → Low/Medium
Stage 3  Escalation      New access key created              → Medium
Stage 4  Persistence     New IAM user with admin policy      → Medium
Stage 5  Impact          Mass S3 deletion / data download    → High
```

A SOC analyst seeing five separate low/medium alerts may miss the story.

### 6.2 What Extended Threat Detection does

It **links related events across data sources, resources and time** and creates **one attack sequence finding** with **Critical** severity, showing the full chain.

```
     Recon ──► Access ──► Escalation ──► Persistence ──► Exfiltration
        └─────────────────────┬──────────────────────────────┘
                              ▼
           AttackSequence:IAM/CompromisedCredentials  (Critical)
           with timeline, all involved resources, MITRE ATT&CK tactics
```

### 6.3 Key facts

| Item | Detail |
|---|---|
| Cost | No extra charge |
| Enabled | Automatically when GuardDuty is on |
| Needs a protection plan? | No — works with foundational sources |
| Better with | S3 Protection (to include S3 data activity), EKS Protection + Runtime Monitoring (to include Kubernetes attack chains) |
| Scope | Within one account |
| Output | `AttackSequence:…` finding types, mapped to MITRE ATT&CK tactics |

---

## 7. Components — Explained One by One

### 7.1 Detector

- The GuardDuty "instance" for **one account in one Region**.
- Has a **detector ID** — every setting (plans, lists, suppression rules, export) hangs off it.
- Disabling GuardDuty deletes the detector and **all its findings**. Use **Suspend** if you only want to pause (findings are kept, no new analysis, no charges).

### 7.2 Foundational data sources

CloudTrail management events, VPC Flow Logs, DNS logs — covered in [Section 5](#5-foundational-data-sources--in-detail).

### 7.3 Protection plans (details in Part 2)

| Plan | Adds |
|---|---|
| S3 Protection | S3 object-level activity |
| EKS Protection | Kubernetes audit logs |
| Runtime Monitoring | Process/file/network activity inside EC2, EKS, ECS |
| Malware Protection for EC2 | Malware scan of EBS volumes |
| Malware Protection for S3 | Malware scan of uploaded objects |
| Malware Protection for AWS Backup | Malware scan of snapshots, AMIs, recovery points |
| RDS Protection | RDS / Aurora login activity |
| Lambda Protection | Lambda network activity |
| AI Protection | Bedrock, Bedrock AgentCore, SageMaker AI activity |

### 7.4 Trusted IP lists

- A list of **your own IPs** that GuardDuty should **not** raise findings for, e.g. office public IPs, VPN egress IPs, partner IPs.
- Upload a plain text file (one IP or CIDR per line) to S3, then add it in **GuardDuty → Lists → Trusted IP list**.
- One trusted IP list per account per Region.

**Use carefully:** If an attacker gets into your office network or VPN, their traffic will look "trusted". Keep this list small.

### 7.5 Threat lists

- A list of **IPs you know are bad** (from your SOC, past incidents, a paid feed).
- GuardDuty raises findings when your resources talk to them.
- Up to 6 threat lists per account per Region.

### 7.6 Suppression rules

- Filters that **automatically archive** findings you've decided are expected.
- Archived findings still exist and are still counted; they just don't show in the active view and aren't sent as new events to EventBridge/Security Hub.

**Good examples:**
| Situation | Rule |
|---|---|
| Vulnerability scanner EC2 does port scans | Finding type `Recon:EC2/Portscan` AND instance tag `Role = Scanner` |
| Approved pentest from a known IP | Finding type `PenTest:*` AND remote IP = pentest firm IP |
| Known chatty admin tool | Specific finding type + specific IAM role |

**Bad example:** "Archive all Low severity findings" — you'll lose early signals of real attacks.

**Console:** GuardDuty → **Findings** → apply filters → **Save as suppression rule**.

### 7.7 Findings

The alerts GuardDuty creates — see [Section 8](#8-findings--reading-and-understanding-them).

### 7.8 Findings export

- Findings stay in GuardDuty for **90 days** only.
- Export sends them to an **S3 bucket** encrypted with a **KMS key**, for long-term retention, SIEM ingestion, or audits.
- Export frequency for **updated** findings: 15 minutes, 1 hour, or 6 hours (default 6 hours). New findings are exported within about 5 minutes.
- **Console:** GuardDuty → **Settings** → **Findings export options** → choose S3 bucket + KMS key.
- Bucket policy and KMS key policy must allow GuardDuty to write and encrypt.

### 7.9 Sample findings

- **Settings → Sample findings → Generate sample findings**
- Creates one fake finding of every type, prefixed `[SAMPLE]`.
- Use it to test alert routing, dashboards, Lambda automation — without a real attack.

### 7.10 Administrator and member accounts

Multi-account management — see [Section 10](#10-multi-account-setup).

### 7.11 Usage page

- **GuardDuty → Usage** shows estimated cost per data source, per plan, per account.
- During the 30-day trial it shows the **estimated monthly cost after the trial** — check it before day 30.

---

## 8. Findings — Reading and Understanding Them

### 8.1 Finding name format

Every finding type follows the same pattern:

```
ThreatPurpose : ResourceTypeAffected / ThreatFamilyName . DetectionMechanism ! Artifact
```

**Example 1:** `CryptoCurrency:EC2/BitcoinTool.B!DNS`

| Part | Value | Meaning |
|---|---|---|
| Threat purpose | `CryptoCurrency` | Goal: crypto mining |
| Resource type | `EC2` | An EC2 instance is affected |
| Threat family | `BitcoinTool` | Bitcoin/mining tool behaviour |
| Detection mechanism | `.B` | Variant of the detection |
| Artifact | `!DNS` | Detected from DNS logs |

**Example 2:** `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`

| Part | Meaning |
|---|---|
| `UnauthorizedAccess` | Someone is accessing without permission |
| `IAMUser` | An IAM identity (here, EC2 role credentials) |
| `InstanceCredentialExfiltration` | Instance credentials were stolen |
| `OutsideAWS` | They're being used from outside AWS |

### 8.2 Threat purposes (first word)

| Purpose | Plain meaning |
|---|---|
| `Backdoor` | Resource is controlled by an attacker (e.g. talking to C2) |
| `Behavior` | Activity is different from the baseline |
| `CredentialAccess` | Attempt to steal/guess credentials (e.g. DB brute force) |
| `CryptoCurrency` | Crypto mining |
| `DefenseEvasion` | Trying to hide or disable security controls |
| `Discovery` | Attacker exploring what's in your account |
| `Execution` | Malicious code/process running |
| `Exfiltration` | Data being taken out |
| `Impact` | Damage: deletion, encryption, resource abuse |
| `InitialAccess` | First entry into the environment |
| `PenTest` | Pentest tools detected (Kali, Parrot, Pentoo) |
| `Persistence` | Attacker setting up a way back in |
| `Policy` | Risky security setting change (e.g. root used, public access block disabled) |
| `PrivilegeEscalation` | Trying to gain more permissions |
| `Recon` | Scanning / probing |
| `Stealth` | Hiding tracks (e.g. logging disabled) |
| `Trojan` | Malware-like behaviour |
| `UnauthorizedAccess` | Access by someone who shouldn't have it |
| `AttackSequence` | Multi-stage attack (Extended Threat Detection) |

### 8.3 Severity levels

| Severity | Score range | What it means | Expected response |
|---|---|---|---|
| **Critical** | 9.0 – 10.0 | Attack sequence / confirmed active compromise | Start incident response immediately |
| **High** | 7.0 – 8.9 | Resource is very likely compromised and being used | Act now: isolate, rotate credentials |
| **Medium** | 4.0 – 6.9 | Suspicious, deviates from normal | Investigate within hours |
| **Low** | 1.0 – 3.9 | Attempt that probably failed / was blocked | Review, look for patterns |

### 8.4 What's inside a finding

| Section | What you see | Why it matters |
|---|---|---|
| Overview | Type, severity, count, first/last seen, Region, account | How serious, how long it's been going |
| Resource | Instance ID, access key ID, IAM user/role, bucket, pod, DB | **What** is affected |
| Actor / action | API called, port, protocol, domain, user agent | **What** was done |
| Remote IP details | IP, country, city, ASN/organization, threat list name | **Who / where** it came from |
| Evidence | Threat intel source, anomaly details | **Why** GuardDuty flagged it |
| Tags | Resource tags | Helps identify owner/environment |
| Investigate | Link to Detective | Deeper timeline and related activity |

### 8.5 Finding lifecycle

```
             ┌─────────────────────────────────────────────┐
             │  Same activity repeats                      │
             │  → "Count" increases, "Last seen" updates   │
             ▼                                             │
New activity ──► Finding CREATED ──► Current (Active) ─────┘
                                          │
                     ┌────────────────────┴────────────────┐
                     ▼                                     ▼
          You archive it manually            Suppression rule archives it
                     │                                     │
                     └──────────────► Archived ◄───────────┘
                                          │
                                  Deleted after 90 days
                                  (export to S3 to keep longer)
```

---

## 9. Common Findings and What to Do

| Finding | What it means in plain words | First response |
|---|---|---|
| `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` | An EC2 role's temporary credentials are being used from outside AWS | Revoke role sessions, find how they leaked (SSRF? IMDSv1?), enforce IMDSv2 |
| `UnauthorizedAccess:IAMUser/TorIPCaller` | API call came through Tor | Check if the key is compromised; deactivate it |
| `UnauthorizedAccess:IAMUser/MaliciousIPCaller` | API call from a known malicious IP | Deactivate key, review CloudTrail for what it did |
| `Policy:IAMUser/RootCredentialUsage` | Root user made API calls | Confirm with account owner; enable MFA; stop using root |
| `Stealth:IAMUser/CloudTrailLoggingDisabled` | Someone turned off CloudTrail | Re-enable; treat as likely compromise |
| `CryptoCurrency:EC2/BitcoinTool.B!DNS` | EC2 is contacting crypto-mining domains | Isolate instance, snapshot for forensics, rebuild |
| `Backdoor:EC2/C&CActivity.B` | EC2 talking to a command-and-control server | Isolate immediately; assume full compromise |
| `UnauthorizedAccess:EC2/SSHBruteForce` | Someone is trying many SSH passwords on your instance (or your instance is doing it) | Check direction; restrict SG port 22; use SSM Session Manager |
| `Recon:EC2/PortProbeUnprotectedPort` | Internet is probing an open port on your instance | Close the port in the SG if not needed |
| `Impact:EC2/WinRMBruteForce` | Outbound WinRM brute force from your instance | Instance likely compromised; isolate |
| `Trojan:EC2/DNSDataExfiltration` | Data being smuggled out through DNS queries | Isolate, investigate what data was accessed |
| `Discovery:IAMUser/AnomalousBehavior` | Unusual burst of List/Describe calls | Check if the identity is compromised |
| `Persistence:IAMUser/AnomalousBehavior` | Unusual creation of users/keys/policies | Review changes, remove unknown users/keys |
| `AttackSequence:IAM/CompromisedCredentials` | Multi-stage credential attack detected | Full incident response |

### Standard response playbooks (short)

**Compromised EC2 instance:**
1. Change its Security Group to an **isolation SG** (no inbound, no outbound)
2. Take **EBS snapshots** for forensics
3. Detach from Auto Scaling group / load balancer
4. Revoke the instance role's sessions
5. Investigate with Detective / snapshot analysis
6. Terminate and rebuild from a clean AMI

**Compromised IAM credentials:**
1. **Deactivate** the access key (don't delete yet — keep evidence)
2. Revoke active sessions (IAM → Role → Revoke active sessions)
3. Review CloudTrail for everything that key did
4. Remove anything the attacker created (users, keys, instances, Lambda, policies)
5. Rotate credentials and find the leak source

---

## 10. Multi-Account Setup

### 10.1 Why it matters

Most organizations have many AWS accounts (prod, dev, shared, security, per team). Checking GuardDuty in each account separately doesn't scale.

### 10.2 How it works with AWS Organizations

```
Management account
     │  designates
     ▼
Delegated administrator (usually the Security / Audit account)
     │  manages
     ├──► Member account: Prod
     ├──► Member account: Dev
     ├──► Member account: Shared services
     └──► New accounts → auto-enabled
```

| Role | Can do |
|---|---|
| **Delegated administrator** | Enable GuardDuty for members, choose protection plans, see all members' findings, manage suppression rules and lists, export findings |
| **Member** | See its own findings; can't disable GuardDuty or change plans set by the admin |

### 10.3 Key facts
- Delegation is **per Region** — repeat in every Region.
- Turn on **auto-enable** so new accounts are protected from their first minute.
- An administrator can manage up to 50,000 member accounts per Region through Organizations.
- The older "invitation" method exists, but Organizations is recommended.

---

## 11. Integrations and Automated Response

| Integration | What it does | Typical use |
|---|---|---|
| **AWS Security Hub** | Collects GuardDuty findings with findings from Inspector, Config, Macie etc. | One dashboard for the security team |
| **Amazon EventBridge** | Every new/updated finding is an event | Alerts and automated response |
| **Amazon SNS** | Target of an EventBridge rule | Email / chat / pager alerts |
| **AWS Lambda / SSM Automation** | Target of an EventBridge rule | Isolate instance, disable key, tag resource |
| **Amazon Detective** | Builds a graph of related activity | Investigate "what else did this IP/user do?" |
| **AWS Organizations** | Delegated admin, auto-enable | Org-wide coverage |
| **S3 + KMS** | Findings export | Long-term retention, SIEM ingestion |
| **Third-party SIEM/SOAR** | Via S3 export, Security Hub or EventBridge | Splunk, Sentinel, QRadar etc. |

### Example: alert on High/Critical findings (console)

1. **EventBridge** → **Rules** → **Create rule**
2. Event source: **AWS events** → Service: **GuardDuty** → Event type: **GuardDuty Finding**
3. Edit the event pattern to filter `severity` ≥ 7
4. Target: **SNS topic** (subscribed to the SOC email/chat)
5. Optional second target: **Lambda** function that isolates the instance

> Run automated isolation in non-prod first. Isolating a production server on a false positive causes an outage.

---

## 12. Use Cases — With Real Scenarios

### Scenario 1 — Access key leaked on GitHub
A developer pushes code with an access key to a public repo. Within minutes, bots use it to call `RunInstances` for large GPU instances in several Regions.
**GuardDuty:** `UnauthorizedAccess:IAMUser/MaliciousIPCaller`, anomaly findings for unusual API + Region, possibly an attack sequence.
**Value:** You find out in minutes, not when the monthly bill arrives.

### Scenario 2 — SSRF leaks EC2 role credentials
A web app has an SSRF bug. The attacker reads `169.254.169.254` (instance metadata) and steals the role credentials, then uses them from their laptop.
**GuardDuty:** `InstanceCredentialExfiltration.OutsideAWS`.
**Value:** Detects a breach that no firewall would block.

### Scenario 3 — Compromised server mining crypto
An unpatched server is exploited and a miner is installed.
**GuardDuty:** `CryptoCurrency:EC2/BitcoinTool.B!DNS`; Malware Protection for EC2 (if enabled) scans the disk and finds the miner binary.

### Scenario 4 — Ransomware on S3
Attacker with stolen credentials lists buckets, downloads data, then deletes objects.
**GuardDuty (with S3 Protection):** `Exfiltration:S3/AnomalousBehavior`, `Impact:S3/AnomalousBehavior.Delete`, linked into an attack sequence.

### Scenario 5 — Attacker hides tracks
Attacker runs `StopLogging` on CloudTrail.
**GuardDuty:** `Stealth:IAMUser/CloudTrailLoggingDisabled` — still detected because GuardDuty uses its own data stream.

### Scenario 6 — Kubernetes pod compromised
Vulnerable app in a pod is exploited; attacker opens a reverse shell.
**GuardDuty (Runtime Monitoring):** reverse shell finding; (EKS Protection) suspicious `exec` into pod.

### Scenario 7 — Database brute force
Aurora endpoint exposed to the internet sees thousands of login attempts, then one succeeds.
**GuardDuty (RDS Protection):** `CredentialAccess:RDS/AnomalousBehavior.SuccessfulBruteForce`.

### Scenario 8 — Compliance audit
Auditor asks: "How do you detect intrusions in your cloud environment?"
**Answer:** GuardDuty enabled org-wide in all Regions, findings exported to S3 for 1 year, High/Critical alerts to SOC via EventBridge, response playbooks documented.

---

## 13. Advantages

| Advantage | Explanation | What it means for you |
|---|---|---|
| **No agents for core detection** | Foundational detection reads AWS logs directly | Nothing to install or patch on servers |
| **No log setup required** | Uses its own independent data stream | Works even if trails/flow logs aren't set up |
| **Tamper-resistant** | Attacker deleting your logs doesn't blind GuardDuty | You still see the attack |
| **No performance impact** | Analysis runs outside your workloads | No CPU/memory cost on instances |
| **Built-in threat intelligence** | AWS + partner feeds, updated continuously | No need to buy/maintain IP/domain lists |
| **Machine learning baselines** | Learns normal per account | Catches new attacker IPs and insider misuse |
| **Attack sequence correlation** | Extended Threat Detection at no extra cost | Sees full attack stories, not just single alerts |
| **Org-wide with one click** | Delegated admin + auto-enable | New accounts protected automatically |
| **Ready-made context** | Findings include severity, actor, evidence | Faster triage than raw log alerts |
| **Native automation** | EventBridge events for every finding | Automated response in seconds |
| **Pay-as-you-go + free trial** | 30-day trial with cost estimate | You know the cost before paying |
| **Compliance support** | Validated for PCI DSS | Usable in card-data environments |

---

## 14. Limitations

| Limitation | Explanation | How to cover the gap |
|---|---|---|
| **Detects only, doesn't block** | No automatic blocking | EventBridge + Lambda/SSM automation, WAF, Network Firewall |
| **Regional** | Each Region needs its own detector | Enable in **all** Regions via Organizations |
| **Not a vulnerability scanner** | Doesn't find CVEs/missing patches | Amazon Inspector |
| **Not a config checker** | Doesn't flag public buckets, open SGs as config issues | AWS Config, Security Hub |
| **Custom DNS = blind spot** | Non-AWS resolvers aren't visible | Use Route 53 Resolver (forward to on-prem if needed) |
| **Learning period** | ML needs days/weeks for a baseline | Expect noise early; tune with suppression rules |
| **Limited log coverage** | Doesn't read application logs, OS logs, or most CloudTrail data events | Protection plans, Runtime Monitoring, a SIEM |
| **Inside-the-OS needs an agent** | Foundational detection can't see processes/files | Runtime Monitoring |
| **No custom detection rules** | Only trusted/threat lists and suppression | SIEM or Security Lake for custom rules |
| **90-day retention** | Findings deleted after 90 days | Findings export to S3 |
| **False positives** | Scanners, pentests, admin tools trigger findings | Narrow suppression rules |
| **Doesn't remediate** | Doesn't clean malware or rotate keys | Your incident response process |
| **Cost scales with activity** | More API calls/traffic = higher bill | Check Usage page; review plans per account |
| **AWS-only** | Doesn't cover on-prem or other clouds | Other tools for non-AWS assets |

---


