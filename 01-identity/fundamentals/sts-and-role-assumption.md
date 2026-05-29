# STS and Role Assumption

AWS uses **temporary credentials** to securely grant access to resources.

Instead of distributing permanent credentials everywhere, AWS relies on **IAM roles and the Security Token Service (STS)** to issue credentials dynamically.

Understanding how role assumption works is critical for building secure cloud systems.

---

# The Problem STS Solves

Permanent credentials create several risks:

- credentials can leak
- rotation becomes difficult
- services need long-lived secrets
- compromise has long-term impact

Temporary credentials reduce these risks.

They:

- expire automatically
- are generated when needed
- avoid credential storage
- reduce blast radius

---

# What is AWS STS

**AWS Security Token Service (STS)** is the service responsible for issuing temporary credentials.

STS provides:

- Access Key
- Secret Key
- Session Token

Temporary credentials typically last between:
> 15 minutes → 12 hours


After expiration, they are no longer valid.

---

# What is an IAM Role

An **IAM role** is an AWS identity designed to be **assumed by trusted principals**.

Roles do not have permanent credentials.

Instead, they define:

1. **Trust Policy** → who can assume the role  
2. **Permission Policy** → what the role can do after assumption

---

# Role Structure

## Trust Policy

Defines **who is allowed to assume the role**.

Example:

```json
{
 "Effect": "Allow",
 "Principal": { "Service": "ec2.amazonaws.com" },
 "Action": "sts:AssumeRole"
} 
```

This example allows EC2 to assume the role.

--- 

## Permission Policy

Defines what actions the role can perform after it has been assumed.

Example:

```json
{
 "Effect": "Allow",
 "Action": "s3:GetObject",
 "Resource": "*"
}
```

--- 

## Role Assumption Flow

When a principal assumes a role, AWS performs several steps.

>
> Principal
> 
>   ▼
> 
> Request AssumeRole
>
>   ▼
> 
> Evaluate Trust Policy
> 
>   ▼
> 
> STS issues temporary credentials
> 
>   ▼
>
> Principal uses role permissions

During this session, the principal operates as the role.

--- 

## Important Behavior

When a role is assumed:

> Effective permissions = role permissions

The original user’s permissions no longer apply.

The only requirement from the original identity is permission to call:

> sts:AssumeRole

--- 

## Temporary Credential Structure

Temporary credentials contain three components:

| Credential    | Purpose                              |
| ------------- | ------------------------------------ |
| Access Key    | identifies the caller                |
| Secret Key    | signs API requests                   |
| Session Token | proves the session was issued by STS |

All three are required to authenticate.

---

## Role Assumption Examples

**Service Roles**

AWS services assume roles to interact with other services.

Examples:

* EC2 instance roles
* Lambda execution roles
* ECS task roles

Example flow:

> 
> EC2 Instance
>
> 
> ▼
>
> Instance Profile
>
> ▼
>
> IAM Role
> 
> ▼
>
> STS temporary credentials

--- 
## Cross-Account Role Assumption

Roles are commonly used to allow access between AWS accounts.

Example:

> 
> Account A user
>
> 
>   ▼
>
> AssumeRole
>
> 
> ▼
>
> Role in Account B
> 
> 
> ▼
> 
> Temporary credentials

This pattern enables secure multi-account architectures.

--- 
## External ID (Cross-Account Security)

When granting role access to third parties, AWS recommends using an External ID.

This prevents the confused deputy problem, where a third party might be tricked into using a role incorrectly.

Example condition:

```json
"Condition": {
  "StringEquals": {
    "sts:ExternalId": "example-id"
  }
}
```
---

## Session Duration

Role sessions are temporary.

Common durations:

| Role Type             | Duration       |
| --------------------- | -------------- |
| Standard role         | up to 1 hour   |
| Extended role session | up to 12 hours |


Shorter sessions reduce risk.

Session Context

When a role is assumed, AWS creates a session context that includes:

* session name
* session tags
* source identity
* MFA status

These attributes can be used in IAM policies.

Example condition:

> aws:PrincipalTag

This enables attribute-based access control (ABAC).

---

## Why Temporary Credentials Matter

Temporary credentials provide several advantages:

* no secrets stored in code
* automatic expiration
* reduced credential leakage risk
* safer cross-account access
* easier credential rotation

For this reason, AWS recommends using roles everywhere possible.

---

## Best Practices

Use roles instead of long-lived credentials.

Avoid storing access keys in:

* application code
* CI/CD pipelines
* configuration files

Prefer role-based access for:

* EC2
* Lambda
* ECS
* cross-account access
* federated identities

---

## Mental Model

A useful way to think about roles:

> IAM Role = permission container
> STS = credential vending machine

When a role is assumed, STS issues temporary credentials based on the role's permissions.