# 🔐AWS IAM — Mental Models for Secure Cloud Platforms

> **This guide breaks down AWS IAM from a systems perspective, focusing on how access control works in real production environments** 
---

## TL;DR (How IAM really works)

- Default State = ** Implicit Deny**
- **Explicit Deny** always wins
- AWS evaluates **all** applicable policies (identity, resource, SCP, boundary, session)
- Access is allowed if **identity OR resource policy allows**
- But access must also pass all **restriction layers**
- Final permissions = **intersection** of what survives every filter

Restriction layers include:

- Service Control Policies (SCP)
- Permission boundaries
- Session policies
- VPC endpoint policies
- Service-specific policies (ex: KMS)

---

## From Production Experience

IAM problems rarely come from IAM alone.

In real systems issues usually come from:

- inconsistent tagging
- unclear role ownership
- over-permissioned policies
- long-lived credentials
- weak cross-account design

What works well in production:

- enforce tagging early
- standardize role patterns
- use temporary credentials everywhere
- centralize identity via IAM Identity Center
- treat IAM as **platform architecture**, not just security admin

---

## Common IAM Mistakes (Seen in Real Systems)

- Overusing wildcards (*) in policies
- Long-lived access keys in CI/CD
- No separation between environments (dev/prod)
- Roles without clear ownership
- Tagging inconsistencies breaking governance

These issues don’t appear in theory — but break real systems at scale

--- 

## Production Patterns

### 1) Human access
Use IAM Identity Center + permission sets → assume roles per account/environment.

### 2) Workload access
Use roles attached to compute (EC2 instance profile, ECS task role, Lambda execution role).
Never store long-lived keys.

### 3) Cross-account access
Prefer role assumption with a tight trust policy (+ external ID when relevant).
Use resource policies only when the service requires it.

---


## Decision Patterns (How Engineers Think)

When designing IAM:

If requirement = temporary access → use roles (STS)

If requirement = cross-account → use role assumption or resource policy

If requirement = organisation-wide restriction → use SCP

If requirement = the least privilege → start deny → allow minimal

---


# 1. The Problem IAM Solves

AWS is a large distributed platform. Imagine AWS as a massive digital building. It contains: 

- compute (EC2)
- storage (S3)
- databases
- networking
- many users and services
- Many people and systems that want access

Without access control everything would be exposed.

---

## IAM answers two questions:

1. Who is making the request? (Authentication)  
2. What are they allowed to do? (Authorization)  

---

## ⚠️ The Golden Rule

> ❗ Everything in AWS starts as **DENIED**

Nothing is allowed until an **explicit allow** is granted.

---

# How AWS Thinks:

Every request in AWS follows this story:

1. Someone makes a request  
2. AWS identifies who they are (Principal)  
3. AWS checks all policies (rules)  
4. AWS applies all restrictions (filters)  
5. AWS decides: allow or deny  

❗ If **ANY** step blocks the request because there is an explicit deny → access is denied  

# 2. The Core Mental Model (Everything Builds on This)

> **[ Identity ] → [ Policy ] → [ Resource ]**


- **Identity (Principal)** → Who is making the request? (user, role)
- **Policy** → What they are allowed to do? Rules (permissions)
- **Resource** → What do they want to access? (S3, EC2, etc.)

---

##  What is a Principal?

A **principal** is any entity that can make a request. Can be:

- IAM user
- IAM role
- AWS service
- federated identity
- anonymous user

---

### Policy

Rules describing allowed or denied actions.

Policies define:

- actions
- resources
- conditions

### Resource

The AWS service or object being accessed.

Examples:

- S3 bucket
- EC2 instance
- DynamoDB table
- Lambda function

---

## Example

“A developer can read files from S3”

- Identity → Developer  
- Policy → Allow read  
- Resource → S3 bucket  

---

# 3. IAM Identities — Who is Making the Request?

## 1. Users
- They represent real people or applications

Credentials may include:

- password (console)
- access keys (CLI/API)

Best practice:

Avoid IAM users when possible and prefer **federation or IAM Identity Center**.

---

## 2. Groups

Groups are collections of users.

Purpose:

Instead of assigning permissions to each user:
> Assign to group → add users to group  

Important characteristics:

- not principals
- cannot log in
- cannot assume roles
- cannot be nested

---

## 3. Roles (VERY IMPORTANT)

Roles are IAM identities **designed to be assumed**.

Roles are used by:

- AWS services (EC2, Lambda)
- applications
- users
- other AWS accounts
- federated identities

Roles provide **temporary credentials via AWS STS**.

---

# Role Structure

Every role has two policy types.

### Trust Policy

Defines **who can assume the role**.

Example:

```json
{
 "Effect": "Allow",
 "Principal": { "Service": "ec2.amazonaws.com" },
 "Action": "sts:AssumeRole"
}
```

### Permission Policy

Defines **what the role can do after assumption**.

## 🔑 Key Idea

> Roles are **assumed**, not used directly

---
## Assume Role Flow

>
> Principal
> 
> ▼
> 
> Request AssumeRole
> 
> ▼ 
> 
> Trust Policy evaluated
>
> ▼ 
> 
> STS issues temporary credentials
> 
> ▼ 
> 
> Principal acts as the role

While using the role:

> Effective permissions = role policies

The original user's permissions no longer apply.

---

# 4. Policies — What is Allowed?

Policies define permissions. Policies are JSON documents used to describe permissions within AWS. 

They answer:
👉 **What actions are allowed on which resources**

---

## Example

Allow reading S3 but deny deleting

```json
{
 "Effect": "Allow",
 "Action": "s3:GetObject",
 "Resource": "arn:aws:s3:::example-bucket/*"
}
``` 

---

## Types of Policies

### 1. Identity-Based
- Attached to users, groups, roles 

They define **what the identity can do**.

### 2. Resource-Based
- Attached to resources (S3 bucket policy, Lambda policy, SNS topic policy, SQS queue policy, KMS key policy, etc.)

Resource policies define **who can access the resource**.

---

## 🔑 Key Rule

> ❗ Explicit DENY always wins

## Resource Ownership Rule

Access may be granted by:

> Identity policy 
> 
> OR
> 
> Resource policy

Example:

A public S3 bucket allows access even if the caller has no IAM permissions.

---

# 5. IAM Policy Evaluation

AWS evaluates permissions logically rather than sequentially.

Evaluation has three phases.

**Phase 1 — Authentication**


                ┌──────────────────────────┐
                │     Request recieved     │
                └────────────┬─────────────┘
                             │
                             ▼
                ┌──────────────────────────┐
                │  Principle authenticated │
                └────────────┬─────────────┘
                             │
                             ▼
                ┌──────────────────────────┐
                │ Session contect created  │
                └──────────────────────────┘


**Phase 2 — Policy Collection** 

AWS gathers all relevant policies.

* Identity policies
* Resource policies
* SCP
* Permission boundaries
* Session policies
* VPC endpoint policies
* Service-specific policies

**Phase 3 — Policy Evaluation**

Step 1 - Check explicit deny.

> If any policy contains Effect = Deny
> → DENY

Step 2 - Check if access is allowed (identity allow OR resource allow)

> If neither allows → DENY.

Step 3 - Apply restriction layers.

* SCP
* Permission boundary
* Session policy
* Endpoint policy
* Service constraints

> If request survives all layers → ALLOW.

                     Request
                        │
                        ▼
              Authenticate Principal
                        │
                        ▼
                   Create Session
                        │
                        ▼
                  Collect Policies
                        │
                        ▼
                  Explicit Deny?
                        │
                      ┌─┴─────────┐
                      │ Yes       │
                      ▼           │
                     DENY         │
                                  │
                                  ▼
                  Identity Allow OR Resource Allow?
                                  │
                             ┌────┴────┐
                             │ No      │
                             ▼         │
                            DENY       │
                                       │
                                       ▼
                            Apply Restriction Layers
                                       │
                             ┌─────────┼─────────┐
                             ▼         ▼         ▼
                            SCP   Permission   Session
                        Boundary     Policy
                                       │
                                       ▼
                                Endpoint Policy
                                       │
                                       ▼
                                Service Policies
                                       │
                                       ▼
                                     ALLOW

---
## 🧠 Important Insight

Permissions are NOT added together.

👉 They are filtered step-by-step  

## What Policies Are Checked?

- Identity policies  
- Resource policies  
- SCP (Organizations)  
- Permission boundaries  
- Session policies  

👉 Final result = **intersection of all**

## 🔑 Key Insight

💡 Final permissions = what survives ALL layers (SCP ∩ Boundary ∩ Policies ∩ Session)

👉 Any explicit DENY anywhere = DENIED  

---

# 6. Roles & STS (Temporary Credentials)

## 🧠 Why Roles Exist

Permanent credentials = risky ❌  
Temporary credentials = safer ✅  

---

## STS (Security Token Service)

Provides:
- Access Key  
- Secret Key  
- Session Token  

## 🧠 Why 3 things?

- Access Key → identifies you  
- Secret Key → proves identity  
- Session Token → proves temporary session  

---

## 🔑 Key Insight

Temporary credentials require ALL 3  

---

## Flow
> User / App
> 
> ↓
>
> Assume Role
>
> ↓
>
> STS returns temporary credentials
>
> ↓
>
> Use credentials to access AWS

---

## ⏱️ Duration

- 15 minutes → ~12 hours

---

# 7. EC2 and Roles

## ❌ Wrong Way

Store access keys on EC2

## ❌ Why This Is Bad

- Can be stolen  
- Do not expire  
- Manual rotation  
- Security risk  

---

## ✅ Correct Way

Use a role

## ✅ Why Roles Are Better

- No credentials stored  
- Temporary credentials  
- Automatically rotated  
- Managed by AWS  

---

## How It Works

> EC2 Instance
> 
> ↓
>
> Instance Profile
>
> ↓
>
> IAM Role
>
> ↓
>
> IMDS (Metadata Service)
>
> ↓
>
> Temporary Credentials

---

## 🔑 Key Facts

- One role per EC2 instance  
- No hardcoded credentials  
- Automatic credential rotation  

## 🔁 Rotation

AWS automatically:

- Creates new credentials  
- Expires old ones  

👉 No manual work needed  

---

#  8. Conditions — Fine-Grained Control

Control access based on:

- IP address → `aws:SourceIP`
- Region → `aws:RequestedRegion`
- MFA
- Tags

---

## Example

“Allow access only from office network IP”

---

# 9. Identity vs Resource Policies

## Identity-Based
- Attached to users/roles

## Resource-Based
- Attached to resource

---

## 🔑 Key Insight

> Resource policies allow **cross-account access**

---

# 10. Permission Boundaries

## What is it?

A **maximum permission limit**

---

## Think of it as:

> Actual Permission = Policy ∩ Boundary

---

# 11. AWS Organizations & SCP

## What is it?

Manage multiple AWS accounts

---

## SCP (Service Control Policy)

Acts as a **global restriction layer**

---

## 🔑 Rules

- Does NOT grant permissions  
- Only restricts  
- Applies to:
  - Users
  - Roles
  - Root  

---

## Visual

> User Permissions
> 
> ↓
>
> SCP Filter
>
> ↓
>
> Final Allowed Actions

---

# 🔑 12. IAM Identity Center (SSO)

## What is it?

Central login system for:
- Multiple AWS accounts
- Applications

---

## Why it matters

- No IAM users needed
- Uses company credentials
- Centralized permission control

## Use IAM Identity Center when:

- You have many users
- You have multiple AWS accounts
- You want centralized access
- You already have a company directory (AD, Okta, Google)

🧠 Examples

- Employees log in using company email/password
- One login → access multiple AWS accounts
- Central permission management

--- 

## Use IAM when:

- You have a small team or individual use
- No corporate identity system
- Managing users directly in AWS
- Programmatic access (CLI / API)
- Service-to-service access (roles)

🧠 Examples

- You create IAM users manually
- A developer uses access keys
- EC2 uses IAM roles
- Lambda uses IAM roles

---
## How They Work Together

> User logs in via SSO  
>
> ↓  
> 
> Gets temporary credentials  
>
> ↓  
>
> Assumes IAM role  
> 
> ↓  
>
> Access AWS resources  

--- 

# 🚨 Signals & Decision Cues

| Signals              | Answer              |
|----------------------| ------------------- |
| "centralized access" | IAM Identity Center |
| "multiple accounts"  | IAM Identity Center |
| "corporate login"    | IAM Identity Center |
| "Active Directory"   | IAM Identity Center |
| "grant EC2 access"   | IAM Role (IAM)      |
| "permission to S3"   | IAM Policy          |


---

# 🌐 13. Federation

## What is Federation?

Federation is using an external identity to access AWS

> 👉 AWS trusts another system (Identity Provider) to authenticate users

External identity → AWS access

Examples:
- Google
- Active Directory
- Okta

---

## How It Works

> User logs into external identity provider  
> 
> ↓  
> 
> Identity provider verifies the user  
>
> ↓  
> 
> AWS trusts the identity provider  
> 
> ↓  
> 
> User assumes a role  
> 
> ↓  
>
> AWS gives temporary credentials  
> 
> ↓  
>
> User accesses AWS  

--- 

## 🔑 Key Idea

- AWS does NOT store the user  
- AWS trusts an external identity  
- Access is done via IAM roles  

## 🔐 Why Federation is Important

- No IAM users needed  
- Centralized identity management  
- More secure (temporary credentials)  
- Scales to many users and accounts  

---

## 🧠 Federation vs IAM vs SSO

- IAM → manage users in AWS  
- Federation → concept of external identity  
- IAM Identity Center → AWS service that implements federation 

## Federated users:
> 👉 Do NOT become IAM users  
> 👉 They assume roles and use temporary credentials

---

# 🧠 16. Final Mental Model

> Identity (User / Role)
>
> ↓
>
> Policies
> 
> ↓
> 
> Evaluation (Allow / Deny)
> 
> ↓
>
> Access Resource

---

## Real-World Checklist (before production)

- Roles have clear owners + naming conventions
- No wildcard actions unless documented and justified
- Separation of environments (dev/test/prod) is enforced
- Tagging is required for governance + cost allocation
- CloudTrail + logs retained for auditability
- Break-glass access defined and tested

---

# 🏁 Analogy:

# 🧠 IAM Story — The Corporate Building

Imagine a massive corporate building.

Inside this building:
- There are rooms with important resources (servers, files, databases)
- Many people and systems want access
- Everything must be controlled securely

---

## 🏢 The Entrance

At the entrance, there is a security desk.

Every time someone walks in, the guard asks:

1. **Who** are you?
2. **What** are you allowed to **access**?

👉 This security system is IAM.

---

## 👤 Employees (IAM Users)

Some people work in the building full-time.

They have:
- A username
- A password
- A permanent badge

These are IAM users.

They can enter the building and access certain rooms based on their permissions.

---

## 👥 Departments (Groups)

Managing each employee individually becomes difficult.

So the company creates departments:
- Developers
- Finance
- HR

Each department has predefined access.

Instead of assigning permissions one by one:
👉 Employees are added to departments.

These are IAM groups.

Groups don’t enter rooms themselves — they just organize employees.

---

## 🎭 Temporary Badges (Roles)

Sometimes, an employee needs access to a restricted room.

They don’t permanently get access.

Instead:
- They go to the security desk
- Request a temporary badge
- Get access for a limited time

This is an IAM role.

---

## 🔑 Becoming Someone Else (Assuming a Role)

When the employee receives the temporary badge:

👉 They temporarily become someone with different permissions.

While using that badge:
- They stop using their normal permissions
- They use the role’s permissions instead

---

## 🖨️ The Badge Machine (STS)

Behind the security desk is a machine that prints temporary badges.

- The badge works only for a short time
- After that, it expires automatically

This is STS (Security Token Service).

It gives:
- Access key (who you are)
- Secret key (proof)
- Session token (expiration)

---

## 🤖 The Robot Worker (EC2)

There is also a robot working inside the building.

It needs access to certain rooms.

---

### ❌ Bad design

Giving the robot a permanent badge:
- It never expires
- It can be stolen
- It is unsafe

---

### ✅ Good design

The robot goes to the security desk whenever it needs access:
- Gets a temporary badge
- Uses it
- It expires automatically

This is how EC2 uses IAM roles.

---

## 🌐 Visitors from Another Company (Federation)

One day, a contractor from another company arrives.

They already have a company badge.

Instead of creating a new badge:
- The building trusts the contractor’s company
- Verifies their identity through that company
- Gives them a temporary badge

This is federation.

AWS trusts an external identity provider (like Google, Okta, or Active Directory).

---

## 🔑 One Login for Everything (IAM Identity Center)

Later, the company upgrades its system.

Now:
- Employees log in once
- They can access multiple buildings and systems

No more separate accounts everywhere.

This is IAM Identity Center (SSO).

---

## 🧱 Company Rules (SCP)

Even if the security desk allows access:

Headquarters can still enforce rules like:
- “No one can enter this room”
- “This system is restricted”

These rules override everything.

These are Service Control Policies (SCPs).

---

## 🧠 The Full Story

Every time someone tries to access something:

1. They arrive at the building  
2. Security checks who they are  
3. Checks what permissions they have  
4. Applies company-wide restrictions  
5. May issue a temporary badge  
6. Decides: allow or deny  

---

## 🔑 Final Insight

Access in AWS is like entering rooms in a secure building:

👉 You need the right identity  
👉 The right permissions  
👉 And approval from all security layers  

If any step fails → access is denied

---