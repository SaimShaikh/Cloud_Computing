# AWS Certified Solutions Architect – Associate (SAA-C03) — Complete Syllabus

> Based on the official AWS SAA-C03 exam guide (condensed wording). Check the latest guide on the AWS exam page before your exam date.

## Exam Overview

| Item | Detail |
|---|---|
| Exam code | SAA-C03 |
| Level | Associate |
| Duration | 130 minutes |
| Questions | 65 (50 scored + 15 unscored) |
| Question types | Multiple choice (1 correct) / Multiple response (2+ correct) |
| Passing score | 720 / 1000 (scaled) |
| Cost | 150 USD (50% off if you hold an active AWS cert voucher) |
| Validity | 3 years |
| Focus | **Design** — choosing the right architecture for security, resilience, performance and cost |

## Domain Weightage

| Domain | Weight |
|---|---|
| 1. Design Secure Architectures | 30% |
| 2. Design Resilient Architectures | 26% |
| 3. Design High-Performing Architectures | 24% |
| 4. Design Cost-Optimized Architectures | 20% |

---

## Domain 1: Design Secure Architectures (30%)

### Task 1.1 — Design secure access to AWS resources

**Knowledge of:**
- [ ] Access controls and management across multiple accounts
- [ ] AWS federated access and identity services (IAM, IAM Identity Center)
- [ ] AWS global infrastructure (Regions, Availability Zones)
- [ ] AWS security best practices (principle of least privilege)
- [ ] AWS shared responsibility model

**Skills in:**
- [ ] Applying best practices to IAM users and root user (MFA, no root access keys)
- [ ] Designing a flexible authorization model (users, groups, roles, policies)
- [ ] Designing role-based access control (AWS STS, role switching, cross-account access)
- [ ] Designing security strategy for multiple accounts (AWS Organizations, Control Tower, SCPs)
- [ ] Choosing the right policy type (resource-based vs identity-based, permissions boundaries)
- [ ] Deciding when to federate a directory service with IAM roles

### Task 1.2 — Design secure workloads and applications

**Knowledge of:**
- [ ] Application configuration and credentials security
- [ ] AWS service endpoints
- [ ] Controlling ports, protocols and network traffic on AWS
- [ ] Secure application access
- [ ] Security services: Amazon Cognito, GuardDuty, Macie, Shield, WAF, Secrets Manager, Inspector
- [ ] Threat vectors external to AWS (DDoS, SQL injection)

**Skills in:**
- [ ] Designing VPC architectures with security components (security groups, route tables, NACLs, NAT gateways)
- [ ] Choosing network segmentation strategies (public and private subnets)
- [ ] Integrating AWS services to secure applications (Shield, WAF, IAM Identity Center, Secrets Manager)
- [ ] Securing external network connections to and from AWS (VPN, Direct Connect)

### Task 1.3 — Determine appropriate data security controls

**Knowledge of:**
- [ ] Data access and governance
- [ ] Data recovery
- [ ] Data retention and classification
- [ ] Encryption and key management

**Skills in:**
- [ ] Aligning AWS technologies with compliance requirements
- [ ] Encrypting data at rest (AWS KMS)
- [ ] Encrypting data in transit (AWS Certificate Manager with TLS)
- [ ] Implementing access policies for encryption keys
- [ ] Implementing data backups and replication
- [ ] Implementing policies for data access, lifecycle and protection
- [ ] Rotating encryption keys and renewing certificates

---

## Domain 2: Design Resilient Architectures (26%)

### Task 2.1 — Design scalable and loosely coupled architectures

**Knowledge of:**
- [ ] API creation and management (Amazon API Gateway, REST API)
- [ ] AWS managed services and use cases (AWS Transfer Family, Amazon SQS, Secrets Manager)
- [ ] Caching strategies
- [ ] Design principles for microservices (stateless vs stateful workloads)
- [ ] Event-driven architectures
- [ ] Horizontal scaling and vertical scaling
- [ ] Using edge accelerators (CDN)
- [ ] Migrating applications into containers
- [ ] Load balancing concepts (Application Load Balancer)
- [ ] Multi-tier architectures
- [ ] Queuing and messaging concepts (publish/subscribe)
- [ ] Serverless technologies and patterns (AWS Lambda, AWS Fargate)
- [ ] Storage types (object, file, block)
- [ ] Container orchestration (Amazon ECS, Amazon EKS)
- [ ] When to use read replicas
- [ ] Workflow orchestration (AWS Step Functions)

**Skills in:**
- [ ] Designing event-driven, microservice and multi-tier architectures
- [ ] Choosing scaling strategies for architecture components
- [ ] Choosing AWS services to achieve loose coupling
- [ ] Deciding when to use containers
- [ ] Deciding when to use serverless technologies and patterns
- [ ] Recommending compute, storage, networking and database technologies for requirements
- [ ] Using purpose-built AWS services for workloads

### Task 2.2 — Design highly available and/or fault-tolerant architectures

**Knowledge of:**
- [ ] AWS global infrastructure (Availability Zones, Regions, Amazon Route 53)
- [ ] AWS managed services and use cases (Amazon Comprehend, Amazon Polly)
- [ ] Basic networking concepts (route tables)
- [ ] Disaster recovery strategies — backup and restore, pilot light, warm standby, active-active; RPO and RTO
- [ ] Distributed design patterns
- [ ] Failover strategies
- [ ] Immutable infrastructure
- [ ] Load balancing concepts (Application Load Balancer)
- [ ] Proxy concepts (Amazon RDS Proxy)
- [ ] Service quotas and throttling (quotas for a standby environment)
- [ ] Storage options and characteristics (durability, replication)
- [ ] Workload visibility (AWS X-Ray)

**Skills in:**
- [ ] Choosing automation strategies to keep infrastructure intact
- [ ] Choosing AWS services for highly available / fault-tolerant architectures across AZs and Regions
- [ ] Choosing metrics based on business requirements for a highly available solution
- [ ] Implementing designs that remove single points of failure
- [ ] Ensuring data durability and availability using backups
- [ ] Choosing a DR strategy that meets business requirements
- [ ] Using AWS services to improve reliability of legacy and non-cloud-native applications
- [ ] Using purpose-built AWS services for workloads

---

## Domain 3: Design High-Performing Architectures (24%)

### Task 3.1 — Determine high-performing and/or scalable storage solutions

**Knowledge of:**
- [ ] Hybrid storage solutions for business requirements
- [ ] Storage services and use cases (Amazon FSx, EFS, S3, EBS)
- [ ] Storage types and characteristics (object, file, block)

**Skills in:**
- [ ] Choosing storage services and configurations that meet performance demands
- [ ] Choosing storage services that can scale for future needs

### Task 3.2 — Design high-performing and elastic compute solutions

**Knowledge of:**
- [ ] AWS compute services and use cases (AWS Batch, Amazon EMR, Fargate)
- [ ] Distributed computing concepts supported by AWS global infrastructure and edge services
- [ ] Queuing and messaging concepts (publish/subscribe)
- [ ] Scalability capabilities (EC2 Auto Scaling, AWS Auto Scaling)
- [ ] Serverless technologies and patterns (Lambda, Fargate)
- [ ] Container orchestration (ECS, EKS)

**Skills in:**
- [ ] Decoupling workloads so components can scale independently
- [ ] Choosing metrics and conditions to trigger scaling actions
- [ ] Choosing compute options and features (EC2 instance types) for business requirements
- [ ] Choosing resource type and size (Lambda memory) for business requirements

### Task 3.3 — Determine high-performing database solutions

**Knowledge of:**
- [ ] AWS global infrastructure (Availability Zones, Regions)
- [ ] Caching strategies and services (Amazon ElastiCache)
- [ ] Data access patterns (read-intensive vs write-intensive)
- [ ] Database capacity planning (capacity units, instance types, Provisioned IOPS)
- [ ] Database connections and proxies
- [ ] Database engines and use cases (heterogeneous vs homogeneous migrations)
- [ ] Database replication (read replicas)
- [ ] Database types and services (serverless, relational vs non-relational, in-memory)

**Skills in:**
- [ ] Configuring read replicas for business requirements
- [ ] Designing database architectures
- [ ] Choosing the right database engine (MySQL vs PostgreSQL)
- [ ] Choosing the right database type (Amazon Aurora, Amazon DynamoDB)
- [ ] Integrating caching for business requirements

### Task 3.4 — Determine high-performing and/or scalable network architectures

**Knowledge of:**
- [ ] Edge networking services and use cases (Amazon CloudFront, AWS Global Accelerator)
- [ ] Network architecture design (subnet tiers, routing, IP addressing)
- [ ] Load balancing concepts (Application Load Balancer)
- [ ] Network connection options (AWS VPN, Direct Connect, AWS PrivateLink)

**Skills in:**
- [ ] Creating network topologies for different architectures (global, hybrid, multi-tier)
- [ ] Choosing network configurations that can scale for future needs
- [ ] Choosing resource placement for business requirements
- [ ] Choosing a load balancing strategy

### Task 3.5 — Determine high-performing data ingestion and transformation solutions

**Knowledge of:**
- [ ] Data analytics and visualization services (Amazon Athena, AWS Lake Formation, Amazon QuickSight)
- [ ] Data ingestion patterns (frequency)
- [ ] Data transfer services (AWS DataSync, AWS Storage Gateway)
- [ ] Data transformation services (AWS Glue)
- [ ] Secure access to ingestion access points
- [ ] Sizes and speeds needed for business requirements
- [ ] Streaming data services (Amazon Kinesis)

**Skills in:**
- [ ] Building and securing data lakes
- [ ] Designing data streaming architectures
- [ ] Designing data transfer solutions
- [ ] Implementing visualization strategies
- [ ] Choosing compute options for data processing (Amazon EMR)
- [ ] Choosing configurations for ingestion
- [ ] Transforming data between formats (.csv to .parquet)

---

## Domain 4: Design Cost-Optimized Architectures (20%)

### Task 4.1 — Design cost-optimized storage solutions

**Knowledge of:**
- [ ] Access options (S3 Requester Pays)
- [ ] Cost management tools with cost allocation tags and multi-account billing (Cost Explorer, AWS Budgets, Cost and Usage Report)
- [ ] Storage services and use cases (FSx, EFS, S3, EBS)
- [ ] Backup strategies
- [ ] Block storage options (HDD and SSD volume types)
- [ ] Data lifecycles
- [ ] Hybrid storage options (DataSync, Transfer Family, Storage Gateway)
- [ ] Storage access patterns
- [ ] Storage tiering (cold tiering for object storage)
- [ ] Storage types and characteristics (object, file, block)

**Skills in:**
- [ ] Designing storage strategies (batch uploads vs individual uploads to S3)
- [ ] Choosing the correct storage size for a workload
- [ ] Choosing the lowest-cost method to transfer data into AWS storage
- [ ] Deciding when storage auto scaling is needed
- [ ] Managing S3 object lifecycles
- [ ] Choosing cost-effective backup and/or archival solutions
- [ ] Choosing services for data migration to storage
- [ ] Choosing the right storage tier
- [ ] Choosing the correct data lifecycle for storage
- [ ] Choosing the most cost-effective storage service for a workload

### Task 4.2 — Design cost-optimized compute solutions

**Knowledge of:**
- [ ] Cost management tools with cost allocation tags and multi-account billing
- [ ] AWS global infrastructure (Availability Zones, Regions)
- [ ] Instance types, families and sizes (memory optimized, compute optimized, virtualization)
- [ ] Compute utilization optimization (containers, serverless, microservices)
- [ ] Purchasing options (Spot Instances, Reserved Instances, Savings Plans)
- [ ] Distributed compute strategies (edge processing)
- [ ] Hybrid compute options (AWS Outposts, AWS Snowball Edge)
- [ ] Instance types and families
- [ ] Scaling strategies (Auto Scaling, hibernation)

**Skills in:**
- [ ] Choosing a cost-effective AWS compute service for a workload
- [ ] Choosing the right instance family for a workload
- [ ] Choosing the right instance size for a workload
- [ ] Optimizing compute utilization (containers, serverless, microservices)
- [ ] Recommending scaling strategies

### Task 4.3 — Design cost-optimized database solutions

**Knowledge of:**
- [ ] Cost management tools with cost allocation tags and multi-account billing
- [ ] Caching strategies
- [ ] Data retention policies
- [ ] Database capacity planning (capacity units)
- [ ] Database connections and proxies
- [ ] Database engines and use cases (heterogeneous vs homogeneous migrations)
- [ ] Database replication (read replicas)
- [ ] Database types and services (relational vs non-relational, Aurora, DynamoDB)

**Skills in:**
- [ ] Designing backup and retention policies (snapshot frequency)
- [ ] Choosing the right database engine (MySQL vs PostgreSQL)
- [ ] Choosing cost-effective database services (DynamoDB vs Amazon RDS, serverless)
- [ ] Choosing cost-effective database types (time series format, columnar format)
- [ ] Migrating database schemas and data to different locations and/or engines

### Task 4.4 — Design cost-optimized network architectures

**Knowledge of:**
- [ ] Cost management tools with cost allocation tags and multi-account billing
- [ ] Load balancing concepts (Application Load Balancer)
- [ ] NAT gateways (NAT instance costs vs NAT gateway costs)
- [ ] Network connectivity (private lines, dedicated lines, VPNs)
- [ ] Network routing, topology and peering (AWS Transit Gateway, VPC peering)
- [ ] Network services and use cases (DNS)

**Skills in:**
- [ ] Configuring NAT gateway types (one shared NAT gateway vs one per AZ)
- [ ] Configuring network connections (Direct Connect vs VPN vs internet)
- [ ] Configuring network routes to minimize transfer costs (Region to Region, AZ to AZ, private to public, Global Accelerator, VPC endpoints)
- [ ] Finding where a CDN or edge cache reduces cost
- [ ] Reviewing existing workloads for network optimizations
- [ ] Choosing a throttling strategy
- [ ] Choosing bandwidth allocation for network devices (one VPN vs multiple VPNs, Direct Connect speed)

---

## Service Priority List

| Priority | Services |
|---|---|
| **Very high** | IAM, VPC, EC2, Auto Scaling, Elastic Load Balancing, S3, RDS / Aurora, DynamoDB |
| **High** | CloudFront, Route 53, SQS, SNS, Lambda, EBS, EFS, KMS, CloudWatch |
| **Medium** | Kinesis, ECS / EKS / Fargate, API Gateway, Organizations / SCPs, Transit Gateway, Direct Connect, Site-to-Site VPN, Storage Gateway, DataSync, ElastiCache, Global Accelerator, WAF / Shield, Secrets Manager, EventBridge |
| **Low** | Athena, Glue, Lake Formation, EMR, QuickSight, FSx, Snow Family, Step Functions, AWS Backup, Cognito, GuardDuty, Macie, Inspector |

---

## Common Comparisons Asked in the Exam

| Compare | What to know |
|---|---|
| SQS vs SNS vs EventBridge vs Kinesis | Queue (pull, decouple) vs pub/sub push vs event routing with rules vs real-time ordered streaming |
| Multi-AZ vs Read Replica | Multi-AZ = availability / failover; Read Replica = read scaling |
| S3 storage classes | Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant / Flexible / Deep Archive — access frequency vs retrieval time vs cost |
| EBS vs EFS vs FSx vs S3 | Block (single instance) vs shared Linux file vs Windows/Lustre file vs object |
| ALB vs NLB vs GWLB | Layer 7 HTTP routing vs Layer 4 high performance / static IP vs third-party appliances |
| CloudFront vs Global Accelerator | Caching content at edge vs routing TCP/UDP over AWS backbone with static IPs |
| VPC Peering vs Transit Gateway vs PrivateLink | 1-to-1 non-transitive vs hub-and-spoke at scale vs exposing one service privately |
| Gateway Endpoint vs Interface Endpoint | S3/DynamoDB only, free vs most services, hourly + data cost |
| VPN vs Direct Connect | Quick, encrypted over internet vs dedicated, consistent, takes weeks to set up |
| On-Demand vs Reserved vs Savings Plans vs Spot | Flexibility vs commitment discount vs interruptible lowest cost |
| DR strategies | Backup & Restore → Pilot Light → Warm Standby → Active-Active (cost ↑, RTO/RPO ↓) |
| Secrets Manager vs Parameter Store | Automatic rotation, paid vs config + secure strings, free tier |
| RDS vs Aurora vs DynamoDB | Managed relational vs high-performance relational vs serverless NoSQL key-value |

---

## Progress Tracker

| Domain | Weight | Status | Practice test score |
|---|---|---|---|
| 1. Secure Architectures | 30% | Not started | — |
| 2. Resilient Architectures | 26% | Not started | — |
| 3. High-Performing Architectures | 24% | Not started | — |
| 4. Cost-Optimized Architectures | 20% | Not started | — |
