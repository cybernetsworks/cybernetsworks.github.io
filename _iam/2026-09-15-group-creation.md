---
layout: lesson
title: "Group Creation"
series: wire-finance
parent: entra-id-implementation
order: 3
description: "Build Wire Finance's Microsoft Entra security groups before creating employees: dynamic company, department and role groups; assigned pilot, exception and privileged groups; and device groups for Intune and Autopilot."
---

Having completed our tenant review, we now have a clearer understanding of the environment in which we will implement our IAM design.

We have already designed how Wire Finance employees should receive access. Now we need to translate that design into actual Microsoft Entra groups **before adding the employees themselves**.

That order is intentional.

An employee's department and role should determine their standard group memberships automatically. Pilot participation, payment-processing exceptions, and administrative privilege, however, should never be granted merely because a job title matches a rule.

At this stage of our implementation, we will create:

- 19 workforce, access, and privileged-access security groups.

- Five device security groups based on our device identity and provisioning design.

This will establish our initial foundation of 24 security groups.

We will introduce an additional licensing group when we reach User Creation.

### 1. Creating Groups in Microsoft Entra ID

Open the [Microsoft Entra admin center](https://entra.microsoft.com/) and navigated to:

**Identity → Groups → All groups → New group**

Before we begin, confirm that the required licensing and administrative permissions are available.

Dynamic user membership requires appropriate Microsoft Entra ID P1 or P2 licensing, and creating a **role-assignable** group requires an appropriately privileged administrator, such as a **Privileged Role Administrator.**

During our environment setup, we established that Microsoft Entra ID P2 capabilities are available through our Microsoft 365 E5 subscription.

For our user and device groups, we will use the following configuration settings:

| Setting | Selection |
|---|---|
| Group type | **Security** |
| Group name | The exact `SG-*` or `PAG-*` name shown below |
| Group description | State what the group controls and how membership is granted |
| Microsoft Entra roles can be assigned to the group | **No**, except for the explicitly identified Entra role-assignable group |
| Membership type | **Dynamic User**, **Dynamic Device**, or **Assigned**, according to purpose |

For a dynamic group, selecting **Dynamic User** or **Dynamic Device** exposes **Add dynamic query**.

Select **Add dynamic query**, use **Edit rule syntax** to enter the required expression, select **Save**, then return to the group creation page and select **Create**.

> For an **Assigned** group, we do not need to define a dynamic membership rule. Instead, membership will be managed deliberately through **Members → Add members** when we have an approved user or device to add.

Important: Do not confuse **Group type: Security** with **Membership type: Assigned**.

A security group can have assigned or dynamic membership.

Selecting Microsoft **Entra roles can be assigned to the group = Yes** is a separate, high-trust decision that cannot be changed after the group is created.

Microsoft documents this distinction in [role-assignable groups](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/groups-concept).

### 2. Create the company-wide baseline

The first group we will create is `SG-BASE-ALL-STAFF`.

Configure the group using the following settings:

- **Group type:** Security
- **Membership type:** Dynamic User
- **Entra role assignable:** No

Navigate to **Add dynamic query → Edit rule syntax**, and enter the following expression:

```text
(user.companyName -eq "Wire Finance") -and
(user.userType -eq "Member") -and
(user.accountEnabled -eq true)
```

Save the rule and create the group.

This rule is deliberately more specific than checking the company name alone. 
For an identity to qualify for membership, it must satisfy three conditions:
- Its company attribute must be **Wire Finance**.
- Its user type must be **Member**.
- Its account must be **Enabled**.

This matters because our *planned* privileged and emergency identities will use different company values. These identities should not inherit everyday employee access merely because they exist in the same tenant.

When we begin creating our workforce identities, this rule will allow qualifying employees to become members automatically.

The group establishes a workforce population for future company-wide assignments. 

**creating the group alone does not deploy apps or grant a resource entitlement**.

### 3. Create Five Dynamic Department Groups

Now that we have established our company-wide group, we need to organise employees according to their departments.

We will repeat the same creation workflow for our five departments.

Each group will use:
- Group type: **Security**
- Membership type: **Dynamic User**
- Entra role assignable: **No**

| Group name | Exact department value |
|---|---|
| `SG-DEPT-FINANCE-USERS` | `Finance` |
| `SG-DEPT-HR-USERS` | `HR` |
| `SG-DEPT-OPERATIONS-USERS` | `Operations` |
| `SG-DEPT-SALES-USERS` | `Sales` |
| `SG-DEPT-IT-USERS` | `IT` |

Starting with **SG-DEPT-FINANCE-USERS**, enter the following dynamic membership rule:

```text
(user.companyName -eq "Wire Finance") -and
(user.department -eq "Finance") -and
(user.userType -eq "Member") -and
(user.accountEnabled -eq true)
```

For each of the remaining groups, replace the department value with the exact corresponding value from the table.

For example, when creating `SG-DEPT-HR-USERS`, replace `"Finance"` with `"HR"`.
The company, user type and enabled-account conditions remain unchanged.

Follow the same pattern for Operations, Sales, and IT.

The principle is simple: a Finance employee should enter the Finance population based on their identity attributes, rather than because an administrator remembered to add another group membership.

When we reach User Creation, we will see how the department attributes we assign to our employees influence their group memberships.

### 4. Create Eight Dynamic Role Groups

Department membership tells us *where* an employee works. It does not tell us their precise function.

Two employees may belong to the same department but have different responsibilities and access requirements.

To account for this, we will create eight additional security groups using dynamic user membership, with Entra role assignability set to **No**.

| Group name | `department` | Exact `jobTitle` |
|---|---|---|
| `SG-ROLE-FINANCE-ANALYST` | `Finance` | `Finance Analyst` |
| `SG-ROLE-HR-MANAGER` | `HR` | `HR Manager` |
| `SG-ROLE-OPERATIONS-SPECIALIST` | `Operations` | `Operations Specialist` |
| `SG-ROLE-SALES-REPRESENTATIVE` | `Sales` | `Sales Representative` |
| `SG-ROLE-IT-ADMIN` | `IT` | `IT Administrator` |
| `SG-ROLE-SOC-ANALYST` | `IT` | `SOC Analyst` |
| `SG-ROLE-ENDPOINT-ADMIN` | `IT` | `Deployment/Support Engineer` |
| `SG-ROLE-SECURITY-LEADERSHIP` | `IT` | `Head of Security Operations` |

Each role group will evaluate **all five conditions**.

Starting with `SG-ROLE-FINANCE-ANALYST`, use the following expression:

```text
(user.companyName -eq "Wire Finance") -and
(user.department -eq "Finance") -and
(user.jobTitle -eq "Finance Analyst") -and
(user.userType -eq "Member") -and
(user.accountEnabled -eq true)
```
To create the remaining seven groups, replace both the `department` and `jobTitle` values with those specified in the corresponding row of the table.

Keep the other three conditions unchanged.

Pay particular attention to the job title values.

For example, `SG-ROLE-ENDPOINT-ADMIN` uses `department = "IT"` and `jobTitle = "Deployment/Support Engineer"`, including the slash.

Similarly, `SG-ROLE-SECURITY-LEADERSHIP` uses `"Head of Security Operations"`, not a shortened title.

An incorrect attribute value could prevent an employee from receiving their intended dynamic group membership.

Once we introduce our workforce identities, their expected membership structure will look like this:

```text
Enabled Wire Finance employee
        ├── SG-BASE-ALL-STAFF
        ├── SG-DEPT-[DEPARTMENT]-USERS
        └── SG-ROLE-[APPROVED ROLE]
```

This is why maintaining accurate and appropriately controlled employee attributes is important to our identity model.

**Important:** `SG-ROLE-ENDPOINT-ADMIN` represent a business role. It does not grant Microsoft Intune administrator privileges.

Platform administration will be controlled separately through dedicated administrative identities, privileged-access groups, and platform-specific role-based access control (RBAC).

### 5. Create the Deliberately Assigned Groups

So far, we have created groups whose memberships will be determined automatically by identity attributes.

However, not every access requirement should be handled this way.

Some memberships represent a deliberate approval rather than an employee's department or job title.

For these groups, select **Security** as the group type and **Assigned** as the membership type.

We will not configure dynamic membership rules for them.

| Group | Purpose | Entra role assignable |
|---|---|---|
| `SG-PILOT-IDENTITY` | Explicitly selected identity and endpoint-enrollment pilot users | **No** |
| `SG-EXCEPTION-PAYMENT-PROCESSING` | Individually approved payment-processing exception access | **No** |
| `PAG-ENTRA-SECURITY-READER` | Intended holder of the built-in Microsoft Entra Security Reader role | **Yes** |
| `PAG-DEFENDER-SECURITY-OPERATOR` | Intended admin population for later Defender XDR authorization | **No** |
| `PAG-INTUNE-ENDPOINT-ADMIN` | Intended admin population for a custom Microsoft Intune RBAC assignment | **No** |

#### The Entra Role-Assignable Group Needs Special Care

When creating `PAG-ENTRA-SECURITY-READER`, configure:
- **Microsoft Entra roles can be assigned to the group:** Yes.
- **Membership type:** Assigned.

Microsoft requires role assignability to be enabled when the group is created. It cannot be enabled later on an existing group.

For our Defender and Intune `PAG-*` we will leave Entra role assignable set to **No.** 

This is because their permissions will be configured through **Defender XDR Unified RBAC** and **Intune RBAC** respectively, rather than through custom directory roles in Microsoft Entra ID.

A `PAG-*` naming prefix does not automatically confer administrative permissions.

At this stage, we are establishing the groups that will support our privileged-access model.

We have not yet implemented our dedicated administrative identities, Privileged Identity Management, or the intended platform role assignments.

Those configurations will be introduced at their respective implementation stages.

Our SG-PILOT-IDENTITY and payment-processing exception group will also remain Assigned.

We do not want a matching job title to automatically place someone into a pilot programme or grant sensitive exception access.

Membership of these groups will be determined deliberately when the relevant identities and access requirements are introduced.

### 6. Create Our Five Device Groups

Although our current focus is identity implementation, our earlier device identity and provisioning design also established a group structure for corporate devices.

These groups will become important when we reach Microsoft Intune and Windows Autopilot.

Since they are Microsoft Entra security groups, we will establish them alongside our workforce and access groups.

| Device group | Membership type | Job |
|---|---|---|
| `SG-DEVICES-AUTOPILOT-CORPORATE` | Dynamic Device | Devices tagged `CORPORATE` for standard provisioning |
| `SG-DEVICES-WINDOWS-CORPORATE` | Dynamic Device | Active, company-owned, Intune-managed Windows population |
| `SG-DEVICES-PRIVILEGED` | Dynamic Device | Devices classified for the `PAW` provisioning route |
| `SG-DEVICES-WINDOWS-PILOT` | Assigned | Devices explicitly placed in the managed pilot ring |
| `SG-DEVICES-NONCOMPLIANT-TEST` | Assigned | Devices explicitly approved for disruptive compliance testing |

All five groups will use  **Security** group type with **Microsoft Entra roles can be assigned = No**.

For our three dynamic device groups, configure the following membership rules.

**Corporate Autopilot classification — SG-DEVICES-AUTOPILOT-CORPORATE:**

```text
(device.devicePhysicalIds -any (_ -eq "[OrderID]:CORPORATE"))
```

**Privileged workstation classification — SG-DEVICES-PRIVILEGED:**

```text
(device.devicePhysicalIds -any (_ -contains "[OrderID]:PAW"))
```

**Operational corporate Windows devices — SG-DEVICES-WINDOWS-CORPORATE:**

```text
(device.deviceOSType -eq "Windows") -and
(device.deviceOwnership -eq "Company") -and
(device.deviceManagementAppId -eq "0000000a-0000-0000-c000-000000000000") -and
(device.accountEnabled -eq true)
```

Notice why we are maintaining separate groups.

An Autopilot Group Tag describes how we intend a device to be provisioned. It does not establish that the device has already enrolled, is compliant, or is safe to use.

Our operational corporate Windows device group, on the other hand, evaluates device attributes associated with ownership, management, operating system, and enabled status.

For our two Assigned device groups, no dynamic membership rules are required.

We will not manually add any devices during this stage.

When we reach the Windows Autopilot implementation, we will register our first corporate device using the **CORPORATE Group** Tag and validate its resulting dynamic group membership.

For now, we are preparing the group structures that our future device implementation will depend on.

### 7. Confirm the Group Inventory

Having created our workforce, access, privileged-access, and device groups, we should now have the following inventory:

| Population | Dynamic | Assigned | Total |
|---|---:|---:|---:|
| Workforce/access/privileged security groups | 14 | 5 | **19** |
| Device security groups | 3 | 2 | **5** |
| **Original group foundation** | **17** | **7** | **24** |

Return to: **Entra → Identity → Groups → All groups**

Review the groups we have created and confirm that:

- All 24 planned groups are present.

- Their names follow our established naming conventions.

- Each group uses the intended membership type.

- The saved dynamic membership rules match our design.

- PAG-ENTRA-SECURITY-READER is configured as an Entra role-assignable group.

- The remaining groups are not Entra role-assignable.

Remember that we are validating the 24 groups introduced during this stage, not necessarily the total number of groups in the tenant. Any groups identified during our tenant review should be accounted for separately.

At this point, we may notice that our dynamic user groups contain no workforce members.

This is expected because **we have not yet created our eight initial employees**.

An empty dynamic group at this stage is not necessarily evidence of a failed membership rule.

We have established the group configurations, but we will need actual workforce and device identities before we can fully validate their membership behaviour.

> **Validation checkpoint:** Before relying on a dynamic group, inspect its saved expression through **Dynamic membership rules**, Once the relevant identities exist, we can use Validate rules and inspect the group's actual **Members**. 

Dynamic membership processing is asynchronous, so a newly created identity may not appear immediately.

For additional guidance see [Microsoft Learn: Create a dynamic membership group](https://learn.microsoft.com/en-us/entra/identity/users/groups-create-rule).

**A successfully saved membership rule is not the same as a validated membership result.**

### Where this takes us

Our initial group foundation is now established.

We have created the structures that will allow us to organise workforce identities, manage deliberate access requirements, and support future device provisioning.

However, our group foundation does not yet represent a fully implemented access model.

We still need to:

- Create our workforce identities.

- Validate automatic group membership.

- Populate the appropriate Assigned groups.

- Implement licensing, policies, and resource assignments.

- Establish our privileged-access controls.

During User Creation, we will also introduce one additional security group:

**SG-LICENCE-M365-E5**

This will be an Assigned security group with Entra role assignability set to No, bringing our planned group inventory to 25.

We will use it to implement group-based Microsoft 365 E5 licence assignment.

For now, the important distinction remains:

**Groups define the intended population; licences, policies, application assignments, and platform roles define what that population actually receives.**

We are now ready to introduce the first eight Wire Finance employees and see how our dynamic membership rules respond to real identity attributes.

**Next: User Creation — bringing our first eight employees into Microsoft Entra ID and validating their group memberships.**