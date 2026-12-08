---
layout: lesson
title: "Identity Foundation Validation"
series: wire-finance
parent: entra-id-implementation
order: 5
---

We have reached an important milestone in our Wire Finance deployment.

Our organisational tenant is established, our security groups are in place, and our first eight employees now have Microsoft Entra identities and Microsoft 365 E5 licensing.

But before we move into endpoint management, we need to make sure the identity foundation we have built is ready to support the next stage of our implementation.

This is not another configuration exercise. It is an opportunity to step back, review our environment, and confirm that what we have implemented still reflects our IAM design.

### 1. Confirming Our Identity Foundation

Throughout the previous stages, we have gradually translated our identity design into actual Microsoft Entra objects and configurations.

Our expected implementation state is:

| Component | Expected State |
|---|---|---|---|
| Organisational tenant | Established |
| Microsoft 365 E5 subscription | Active |
| Microsoft Entra ID P2 | Available |
| Standard workforce identities | 8 |
| Wire Finance security groups | 25 |
| Dynamic workforce groups | Configured |
| Group-based licensing | Configured for all eight employees |
| Initial pilot user | Olivia Carter |
| Administrative roles on standard employee accounts | None |

We validated individual identity attributes, group memberships, and licensing during User Creation.

We do not need to repeat that entire exercise here. Instead, we need to confirm that our environment is ready to support our first employee-device deployment.

### 2. Confirming Our Pilot Population

Before introducing device enrolment and management policies, we need to be certain about who will participate in our initial deployment.

Open the [Microsoft Entra admin center](https://entra.microsoft.com/), and navigate to:

Entra ID
   ↓
Groups
   ↓
All groups
   ↓
SG-PILOT-IDENTITY
   ↓
Members

At this stage, Olivia Carter should be the only member of this group.

Our other seven employees remain part of the standard workforce and continue to receive their intended dynamic group memberships and Microsoft 365 E5 licensing.

Wire Finance Workforce
     (8 Employees)
           │
           ├── Standard workforce membership (8)
           ├── Microsoft 365 E5 licensing (8)
           └── Initial pilot participation (1)
                        │
                  Olivia Carter


Keeping our pilot population separate allows us to introduce and evaluate selected configurations without unnecessarily extending them to the wider workforce.

We can expand the pilot later when we have sufficient confidence in our deployment.

| Group | Membership | Microsoft Entra roles can be assigned |
|---|---|---|
| `PAG-ENTRA-SECURITY-READER` | Assigned | **Yes** |
| `PAG-INTUNE-ENDPOINT-ADMIN` | Assigned | **No** |
| `PAG-DEFENDER-SECURITY-OPERATOR` | Assigned | **No** |

### 3. Understanding Our Existing Authentication Protections

Before Olivia attempts her first organisational sign-in, we need to understand which authentication protections may already apply to her account.

During Tenant Review, we identified Security Defaults as one of the settings that could influence authentication behaviour.

We should now review the applicable settings and confirm our understanding of:

- Security Defaults.

- Available authentication methods.

- Existing Conditional Access policies, if any.

These settings can be reviewed in the [Microsoft Entra admin center](https://entra.microsoft.com/).

Our objective here is to understand the existing authentication environment, not to disable protections or introduce untested access policies.

Although our Microsoft Entra ID P2 licensing provides advanced identity security capabilities, we have not yet implemented and validated our planned Wire Finance authentication and Conditional Access controls.

We will introduce those controls deliberately as our security implementation progresses.

Olivia's actual first sign-in, temporary password change, and any required authentication-method registration will be explored during her Windows Autopilot deployment.

### 4. Introducing Administrative Accountability

Throughout our identity implementation, we have performed several administrative activities.

We have created security groups, introduced employee identities, populated attributes, and configured group-based licensing.

But how would we investigate who performed one of those changes?

This is where Microsoft Entra audit logs become useful.

Navigate to:

Entra ID
   ↓
Monitoring & health
   ↓
Audit logs

As a practical validation exercise, locate the event associated with adding Olivia Carter to SG-PILOT-IDENTITY, provided the event is still within the available retention period.

Open the relevant event and examine:

- The activity performed.

- Who initiated the activity.

- The affected identity or group.

- The date and time of the activity.

- Whether the operation succeeded.

We can repeat this exercise for other changes, such as creating an employee account or modifying a security group.

The purpose is to understand that administrative changes leave evidence that can support troubleshooting, accountability, and security investigations.

Microsoft Entra provides different logs for different activities:

| Log Type | Purpose |
|---|---|---|
| Audit logs | Investigate directory changes and administrative activities |
| Sign-in logs | AInvestigate authentication attempts and access decisions |
| Provisioning logs | Investigate supported automated identity-provisioning activities |

With our Entra ID P2 licensing, audit and sign-in logs have a native retention period of 30 days. This makes timely investigation important.

We will explore longer-term log retention, centralised monitoring, and security operations integration in later chapters.

When Olivia signs in during our first device deployment, we will also have authentication activity to investigate through the sign-in logs.

### 5. Understanding What Remains Outstanding

Our initial identity foundation is not the same as a fully secured identity environment.

Several areas of our IAM design still require implementation and validation.

These include:

- Dedicated privileged administrative identities.

- Emergency-access accounts.

- Privileged Identity Management (PIM).

- Authentication-method policies and Conditional Access.

- Self-Service Password Reset (SSPR).

- Platform-specific administrative role assignments.

- Centralised logging and security monitoring.

We will introduce these capabilities at their appropriate implementation stages, ensuring that the necessary security prerequisites are established before deploying controls that depend on them.

For now, we have established the workforce identities, group structures, and licensing foundation required to begin preparing our corporate device environment.

**From Identity to Endpoint**

Until now, our focus has been on establishing who our employees are and how they are organised within our Microsoft environment.

But an identity alone does not provide an employee with a corporate working environment.

Olivia now has an organisational account, appropriate group memberships, and Microsoft 365 E5 licensing.

She still needs a device through which she can securely access Wire Finance resources and perform her everyday responsibilities.

Our next challenge is therefore:

How do we provide Olivia with a corporate Windows device that our organisation can provision, manage, and eventually secure throughout its lifecycle?

To answer that question, we will move into Microsoft Intune, device enrolment, and Windows Autopilot.

**Next: Endpoint and Device Management Implementation — bringing our identity foundation into a managed corporate working environment.**