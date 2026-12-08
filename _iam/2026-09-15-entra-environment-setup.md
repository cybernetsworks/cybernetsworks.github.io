---
layout: lesson
title: "Entra Environment Setup"
series: wire-finance
parent: entra-id-implementation
order: 1
---

Before we create the first Wire Finance user, group, or administrative role, we need somewhere to build them.

Our IAM design tells us what the environment **should** look like.

Now we need a working Microsoft environment that can support those decisions.

For Wire Finance, that begins with establishing a dedicated organisational tenant and confirming that the required identity and security capabilities are available.

### Setting Up the Microsoft Environment

Our first requirement is a dedicated Microsoft organisational tenant for Wire Finance.

A tenant provides us with an isolated organisational environment in which we can manage identities, applications, access permissions, and security policies.

For this deployment, we will use a Microsoft 365 E5 trial subscription. This will give us access to the identity and security capabilities required to implement our IAM design.

To establish our environment, follow the steps below:

- Prepare an email address for the registration process. For this deployment, I created a separate Gmail account to keep the lab environment independent of my existing Microsoft environment.
- Visit the [Microsoft 365 E5 product page](https://www.microsoft.com/microsoft-365/business/office-365-enterprise-e5-business-software?activetab=pivot%3aoverviewtab) and begin the trial registration process.
- Complete the organisational account registration and any required authentication setup.
- Sign in to the Microsoft 365 admin center.
- Navigate to Marketplace and select All products.
- Search for *Microsoft 365 E5*
- Select *Details.*
- Locate *Microsoft 365 E5 (Trial)* and select *Start free trial*
- Once the activation process is complete, navigate to Billing > Your products and confirm that the Microsoft 365 E5 subscription is active.

![Microsoft 365 E5 subscription]({{ '/assets/images/active-directory/e5-active-subscription.png' | relative_url }})

One of the reasons we have selected Microsoft 365 E5 is that it includes **Microsoft Entra ID P2.**

This gives us access to advanced identity security capabilities such as:

- Conditional Access
- Microsoft Entra ID Protection
- Risk-based access decisions
- Privileged Identity Management (PIM)

These capabilities are important because our IAM design includes stronger authentication, identity risk management, and controlled administrative access.

**Having these capabilities available does not mean they are already configured or protecting the environment.**

At this stage, we are establishing the foundation. The actual policies, administrative permissions, and security controls will be implemented and validated as we progress through our deployment.

**Important:** If you are following this deployment using a trial subscription, check its expiry date and disable recurring billing before the trial ends to avoid unexpected charges. Trial availability and the number of licences provided may vary. 

With our organisational tenant established and the required subscription activated, we now have a foundation on which to build the Wire Finance identity infrastructure.

### The Initial Administrative Account

During the tenant registration process, we establish an initial administrative account that provides the access required to set up and manage our environment.

For our deployment, this account has also been assigned a Microsoft 365 E5 licence.

![Administrative account licence assignment]({{ '/assets/images/active-directory/admin-license-assignment.png' | relative_url }})

This reflects our initial environment setup. It does not mean every administrator requires a Microsoft 365 E5 licence simply to perform administrative tasks. Licensing requirements depend on the services and capabilities being used.

It is also important to distinguish our initial setup access from the administrative-access model we intend to operate.

Earlier in our IAM design, we established that privileged access should use:

- Dedicated `adm-*` administrative identities
- Least-privilege permissions
- Privileged access groups
- Controlled and auditable administrative access

We have not implemented this administrative-access model yet.

For now, our initial administrative account provides the access required to establish the environment.

As we progress, we will introduce our dedicated administrative identities and implement the privileged-access model we designed for Wire Finance, rather than relying on broad administrative permissions for routine operations.

### Why Licensing Matters Before Configuration

Imagine reaching the Conditional Access or Privileged Identity Management stage only to discover that the required capabilities are unavailable.

We would have an identity design that our environment could not fully support.

That is why confirming our tenant and its licensing capabilities is an important early step.

For Wire Finance, our foundation now looks like this:

```text
Microsoft Organisational Tenant
             +
      Microsoft 365 E5
         (25 Seats)
             ↓
    Microsoft Entra ID P2
       Capability Available
             ↓
      Ready for Tenant Review
```

This doesn't mean the environment is fully secured.

It means we have established a platform with the licensing capabilities needed to support the identity controls we intend to introduce.

We will also need to ensure that the relevant identities are appropriately licensed as we implement those controls.

### A Note About Microsoft Portals

Microsoft regularly updates the layout and navigation of its administrative portals.

Menus, settings, subscription offers, and available options may change over time.

If your portal looks slightly different from the screenshots provided, focus on the configuration objective rather than relying entirely on the position of a menu or button.

### The Foundation Is Established

Having completed our environment setup, we now have:

- A dedicated Microsoft organisational tenant
- An active Microsoft 365 E5 subscription
- 25 E5 licensed seats
- Confirmed Microsoft Entra ID P2 capability
- An initial administrative account for environment setup

We have established our foundation, but we have not yet demonstrated that the tenant's starting configuration is suitable for our IAM design.

Before we begin building our workforce identities and access structures, we need to understand what already exists inside our environment.

What settings are already in place?

Which capabilities are available?

And what needs to be reviewed before we start making changes?

That brings us to the next stage of our implementation.

**Next: Tenant Review — establishing a verified baseline before we begin building the Wire Finance identity model.**