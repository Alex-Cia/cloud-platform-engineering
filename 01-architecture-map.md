# 🏗 Cloud Platform Architecture Map

This diagram shows the **core layers of a cloud platform** and how they interact.  
Each layer builds on the one below it.

Understanding these layers helps engineers reason about:

- system design
- failure boundaries
- operational ownership
- security controls

The platform can be viewed as a **stack of capabilities**, starting from identity and networking and moving upward toward automation and operations.

---

## Platform Layer Model
┌───────────────────────────────────────────────┐
│ Identity Layer │
│ IAM / Roles / Federation │
│ │
│ → IAM Mental Model
 │
└───────────────────────────────────────────────┘
↓
┌───────────────────────────────────────────────┐
│ Networking Layer │
│ VPC / Subnets / Routing / NAT / IGW │
│ │
│ → VPC Mental Model
 │
└───────────────────────────────────────────────┘
↓
┌───────────────────────────────────────────────┐
│ Traffic Control Layer │
│ DNS (Route53) / Load Balancers (ALB) │
│ │
│ → DNS & Load Balancing
 │
└───────────────────────────────────────────────┘
↓
┌───────────────────────────────────────────────┐
│ Compute Layer │
│ EC2 / Lambda / Containers / Kubernetes │
│ │
│ → Compute Mental Model
 │
└───────────────────────────────────────────────┘
↓
┌───────────────────────────────────────────────┐
│ Storage Layer │
│ S3 / EBS / EFS / Object Storage │
│ │
│ → Storage Mental Model
 │
└───────────────────────────────────────────────┘
↓
┌───────────────────────────────────────────────┐
│ Database Layer │
│ RDS / DynamoDB / Caching │
│ │
│ → Database Mental Model
 │
└───────────────────────────────────────────────┘
↓
┌───────────────────────────────────────────────┐
│ Messaging / Event Layer │
│ SQS / SNS / EventBridge / Streams │
│ │
│ → Messaging Mental Model
 │
└───────────────────────────────────────────────┘
↓
┌───────────────────────────────────────────────┐
│ Observability Layer │
│ Logs / Metrics / Tracing / Monitoring │
│ │
│ → Observability Mental Model
 │
└───────────────────────────────────────────────┘
↓
┌───────────────────────────────────────────────┐

│          Platform Automation Layer            │

 Terraform / CloudFormation / CI/CD            │
│                                               │
│ → Infrastructure as Code                      │
│                                               │
└───────────────────────────────────────────────┘

---

# Layer Overview

## Identity Layer
Controls **who can access the platform**.

Key concepts:

- IAM users, roles, policies
- Federation and SSO
- Service identities
- Least privilege access

---

## Networking Layer
Defines **how systems communicate**.

Key concepts:

- VPC design
- Subnets
- Routing
- Internet access
- Private connectivity

---

## Traffic Control Layer
Handles **how external users reach services**.

Key components:

- DNS resolution
- Load balancing
- Health checks
- Traffic routing

---

## Compute Layer
Where **applications actually run**.

Examples:

- EC2 instances
- Containers
- Kubernetes
- Serverless (Lambda)

---

## Storage Layer
Handles **durable storage of application data**.

Common models:

- Object storage
- Block storage
- File storage

---

## Database Layer
Systems responsible for **structured data and transactions**.

Examples:

- relational databases
- NoSQL databases
- caching layers

---

## Messaging & Event Layer
Enables **decoupled distributed systems**.

Examples:

- queues
- pub/sub
- event buses
- workflow orchestration

---

## Observability Layer
Allows engineers to **see and understand system behavior**.

Includes:

- logging
- metrics
- tracing
- alerting

---

## Platform Automation Layer
Ensures infrastructure is **reproducible and scalable**.

Examples:

- Infrastructure as Code
- CI/CD pipelines
- automated deployments
- environment promotion

---

# Key Insight

Modern cloud systems are **layered platforms**, not isolated services.

Each layer introduces:

- new capabilities
- new operational responsibilities
- new failure modes

Strong engineers understand **how the layers interact**, not just how individual services work.