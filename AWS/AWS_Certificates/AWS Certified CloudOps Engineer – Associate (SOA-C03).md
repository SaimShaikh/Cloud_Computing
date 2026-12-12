# AWS Certified CloudOps Engineer – Associate (SOA-C03) — Complete Syllabus

> Based on the official AWS SOA-C03 exam guide (skills reworded and condensed). Formerly "SysOps Administrator – Associate (SOA-C02)", which retired on September 29, 2025. Check the latest guide on the AWS exam page before your exam date.

## Exam Overview

| Item | Detail |
|---|---|
| Exam code | SOA-C03 |
| Level | Associate |
| Duration | 130 minutes |
| Questions | 65 (50 scored + 15 unscored, not identified) |
| Question types | Multiple choice (1 correct of 4) / Multiple response (2+ correct of 5+) |
| Passing score | 720 (scaled 100–1,000) |
| Scoring | Compensatory — pass overall, not each domain. No penalty for guessing |
| Exam labs | None (removed in C03) |
| Cost | 150 USD (50% off with a voucher from a previous AWS cert) |
| Validity | 3 years (recertify via SOA-C03 again or DevOps Engineer – Professional) |
| Focus | **Operate and fix** — monitoring, automation, backup, security, networking troubleshooting |
| New vs C02 | Containers (ECS/EKS), CDK, multi-account ops, Terraform/Git, AI-assisted ops tools |

## Domain Weightage

| Domain | Weight |
|---|---|
| 1. Monitoring, Logging, Analysis, Remediation, and Performance Optimization | 22% |
| 2. Reliability and Business Continuity | 22% |
| 3. Deployment, Provisioning, and Automation | 22% |
| 4. Security and Compliance | 16% |
| 5. Networking and Content Delivery | 18% |

---

## Domain 1: Monitoring, Logging, Analysis, Remediation, and Performance Optimization (22%)

### Task 1.1 — Implement metrics, alarms, and filters using AWS monitoring and logging services

- [ ] **1.1.1** Configure monitoring and logging for workloads (serverless, compute, AI) using CloudWatch, CloudTrail and Amazon Managed Service for Prometheus
- [ ] **1.1.2** Configure and manage the CloudWatch agent to collect metrics and logs from EC2, ECS clusters and EKS clusters
- [ ] **1.1.3** Configure, identify and troubleshoot CloudWatch alarms that invoke AWS services directly or through EventBridge (including composite alarms and their available actions)
- [ ] **1.1.4** Create and manage customizable, shareable CloudWatch dashboards showing metrics and alarms across multiple accounts and Regions
- [ ] **1.1.5** Configure AWS services to send notifications to SNS, and alarms that notify through SNS

**Key topics to cover:**
- [ ] CloudWatch metrics: namespaces, dimensions, statistics, periods, standard vs detailed monitoring, high-resolution metrics
- [ ] Custom metrics (PutMetricData concept) and metric math
- [ ] CloudWatch Logs: log groups, retention, metric filters, subscription filters, Logs Insights queries
- [ ] Alarm states (OK / ALARM / INSUFFICIENT_DATA), missing-data handling, evaluation periods, datapoints to alarm
- [ ] Alarm actions: SNS, EC2 actions (stop/terminate/reboot/recover), Auto Scaling, Systems Manager
- [ ] Cross-account / cross-Region observability
- [ ] CloudTrail: management vs data events, trails, organization trails, CloudTrail Lake, log file integrity
- [ ] Container Insights, Lambda Insights, Application Signals

### Task 1.2 — Identify and remediate issues using monitoring and availability metrics

- [ ] **1.2.1** Analyze performance metrics and automate remediation using CloudWatch, Lambda, Systems Manager, CloudTrail, Kiro and AWS DevOps Agent
- [ ] **1.2.2** Use EventBridge to route, enrich and deliver events; troubleshoot event bus rules
- [ ] **1.2.3** Create or run custom and AWS-provided Systems Manager Automation runbooks to automate tasks

**Key topics to cover:**
- [ ] EventBridge: event buses (default, custom, partner), rules, event patterns, targets, input transformers, pipes, scheduler
- [ ] Why a rule doesn't trigger: wrong pattern, missing target permissions, wrong Region/bus
- [ ] SSM Automation runbooks (AWS-RestartEC2Instance etc.), custom runbook documents, approvals, rate control
- [ ] Remediation chain: Alarm → EventBridge → Lambda / SSM Automation

### Task 1.3 — Implement performance optimization strategies for compute, storage, and database

- [ ] **1.3.1** Optimize compute and fix performance problems using metrics, resource tags and AWS tools (Compute Optimizer)
- [ ] **1.3.2** Analyze EBS performance metrics, troubleshoot issues, and change volume types for performance and cost
- [ ] **1.3.3** Implement S3 performance strategies — DataSync, Transfer Acceleration, multipart uploads, Lifecycle policies
- [ ] **1.3.4** Evaluate and select shared storage (EFS, FSx, Amazon S3 Files) and optimize it (EFS lifecycle policies)
- [ ] **1.3.5** Monitor RDS metrics (Performance Insights, CloudWatch alarms) and tune configuration (proactive recommendations, RDS Proxy)
- [ ] **1.3.6** Implement, monitor and optimize EC2 instances with their storage and networking (placement groups)

**Key topics to cover:**
- [ ] EBS: gp2 vs gp3 vs io1/io2 vs st1/sc1, IOPS and throughput limits, burst balance, Elastic Volumes, EBS-optimized instances
- [ ] S3 prefixes and request rates, byte-range fetches, S3 Select concept
- [ ] EFS performance modes and throughput modes, storage classes
- [ ] FSx for Windows / Lustre / NetApp ONTAP / OpenZFS — when to use each
- [ ] Placement groups: cluster, spread, partition
- [ ] Enhanced networking (ENA), instance families, burstable (T) instance credits
- [ ] RDS Performance Insights, Enhanced Monitoring, RDS Proxy for connection pooling

---

## Domain 2: Reliability and Business Continuity (22%)

### Task 2.1 — Implement scalability and elasticity

- [ ] **2.1.1** Configure and manage scaling mechanisms in compute environments
- [ ] **2.1.2** Implement caching with CloudFront and ElastiCache for dynamic scalability
- [ ] **2.1.3** Configure and manage scaling in managed databases (RDS, DynamoDB)

**Key topics to cover:**
- [ ] Auto Scaling groups: launch templates, min/max/desired, health checks (EC2 vs ELB), cooldown, warm pools, lifecycle hooks, instance refresh
- [ ] Scaling policies: target tracking, step, simple, scheduled, predictive
- [ ] ECS service auto scaling, EKS Cluster Autoscaler / Karpenter concepts, Lambda concurrency
- [ ] ElastiCache Redis (Valkey) vs Memcached, caching strategies (lazy loading, write-through, TTL)
- [ ] RDS read replicas, storage autoscaling, Aurora replicas and Aurora Serverless v2
- [ ] DynamoDB on-demand vs provisioned, auto scaling, DAX

### Task 2.2 — Implement highly available and resilient environments

- [ ] **2.2.1** Configure and troubleshoot ELB and Route 53 health checks
- [ ] **2.2.2** Configure fault-tolerant systems (Multi-AZ deployments)

**Key topics to cover:**
- [ ] ALB vs NLB vs GWLB, target groups, health check settings, cross-zone load balancing, connection draining (deregistration delay), sticky sessions
- [ ] Common ELB errors: 502, 503, 504 and their causes
- [ ] Route 53 health checks: endpoint, calculated, CloudWatch alarm-based
- [ ] RDS Multi-AZ (instance vs cluster), Aurora failover
- [ ] Multi-AZ design for EC2, EFS, ElastiCache
- [ ] Amazon Application Recovery Controller (zonal shift, routing control)

### Task 2.3 — Implement backup and restore strategies

- [ ] **2.3.1** Automate snapshots and backups for EC2, RDS, EBS, S3 and DynamoDB using AWS Backup
- [ ] **2.3.2** Restore databases (point-in-time restore etc.) to meet RTO, RPO and cost requirements
- [ ] **2.3.3** Implement versioning for storage services (S3, FSx)
- [ ] **2.3.4** Follow DR procedures and best practices — backup and restore, pilot light, warm standby, active/active

**Key topics to cover:**
- [ ] AWS Backup: backup plans, rules, vaults, Vault Lock, cross-Region and cross-account copy, restore testing
- [ ] Amazon Data Lifecycle Manager for EBS snapshots and AMIs
- [ ] RDS automated backups vs manual snapshots, PITR, snapshot copy and sharing, Aurora Backtrack
- [ ] DynamoDB PITR and on-demand backups
- [ ] S3 versioning, MFA Delete, Object Lock, Cross-Region / Same-Region Replication
- [ ] RTO vs RPO and how each DR strategy affects cost

---

## Domain 3: Deployment, Provisioning, and Automation (22%)

### Task 3.1 — Provision and maintain cloud resources

- [ ] **3.1.1** Create and manage AMIs and container images (EC2 Image Builder)
- [ ] **3.1.2** Create and manage AWS resources using CloudFormation and AWS CDK
- [ ] **3.1.3** Identify and fix deployment issues (subnet sizing, CloudFormation errors, permissions)
- [ ] **3.1.4** Provision and share resources across Regions and accounts (AWS RAM, CloudFormation StackSets)
- [ ] **3.1.5** Implement deployment strategies and services
- [ ] **3.1.6** Use and manage third-party tools to automate deployment (Terraform, Git)

**Key topics to cover:**
- [ ] AMIs: creation, copy across Regions, sharing, encryption; Image Builder pipelines and recipes
- [ ] ECR: repositories, lifecycle policies, image scanning, cross-account access
- [ ] CloudFormation: templates, parameters, mappings, outputs, intrinsic functions, change sets, drift detection, stack policies, DeletionPolicy, nested stacks, helper scripts (cfn-init, cfn-signal), wait conditions
- [ ] Stack failure states: CREATE_FAILED, ROLLBACK_COMPLETE, UPDATE_ROLLBACK_FAILED — causes and fixes
- [ ] CDK concepts: apps, stacks, constructs, synth, bootstrap
- [ ] StackSets: self-managed vs service-managed permissions
- [ ] AWS RAM: sharing subnets, TGW, Resolver rules
- [ ] Deployment strategies: in-place, rolling, blue/green, canary, immutable
- [ ] Subnet sizing / IP exhaustion problems
- [ ] Service Catalog, VPC IPAM

### Task 3.2 — Automate the management of existing resources

- [ ] **3.2.1** Use AWS services to automate operational processes (Systems Manager)
- [ ] **3.2.2** Implement event-driven automation (Lambda, S3 Event Notifications, EventBridge, AWS DevOps Agent)

**Key topics to cover:**
- [ ] Systems Manager: Fleet Manager, Run Command, State Manager, Patch Manager (baselines, patch groups, maintenance windows), Session Manager, Parameter Store, Inventory, OpsCenter
- [ ] SSM Agent requirements: instance profile, network access (endpoints or internet)
- [ ] S3 Event Notifications vs EventBridge for S3 events
- [ ] Lambda triggers, permissions and error handling for automation

---

## Domain 4: Security and Compliance (16%)

### Task 4.1 — Implement and manage security and compliance tools and policies

- [ ] **4.1.1** Implement IAM features — password policies, MFA, roles, federated identity, resource policies, policy conditions
- [ ] **4.1.2** Troubleshoot and audit access using CloudTrail, IAM Access Analyzer and IAM policy simulator
- [ ] **4.1.3** Implement multi-account strategies securely (Organizations, SCPs, IAM Identity Center)
- [ ] **4.1.4** Remediate findings from Trusted Advisor security checks
- [ ] **4.1.5** Enforce compliance and continuous monitoring (Region and service restrictions, Config conformance packs)

**Key topics to cover:**
- [ ] IAM policy evaluation logic (explicit deny → SCP → resource policy → permissions boundary → identity policy)
- [ ] Condition keys: aws:SourceIp, aws:RequestedRegion, aws:MultiFactorAuthPresent, aws:PrincipalOrgID
- [ ] Access Analyzer: external access, unused access, policy validation
- [ ] SCPs: deny-list vs allow-list, Region restriction
- [ ] Control Tower guardrails (controls)
- [ ] AWS Config: rules (managed/custom), conformance packs, aggregators, auto remediation with SSM
- [ ] Trusted Advisor check categories and support plan access

### Task 4.2 — Implement strategies to protect data and infrastructure

- [ ] **4.2.1** Implement and enforce a data classification scheme
- [ ] **4.2.2** Implement, configure and troubleshoot encryption at rest (AWS KMS)
- [ ] **4.2.3** Implement, configure and troubleshoot encryption in transit (ACM)
- [ ] **4.2.4** Securely store secrets using AWS services
- [ ] **4.2.5** Configure reports and remediate findings from Security Hub, GuardDuty, Config, Inspector and AWS Security Agent

**Key topics to cover:**
- [ ] Classification using tags and Amazon Macie
- [ ] KMS: AWS-managed vs customer-managed keys, key policies, grants, rotation, multi-Region keys, cross-account use
- [ ] Encrypting existing unencrypted EBS / RDS (snapshot → copy with encryption → restore)
- [ ] S3 encryption: SSE-S3, SSE-KMS, DSSE-KMS, bucket default encryption, bucket key
- [ ] ACM: public vs private certs, DNS vs email validation, renewal, Region rules for CloudFront (us-east-1)
- [ ] Secrets Manager rotation vs Parameter Store SecureString
- [ ] Security Hub standards, GuardDuty findings, Inspector scanning (EC2, ECR, Lambda)

---

## Domain 5: Networking and Content Delivery (18%)

### Task 5.1 — Implement and optimize networking features and connectivity

- [ ] **5.1.1** Configure a VPC — subnets, route tables, NACLs, security groups, NAT gateways, internet gateway, egress-only internet gateway
- [ ] **5.1.2** Configure private connectivity — VPC endpoints, AWS PrivateLink, VPC peering
- [ ] **5.1.3** Audit network protection services (Route 53 Resolver DNS Firewall, AWS WAF, AWS Shield, AWS Network Firewall) in a single account
- [ ] **5.1.4** Optimize the cost of network architectures

**Key topics to cover:**
- [ ] CIDR planning, IPv6, reserved IPs per subnet (5)
- [ ] Security groups (stateful) vs NACLs (stateless, ephemeral ports)
- [ ] NAT gateway per AZ vs shared, NAT instance
- [ ] Gateway endpoints (S3, DynamoDB) vs interface endpoints, endpoint policies
- [ ] VPC peering limits (no transitive routing, no overlapping CIDR)
- [ ] Transit Gateway: attachments, route tables, propagation
- [ ] Site-to-Site VPN, Client VPN, Direct Connect basics
- [ ] Data transfer cost reduction (same-AZ traffic, endpoints instead of NAT)

### Task 5.2 — Configure domains, DNS services, and content delivery

- [ ] **5.2.1** Configure DNS (Route 53 Resolver)
- [ ] **5.2.2** Implement Route 53 routing policies, configurations and query logging
- [ ] **5.2.3** Configure content and service distribution (CloudFront, AWS Global Accelerator)

**Key topics to cover:**
- [ ] Public vs private hosted zones, enableDnsHostnames / enableDnsSupport
- [ ] Record types: A, AAAA, CNAME, alias, MX, TXT; TTL
- [ ] Routing policies: simple, weighted, latency, failover, geolocation, geoproximity, multivalue, IP-based
- [ ] Resolver inbound/outbound endpoints and forwarding rules (hybrid DNS)
- [ ] CloudFront: origins, behaviors, cache policies, OAC for S3, signed URLs/cookies, invalidations, geo restriction
- [ ] Global Accelerator: static anycast IPs, endpoint groups

### Task 5.3 — Troubleshoot network connectivity issues

- [ ] **5.3.1** Troubleshoot VPC configurations — subnets, route tables, NACLs, security groups, transit gateways, NAT gateways
- [ ] **5.3.2** Collect and interpret networking logs — VPC Flow Logs, ELB access logs, WAF web ACL logs, CloudFront logs, container logs
- [ ] **5.3.3** Identify and fix CloudFront caching issues
- [ ] **5.3.4** Identify and troubleshoot hybrid and private connectivity issues
- [ ] **5.3.5** Configure and analyze CloudWatch network monitoring services

**Key topics to cover:**
- [ ] Flow Log fields, ACCEPT vs REJECT, reading SG vs NACL blocks
- [ ] VPC Reachability Analyzer and Network Access Analyzer
- [ ] Low cache hit ratio causes: too many headers/cookies/query strings in cache key, low TTL, Cache-Control headers
- [ ] VPN tunnel down, BGP propagation, overlapping CIDRs, missing TGW routes
- [ ] CloudWatch Network Monitor, Internet Monitor, Network Flow Monitor

---

## In-Scope AWS Services

| Category | Services |
|---|---|
| Analytics | Athena, Data Firehose |
| Application Integration | EventBridge, SNS, SQS, Step Functions |
| Business Applications | SES |
| Cloud Financial Management | Cost and Usage Reports, Cost Explorer, Savings Plans |
| Compute | EC2, EC2 Image Builder, Lambda |
| Containers | ECR, ECS, EKS |
| Database | Aurora, Aurora Serverless v2, DynamoDB, DAX, ElastiCache, RDS, RDS Proxy |
| Developer Tools | X-Ray, Kiro |
| AI / ML | Bedrock |
| Management and Governance | Auto Scaling, CDK, CloudFormation, CloudTrail, CloudWatch, Compute Optimizer, Config, Control Tower, DevOps Agent, Health Dashboard, Managed Grafana, Managed Service for Prometheus, Organizations, RAM, Service Catalog, SCPs, Systems Manager, Trusted Advisor, VPC IPAM |
| Migration and Transfer | DataSync |
| Networking and Content Delivery | Application Recovery Controller, Client VPN, CloudFront, Elastic IP, Global Accelerator, PrivateLink, Route 53, Route 53 Resolver DNS Firewall, Site-to-Site VPN, Transit Gateway, VPC, VPC endpoints, VPC Flow Logs, VPC peering, Reachability Analyzer |
| Security, Identity, and Compliance | ACM, security groups, egress-only IGW, ELB, GuardDuty, IAM Access Analyzer, IAM Identity Center, IAM, Inspector, internet gateways, KMS, Macie, Network Firewall, NAT gateways, NACLs, Secrets Manager, Security Agent, Security Hub, Shield, WAF |
| Storage | AWS Backup, EBS, EFS, FSx, S3, Storage Gateway |

---

## Common Troubleshooting Scenarios (Exam Favourites)

| Problem | Usual cause / fix |
|---|---|
| EC2 not visible in Systems Manager | Missing instance profile with SSM permissions, SSM Agent not running, or no route to SSM endpoints |
| Memory / disk metrics missing | Not default metrics — install and configure the CloudWatch agent |
| Alarm stuck in INSUFFICIENT_DATA | Metric not published, wrong dimension, or missing-data setting |
| Auto Scaling keeps replacing healthy instances | ELB health check failing (wrong path/port, SG blocks LB) or grace period too short |
| ALB returns 502 / 503 / 504 | 502 bad target response, 503 no healthy targets, 504 target timeout |
| Private instance can't reach internet | No NAT gateway route, NAT in private subnet, or NACL blocks ephemeral ports |
| Can't connect over VPC peering | Missing routes on both sides, SG rules, overlapping CIDR, or expecting transitive routing |
| CloudFormation stack in UPDATE_ROLLBACK_FAILED | Resource changed outside stack — fix it and continue rollback (skip resources if needed) |
| KMS AccessDenied cross-account | Key policy doesn't allow the other account, or IAM policy missing kms permissions |
| S3 403 even with bucket policy | SSE-KMS key permissions, Block Public Access, or explicit deny / SCP |
| CloudFront low cache hit ratio | Cache key includes unneeded headers / cookies / query strings, or low TTL |
| EventBridge rule not firing | Event pattern mismatch, wrong event bus / Region, or target permission missing |
| EBS slow performance | Burst credits exhausted (gp2) — move to gp3 / io2, or instance EBS bandwidth limit |
| RDS too many connections | Use RDS Proxy, scale instance class, check app connection pooling |

---

## Progress Tracker

| Domain | Weight | Status | Practice test score |
|---|---|---|---|
| 1. Monitoring, Logging, Remediation & Performance | 22% | Not started | — |
| 2. Reliability & Business Continuity | 22% | Not started | — |
| 3. Deployment, Provisioning & Automation | 22% | Not started | — |
| 4. Security & Compliance | 16% | Not started | — |
| 5. Networking & Content Delivery | 18% | Not started | — |
