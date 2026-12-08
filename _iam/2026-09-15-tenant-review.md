---
layout: lesson
title: "Tenant Review"
series: wire-finance
parent: entra-id-implementation
order: 2
description: "Before building the Wire Finance identity model, we review the Microsoft tenant, verify its capabilities, and establish a starting baseline."
---

The Wire Finance Microsoft environment now exists.

We have an organisational tenant, Microsoft 365 E5 licensing, and the identity capabilities needed to support our design.

But having a working tenant does not mean we understand everything already configured inside it.

Before creating our workforce identities, groups, or assigning administrative roles, we need to answer an important question:

**What already exists in this environment, and what are we about to change?**

That is the purpose of our tenant review.

### Why Review the Tenant First?

A newly established Microsoft tenant is not necessarily empty.

An initial administrator already exists.

Security settings may have default configurations.

Groups or other objects may have been created during setup.

And some settings may influence how our users authenticate or access resources.

If we begin building without understanding that starting state, we risk confusing existing configurations with the changes we deliberately introduce.

So before proceeding, we need a baseline.

The approach is simple:

**Inspect first. Record what exists. Make changes only when we understand why they are needed.**

For Wire Finance, we will focus our review on seven areas. As we work through each area, we should record our observations so that we have a reference point for later implementation and validation.

### The Seven-Point Tenant Review

#### 1. Tenant Identity

First, we need to confirm that we are working inside the correct Microsoft Entra tenant.

Open the [Microsoft Entra admin center](https://entra.microsoft.com/) and navigate to:

```text
Entra ID
   ↓
Overview
   ↓
Properties
```

Here, we can review the tenant's identifying information, including its tenant ID.

This matters because administrative changes affect the tenant we are currently connected to.

Before creating users or configuring security policies, we need to be certain that we are working in the intended organisational environment.

#### 2. Tenant Domain

Next, let us review the domains associated with our tenant.

```text
Entra ID
   ↓
Domain names
```

Microsoft provides an initial `onmicrosoft.com` domain when an organisational tenant is created.

For our Wire Finance deployment, we will use this Microsoft-provided tenant domain for our lab identities.

Our IAM design uses production-style names such as:

```text
olivia.carter@wirefinance.com
```

However, `wirefinance.com` represents our intended organisational domain and is not a custom domain currently configured in our lab.

When we begin creating workforce identities, we will use our tenant's `onmicrosoft.com` suffix instead.

**The naming principle remains the same; only the domain suffix differs.**

Custom-domain integration can be addressed later without changing the identity naming principles we have established.

#### 3. Licensing and Identity Capabilities

During environment setup, we activated our Microsoft 365 E5 subscription.

We will now confirm that the environment has the licensing capabilities required for our planned implementation.

Open the Microsoft 365 admin center and navigate to:

```text
Billing
   ↓
Your products
```

For our Wire Finance deployment, we have established the following foundation:

| Component | Verified State |
|---|---|
| Microsoft subscription | Microsoft 365 E5 |
| Licensed seats | 25 |
| Microsoft Entra ID | P2 capabilities operational |
| Initial identity model | Cloud-only |

This is an important checkpoint.

Our design includes advanced identity capabilities such as Conditional Access, Identity Protection, and Privileged Identity Management.

Microsoft Entra ID P2 makes these capabilities available.

However, **licensing availability and security configuration are two different things**.

We have the licensing capabilities required for our implementation, but the actual controls still need to be configured and validated. We will also need to ensure that the identities benefiting from these capabilities are appropriately licensed.

#### 4. Security Defaults

Next, we need to check whether Security Defaults are enabled.

Security Defaults provide Microsoft's baseline identity protections, including multifactor authentication requirements and protection against legacy authentication.

Return to the Microsoft Entra admin center and navigate to:

```text
Entra ID
   ↓
Overview
   ↓
Properties
   ↓
Manage security defaults
```

Check and record whether Security Defaults are enabled or disabled.

At this point, our objective is observation, not modification.

We need to understand whether Security Defaults are already influencing authentication behaviour before introducing our own Conditional Access policies.

This is especially important because we intend to implement more deliberate access controls later in our deployment.

We should not disable or replace existing protection without understanding what will take its place.

#### 5. Global Administrator Assignments

Next, we need to identify who currently holds the Global Administrator role.

```text
Entra ID
   ↓
Roles & admins
   ↓
Global Administrator
   ↓
Assignments
```

Global Administrator is a highly privileged Microsoft Entra directory role with extensive administrative permissions.

During our environment setup, we used an initial administrative account to establish the tenant.

But the presence of an initial administrator should not become an excuse for permanent, unrestricted administration.

Our IAM design already established a separation between standard identities and dedicated privileged identities.

For this review, we will identify and record the existing Global Administrator assignments.

Where eligible and active assignments are displayed separately, we should take note of that distinction.

We are not yet implementing our intended privileged-access model.

That will come later in our identity implementation.

#### 6. Existing Users and Groups

Before introducing our designed group structure and workforce identities, we also need to inspect the existing directory objects.

For users:

```text
Entra ID
   ↓
Users
   ↓
All users
```

For groups:

```text
Entra ID
   ↓
Groups
   ↓
All groups
```

Here, we will review the identities and groups already present in our environment.

Not every object in a tenant was necessarily created as part of our planned IAM structure.

For example, our initial administrative account belongs to the tenant's setup history, not the standard Wire Finance workforce.

Likewise, an existing group should not automatically be treated as one of our designed security groups.

This distinction will become important when we begin implementing our company-wide, department, role, pilot, and privileged-access groups.

**We need to understand the objects already present before assigning new business meaning to them.**

#### 7. Existing Devices

Finally, we will check the devices associated with our tenant.

```text
Entra ID
   ↓
Devices
   ↓
All devices
```

At this stage of our journey, our focus is still identity implementation.

But we already know that devices will eventually become an important part of how Wire Finance evaluates trust.

Before introducing Microsoft Intune and Windows Autopilot, we need to understand whether any device identities already exist in our environment.

If devices are present, record their details as part of the baseline.

We are not configuring device management here.

We are establishing the starting point against which our later device enrolment and provisioning activities can be validated.

### What We Established

Having worked through the seven review areas, we now have a clearer understanding of the environment in which we will implement our IAM design.

The tenant review helps us separate the existing Microsoft environment from the configurations we will deliberately introduce for Wire Finance.

Our foundation looks like this:

```text
Microsoft Organisational Tenant
             ↓
Microsoft-Provided Tenant Domain
             ↓
Microsoft 365 E5 — 25 Seats
             ↓
Microsoft Entra ID P2 Available
             ↓
Identity Implementation Foundation
```

We should now have recorded our observations for:

- Security Defaults
- Existing administrative role assignments
- Existing users and groups
- Existing device identities

These are baseline observations, not instructions to change everything immediately.

The exact settings and number of existing objects may differ between environments. This is why it is important to record what exists in our own tenant before proceeding.

The purpose is to ensure that our future configuration changes can be understood and validated against a known starting environment.

### From Tenant Review to Workforce Identity Creation

Our tenant review has not introduced any new identities, groups, or access policies.

Instead, it has established the context for the changes we are about to make.

```text
Environment Setup
       ↓
Tenant Review
       ↓
Starting Environment Understood
       ↓
Workforce Identity Creation
       ↓
Access and Group Implementation
```

We can now move from examining our environment to building the organisation inside it.

Earlier, we designed a 25-person workforce and established standards for identity types, naming conventions, employee identifiers, and access requirements.

For our initial implementation, we will introduce eight employees representing different departments and responsibilities within Wire Finance.

However, before creating those identities, we need to establish the group structures that will help us organise our workforce and manage access consistently.

Rather than assigning access individually to each employee, we want to build an environment where access can be managed through deliberate, business-aligned group structures.

This brings us to the next stage of our implementation.

**Next: Group Creation — establishing the foundation for organised and controlled access within Wire Finance.**