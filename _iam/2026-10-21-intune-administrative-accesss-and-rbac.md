---
layout: lesson
title: "Intune Administrative Access and RBAC"
series: wire-finance
parent: endpoint-device-management-implementation
order: 1
description: "Create and verify Wire Finance's custom Microsoft Intune endpoint-administrator role, document its limited permission set, and scope the pilot assignment before enrolling the first Windows device."
---

Our identity foundation is in place, and we have established that **an employee's job title is not an administrative permission**.

Before building our first Windows endpoint, we need to answer a different question:

**Who should be able to manage our corporate devices, and how much authority should they receive?**

We could perform all endpoint-management activities using our highly privileged tenant administrator. That might be easier during initial setup, but it is not the administrative model we want to establish for Wire Finance.

Instead, we will begin preparing a delegated administrative-access model using **Microsoft Intune Role-Based Access Control (RBAC)**.

Our objective is to provide authorised administrators with the permissions required to perform their responsibilities without granting unrestricted control over our endpoint environment.

### 1. Understanding the Four Parts of Intune RBAC

During Group Creation, we established PAG-INTUNE-ENDPOINT-ADMIN and SG-DEVICES-WINDOWS-PILOT.

However, neither group currently grants Intune administrative permissions.

To establish our intended administrative-access model, we need to bring together four components:

| Component | Wire Finance Configuration | Purpose |
|---|---|---|
| Intune role | WF-Intune-Endpoint-Admin | What actions are permitted |
| Admin group | PAG-INTUNE-ENDPOINT-ADMIN | Who receives the permissions |
| Scope (Groups) | SG-DEVICES-WINDOWS-PILOT | Which devices are within the intended management scope |
| Scope tag | Default | Which tagged Intune objects are visible |

These components work together, but they are not interchangeable.

PAG-INTUNE-ENDPOINT-ADMIN
        (Who administers?)
                 │
                 ↓
WF-Intune-Endpoint-Admin
        (What can they do?)
                 │
                 ↓
SG-DEVICES-WINDOWS-PILOT
        (Which devices can they manage?)

Scope tag: Default
        (Object visibility)

PAG-INTUNE-ENDPOINT-ADMIN is a Microsoft Entra security group, while WF-Intune-Endpoint-Admin will be a custom Intune role.

We are not creating a custom Microsoft Entra directory role for endpoint management.

It is also important to distinguish our administrative population from our pilot workforce.

| Group | Purpose |
|---|---|
| SG-PILOT-IDENTITY | Identifies Olivia Carter as our initial pilot user |
| SG-DEVICES-WINDOWS-PILOT | Identifies devices selected for pilot management |
| PAG-INTUNE-ENDPOINT-ADMIN | Identifies authorised endpoint administrators |

Olivia remains a standard employee. Participating in our pilot does not grant her administrative permissions.

For this configuration, we will continue using an appropriately authorised setup account.

Our dedicated adm-* identities and Privileged Identity Management (PIM) controls will be introduced later.

### 2. Create the custom Intune role

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

Tenant administration
        ↓
Roles
        ↓
All roles
        ↓
Create
        ↓
Intune role

Under **Basics**, configure the following:

| Setting | Value |
|---|---|
| Name | `WF-Intune-Endpoint-Admin` |
| Description | Least-privilege endpoint administration for approved Wire Finance administrators; initially scoped to the Windows pilot population. |
| Role type | Custom Intune role |

The description communicates what we intend the role to achieve.

However, its name and description do not enforce administrative restrictions. The actual permissions we select will determine what the role allows.

#### Configuring Our Initial Permissions

Move to **Permissions**, and expand the relevant permission categories.

For our initial role configuration, we want to support routine endpoint management, application deployment, policy administration, reporting, and selected device-support activities.

Use the following permission selection as our initial configuration reference:

| Permission category | Allowed actions |
|---|---|
| **Managed devices** | Read, Update, Set primary user, View reports |
| **Device configurations** | Read, Create, Update, Assign, View reports |
| **Device compliance policies** | Read, Create, Update, Assign, View reports |
| **Enrollment programs** | Read device, Read profile, Create profile, Update profile, Assign profile, Sync device |
| **Mobile apps** | Read, Create, Update, Assign |
| **Security baselines** | Read, Create, Update, Assign |
| **Endpoint Detection and Response** | Read, Create, Update, Assign, View reports |
| **Endpoint protection reports** | Read |
| **Microsoft Defender ATP** | Read |
| **Organization** | Read |
| **Remote tasks** | Sync devices, Reboot now, Collect diagnostics, Windows Defender |

These permissions represent our initial role configuration, which we will refer to as version 1.

Notice that we are selecting individual actions rather than enabling every permission within a category.

For example, an endpoint administrator may need to read and update a managed device without requiring permission to wipe it.

Similarly, an administrator responsible for application deployment may need to create and assign applications without requiring control over Intune RBAC itself.

**Permissions We Will Not Grant**

For our initial role, we intend to exclude:

- Device wipe, retire, and delete actions.

- Retrieval of Windows LAPS passwords and other sensitive credentials.

- Destructive Windows Autopilot device deletion.

- Administration of Intune RBAC roles and role assignments.

- Other unrelated or unnecessarily destructive permissions.

Permissions that are not required for our intended responsibilities should remain disabled.

We should also understand that similarly named permissions can serve different purposes.

For example, **Managed devices → Update** does not automatically grant permission to perform remote actions such as wiping or restarting a device.

Likewise, **Enrollment programs → Sync device and Remote tasks → Sync devices** relate to different management operations.

Refer to Microsoft's [Intune custom-role permission reference](https://learn.microsoft.com/en-us/intune/fundamentals/role-based-access-control/create-custom-role) when reviewing unfamiliar permission actions.

**Configuration note:** Our initial permission selections are recorded in the table above. However, we do not have a complete export of every enabled and disabled permission from the original role. Review the available actions carefully before saving, and do not enable additional permissions simply because they appear in the same category.

Our objective is least privilege, but we will need to test the resulting permissions before concluding that the role meets that objective.

**Configure the Role Scope Tag**

Move to **Scope (Tags)** and select:

Default

We will not introduce a custom scope tag during this initial implementation.

The scope tag selected here contributes to controlling the administrative visibility of the role itself.

Review the configuration and select Create.

At this point, we have defined our custom Intune role, but we have not yet connected its permissions to our intended administrator population.

### 3. Assign the Role to Our Pilot Device Scope

Creating a custom role does not automatically give anyone its permissions.

We now need to establish a role assignment connecting our custom role to an administrative group and an intended management scope.

Navigate to:

Tenant administration
        ↓
Roles
        ↓
All roles
        ↓
WF-Intune-Endpoint-Admin
        ↓
Assignments
        ↓
Assign

The assignment wizard will take us through the following stages:

**Basics → Admin Groups → Scope (Groups) → Scope tags → Review + create**.

Configure the assignment using the following values:

| Wizard stage | Configuration |
|---|---|
| **Basics** | Name: `WF-ASSIGN-INTUNE-ENDPOINT-ADMIN-PILOT` |
| **Description** | Assign the custom endpoint-administrator role to approved Wire Finance administrators, initially scoped to Windows pilot devices. |
| **Admin Groups** | Include `PAG-INTUNE-ENDPOINT-ADMIN` |
| **Scope (Groups)** | Include `SG-DEVICES-WINDOWS-PILOT` |
| **Scope tags** | `Default` |

Review the configuration and create the assignment.

![Created Intune RBAC pilot assignment]({{ '/assets/images/active-directory/intune-rbac-assignment-created.png' | relative_url }})

**Understanding the Difference Between Admin Groups and Scope Groups**

The **Admin Groups** selection determines which authorised identities receive the role's permissions.

The **Scope (Groups)** selection identifies the intended population of users or devices those administrators can manage.

For our assignment, we are using a device group.

This does not mean that placing a device into **SG-DEVICES-WINDOWS-PILOT** grants administrative permissions to its assigned employee.

It means that the device becomes part of the intended management population for this role assignment.

We should also remember that **SG-DEVICES-WINDOWS-PILOT** is an Assigned security group.

Creating this Intune role assignment does not automatically populate the group.

We have not yet built or enrolled Olivia's Windows device, so its intended pilot membership will be established later.

**Pilot Management Versus Autopilot Provisioning**

During our group implementation, we also created:

SG-DEVICES-AUTOPILOT-CORPORATE

Although both groups relate to Windows devices, their purposes are different

| Group | Purpose | Membership |
|---|---|---|
| SG-DEVICES-AUTOPILOT-CORPORATE | Identify devices intended for corporate Autopilot provisioning | Dynamic Device |
| SG-DEVICES-WINDOWS-PILOT | Identify devices deliberately selected for pilot management | Assigned |

When we register our first Windows device with the CORPORATE Group Tag, it should qualify for the corporate Autopilot group.

Its pilot management membership, however, will need to be established separately.

We will validate these relationships when the device actually exists.

### 4. Verify the Saved Role and Assignment

Having created our custom role and its assignment, we need to confirm that the saved configuration reflects our intended design.

Return to:

Tenant administration
        ↓
Roles
        ↓
All roles
        ↓
WF-Intune-Endpoint-Admin

Open **Properties → Permissions** and review the saved permission selections against our initial configuration table.

Next, navigate to **Assignments** and open:

**WF-ASSIGN-INTUNE-ENDPOINT-ADMIN-PILOT**

Our expected assignment configuration is:

| Component | Expected Configuration |
|---|---|
| Admin group | PAG-INTUNE-ENDPOINT-ADMIN |
| Admin group assignment status | Active |
| Scope (Groups) | SG-DEVICES-WINDOWS-PILOT |
| Scope group assignment status | Active |
| Scope tags | Default|

![Verified Intune RBAC pilot assignment groups and scope tag]({{ '/assets/images/active-directory/intune-rbac-pilot-assignment-verified.png' | relative_url }})

The assignment verification confirms that our intended groups and scope tag have been associated with the custom role.

However, an Active assignment does not prove that our delegated administrative-access model is fully operational.

We have not yet created and tested a dedicated privileged identity for this role, nor have we introduced the devices that will form its intended management population.

**Understanding Effective Administrative Permissions**

An administrator's effective permissions may be influenced by more than one role assignment.

For example, an identity that receives our custom Intune role but also holds a broader Microsoft Entra administrative role may have permissions beyond those defined in our custom configuration.

Similarly, updating a policy that uses a shared scope tag may have consequences beyond an individual pilot device if that policy already has wider assignments.

This is why our Default scope tag should not be treated as proof of complete administrative isolation.

When we reach effective permission testing, we will need to consider:

- The administrator's Microsoft Entra roles.

- All applicable Intune role assignments.

- Scope group membership.

- Scope tags and object visibility.

- Existing policy and application assignments.

For additional guidance, see Microsoft's [Intune RBAC assignment documentation](https://learn.microsoft.com/en-us/intune/fundamentals/role-based-access-control/assign-role) and [scope-tag documentation](https://learn.microsoft.com/en-us/intune/fundamentals/role-based-access-control/scope-tags).

**Verifying a role assignment is not the same as validating an administrator's effective permissions.**

### 5. Introduce Intune Administrative Accountability

During Identity Foundation Validation, we explored Microsoft Entra audit logs and how they can help us investigate directory changes.

Now that we have performed administrative activities within Intune, we have another source of audit evidence to consider.

Navigate to:

Tenant administration
        ↓
Audit logs

As a practical exercise, look for the administrative activity associated with creating our custom role or its assignment.

Where the relevant event is available, examine:

- The activity performed.

- The administrator who initiated it.

- The affected Intune resource.

- The date and time.

- The operation result.

Microsoft Entra audit logs and Microsoft Intune audit logs provide visibility into different administrative activities.

As our environment grows, we will use both sources to help investigate configuration changes and troubleshoot unexpected behaviour.

For now, this is a native audit-log investigation. Centralised monitoring and longer-term log collection will be introduced during our security operations implementation.

Our Checkpoint Before Enrolment

We have now established the initial Intune administrative-access configuration.

Custom Intune role
WF-Intune-Endpoint-Admin
            ↓
Pilot role assignment
WF-ASSIGN-INTUNE-ENDPOINT-ADMIN-PILOT
            │
            ├── Admin group
            │   PAG-INTUNE-ENDPOINT-ADMIN
            │
            ├── Scope group
            │   SG-DEVICES-WINDOWS-PILOT
            │
            └── Scope tag
                Default

Our custom role has been created, and its assignment has been reviewed to confirm that the intended groups and scope tag are configured.

However, our administrative-access implementation still requires:

- A complete action-by-action review of the saved role permissions.

- Dedicated privileged identities and approved group membership.

- Actual pilot devices within the management scope.

- Practical testing of permitted and restricted administrative actions.

- Privileged-access governance, including PIM where appropriate.

We will return to these activities as the necessary identities, devices, and security controls become available.

For now, we have established the administrative framework that will support our intended endpoint-management operations.

Our next challenge is to determine how an employee's Windows device becomes an organisational identity in Microsoft Entra and automatically comes under Intune management.

**Next: Automatic MDM Enrolment and Microsoft Entra Join — preparing our environment to accept and manage corporate Windows devices.**