---
layout: lesson
title: "User Creation"
series: wire-finance
parent: entra-id-implementation
order: 4
description: "Create and validate Wire Finance's first eight Microsoft Entra workforce identities, including employee IDs, authoritative attributes, pilot group assignments and group-based Microsoft 365 E5 licensing."
---

Having a well-designed identity and group model is one thing. Giving real employees identities that follow it is another.

In the previous stage, we established our initial foundation of 24 security groups, including the dynamic membership rules that will organise our workforce.

We now need to introduce the employees whose identity attributes will determine those memberships.

Although Wire Finance has a designed workforce of 25 employees, we will begin our implementation with eight employees representing different departments and responsibilities across the organisation.

This gives us a manageable population through which we can validate our identity standards, dynamic group memberships, and licensing model.

From these eight employees, we will select **Olivia Carter as our initial pilot user.**

The remaining seven employees will form part of our standard workforce without participating in the initial pilot.

This distinction is important because introducing employees into our directory and selecting employees for a controlled deployment are two separate activities.

### 1. Creating Our Workforce Identities

Open the [Microsoft Entra admin center](https://entra.microsoft.com/) and navigate to:

**Users → All users → New user → Create new user**

The user creation wizard consists of four stages:

`Basics → Properties → Assignments → Review + create`

Under **Basics**, we will define the user's sign-in name, display name, and initial password settings.

| Field | Wire Finance setting |
|---|---|
| User principal name | `firstname.lastname@<your-tenant-domain>` |
| Display name | The employee's full name, e.g. `Jordan Lee` |
| Mail nickname | Derived from the sign-in name |
| Password | **Auto-generate password** selected |
| Account enabled | **Yes** — checked |

As established during our tenant review, we will use our tenant's existing `onmicrosoft.com` domain for this deployment.

Our intended custom company domain remains a future implementation activity.

![Initial Microsoft Entra user creation screen]({{ '/assets/images/active-directory/user-creation-basics-initial.png' | relative_url }})

*Figure: The initial Basics screen. This is an in-progress screenshot, not the completed account: I had entered `jordan.lee`, but the display name still needed to be corrected from `Jordan` to `Jordan Lee`.*

This is a useful reminder to check both the sign-in name and the display name before creating an account.

Ensure that **Account enabled** remains checked for our active employees.

We would disable an account only where there is a deliberate operational or security requirement, such as pre-staging an identity before an employee's start date, processing a leaver, or responding to a security incident.

The automatically generated password is a temporary credential and must be handled securely. We will explore the initial authentication experience when we reach our pilot user's device onboarding.

### 2. Populate the Attributes Our Groups Depend On

Move to the **Properties** tab.

Here, we will populate the identity attributes established in our IAM design.

These values are not simply directory profile information. Several of them directly influence the dynamic membership rules we configured in the previous stage.

Using Olivia Carter as an example, her identity properties will be:

| Property | Value |
|---|---|
| First name / Last name | `Olivia` / `Carter` |
| Display name | `Olivia Carter` |
| Department | `Finance` |
| Job title | `Finance Analyst` |
| Company name | `Wire Finance` |
| Employee ID | `WF-EMP-006` |
| Employee type | `Employee` |
| User type | `Member` |
| Account enabled | `Yes` |

**Attribute consistency matters.**

Finance Analyst and Financial Analyst may sound interchangeable, but our dynamic membership rules will not treat them as the same value.

The same applies to Wire Finance and Wire Financials.

An incorrect attribute could prevent an employee from becoming a member of the intended department or role group.

This is why maintaining accurate identity data is an important part of access management.

**Establishing Our Employee Identifiers**

Alongside our user naming convention, we have established a permanent workforce identification standard:

`WF-EMP-###`

Unlike an employee's name, department, or job title, this identifier should remain consistent throughout their employment lifecycle.

Each employee receives a unique identifier that must not be reassigned to another employee after they leave.

We will use the following records when creating our initial eight workforce identities:

| Employee ID | Employee | Department | Exact job title |
|---|---|---|---|
| `WF-EMP-001` | Jordan Lee | IT | Head of Security Operations |
| `WF-EMP-002` | Alex Morgan | IT | IT Administrator |
| `WF-EMP-003` | Taylor Reed | IT | SOC Analyst |
| `WF-EMP-004` | Casey Ng | IT | Deployment/Support Engineer |
| `WF-EMP-005` | Maya Patel | HR | HR Manager |
| `WF-EMP-006` | Olivia Carter | Finance | Finance Analyst |
| `WF-EMP-007` | Ethan Brooks | Operations | Operations Specialist |
| `WF-EMP-008` | Noah Williams | Sales | Sales Representative |

![Microsoft Entra employment identity fields]({{ '/assets/images/active-directory/user-creation-employment-fields.png' | relative_url }})

*Figure: The Properties area containing employment-related fields, including Employee ID, Employee type, hire date, office location, and manager.*

Set **Employee type = Employee** for all eight workforce identities.

For now, we will leave hire date and manager blank because we have not established the corresponding HR records or reporting relationships.

In a real organisation, these values would normally come from an authoritative workforce data source rather than being invented by an identity administrator.

### 3. Assign Pilot Membership Without Granting Administrative Permissions

Move to the **Assignments** tab.

In our previous implementation stage, we established **SG-PILOT-IDENTITY** as an Assigned security group.

Unlike our dynamic workforce groups, this group requires deliberate membership assignment.

Before adding anyone, we need to consider its purpose.

**Defining Our Initial Pilot Scope**

A pilot allows us to introduce new configurations to a controlled population before expanding them across the organisation.

By limiting the initial scope, we can observe authentication behaviour, evaluate policy effectiveness, investigate unexpected issues, and reduce the impact of configuration mistakes.

For Wire Finance, we will use Olivia Carter as our initial pilot user.

She will represent a standard business employee who needs to access organisational resources from a corporate-managed device without requiring administrative privileges.

Our initial population will therefore be organised as follows:


Initial Wire Finance Workforce
           (8 Employees)
                 │
        ┌────────┴────────┐
        ↓                 ↓
   Pilot User       Outside Pilot Scope
   Olivia Carter       7 Employees

The other seven employees will still receive their standard workforce identities, appropriate dynamic memberships, and Microsoft 365 E5 licensing.

They will not receive configurations solely through SG-PILOT-IDENTITY unless we deliberately expand the pilot later.

**Being part of our initial workforce does not automatically make someone a pilot user.**

**Configure User Assignments**

Use the following assignment settings when creating the eight employees:

| Assignment field | Selection |
|---|---|
| Groups | `SG-PILOT-IDENTITY` |
| Microsoft Entra roles | **None** |
| Administrative unit | **None** |

`SG-PILOT-IDENTITY` is an **Assigned** security group.

For Olivia, select SG-PILOT-IDENTITY under Groups.

For the remaining seven employees, leave group assignments empty during user creation.

Do not attempt to manually assign users to:

- SG-BASE-ALL-STAFF

- SG-DEPT-*

- SG-ROLE-*

These groups use dynamic membership rules and will evaluate the attributes we have configured.

If the expected membership does not appear, we need to investigate the identity attributes or membership rules rather than bypassing our design.

It is equally important that Jordan, Alex, Taylor, and Casey receive **no administrative roles through their standard employee identities**.

Their job titles describe their organisational responsibilities; they do not automatically justify elevated directory permissions.

Our separate adm-* privileged identities and Privileged Identity Management controls will be implemented later.

Select **Review + create**, inspect the configuration, and create the user.

Repeat the process until all eight workforce identities have been established.

### 4. Prepare Our Users for Licensing

Having created our workforce identities, we now need to prepare them for Microsoft 365 service licensing.

An important attribute at this stage is **Usage location**.

Navigate to:

Entra ID
   ↓
Users
   ↓
All users
   ↓
Select user
   ↓
Edit properties

Review and configure the following values for all eight employees:

| Property | Selected value |
|---|---|
| Usage location | **United Kingdom** (`GB`) |
| Country or region | **United Kingdom** |

Where bulk editing is available, we can update the relevant users together.

Otherwise, configure each identity individually.

Although these properties may appear similar, they serve different purposes.

**Usage location** identifies the location used when determining Microsoft service availability and licensing eligibility.

Country or region is part of the user's profile information.

Configuring the country or region field is not a substitute for configuring Usage location.

We will leave unnecessary address fields blank.

With these values established, our workforce identities are ready for the licensing stage.

### 5. Assign Microsoft 365 E5 Through a Dedicated Security Group

We could assign Microsoft 365 E5 individually to each of our eight employees.

However, doing so would introduce unnecessary administrative effort and make licensing more difficult to manage consistently as our organisation grows.

Instead, we will implement group-based licensing through a dedicated security group.

Return to:

Entra ID
   ↓
Groups
   ↓
All groups
   ↓
New group

Create the following group:

| Setting | Value |
|---|---|
| Group type | `Security` |
| Group name | `SG-LICENCE-M365-E5` |
| Membership type | **Assigned** |
| Microsoft Entra roles can be assigned | **No** |
| Description | Assigns Microsoft 365 E5 licensing to approved Wire Finance standard workforce identities |
| Members | All eight standard pilot users |

This brings our planned Wire Finance security group inventory from 24 to 25.

Why Assigned Rather Than Dynamic Membership?

Our current subscription provides 25 Microsoft 365 E5 licence seats.

By using Assigned membership, we retain deliberate control over which identities receive a licence.

As our organisation grows, we could evaluate a carefully designed dynamic licensing model based on approved eligibility requirements.

For now, explicit membership gives us a straightforward way to manage our available licensing capacity.

Notice that we are keeping licensing separate from pilot participation:

SG-LICENCE-M365-E5
        │
        └── All 8 standard employees
            Microsoft 365 E5 entitlement

SG-PILOT-IDENTITY
        │
        └── Olivia Carter
            Controlled pilot population

An employee does not need to participate in a pilot to receive the Microsoft 365 services required for their everyday responsibilities.

Assign the Subscription to the Group

Open the [Microsoft 365 admin center](https://admin.microsoft.com/) and navigate to:

Billing
   ↓
Licenses
   ↓
Microsoft 365 E5
   ↓
Groups
   ↓
Assign licenses

Select SG-LICENCE-M365-E5 and assign Microsoft 365 E5.

For our initial implementation, we will leave the available E5 service plans enabled.

Once the assignment is complete, the licensing group becomes the mechanism through which our approved workforce identities receive their Microsoft 365 E5 entitlement.

See Microsoft's [group-based licensing walkthrough](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-tutorial#assign-licenses) for additional guidance.

After saving, inspect the licensed users and the product's **Errors & issues** area.

We should not assume that selecting **Assign** means every account has received its licence successfully.

### 6. Validate Our Workforce Identities

We have now created our eight workforce identities, configured their attributes, established our initial pilot membership, and assigned Microsoft 365 E5 through a dedicated security group.

Before moving forward, we need to verify that these configurations produce the intended results.

Navigate to:

Entra ID
   ↓
Users
   ↓
All users
   ↓
Select employee

For each employee, review:

- Group memberships

- Assigned licences

- Assigned roles

**Validate Olivia's Identity**

As our designated pilot user, Olivia is an important validation case.

Based on the attributes and assignments we have configured, we expect her to receive the following five Wire Finance security group memberships:

| Group | Membership method | Result |
|---|---|---|
| `SG-BASE-ALL-STAFF` | Dynamic | Present |
| `SG-DEPT-FINANCE-USERS` | Dynamic | Present |
| `SG-ROLE-FINANCE-ANALYST` | Dynamic | Present |
| `SG-PILOT-IDENTITY` | Assigned | Present |
| `SG-LICENCE-M365-E5` | Assigned | Present |

We also expect Olivia to have one Microsoft 365 E5 licence and no administrative directory roles.

![Olivia identity and licence count]({{ '/assets/images/active-directory/olivia-identity-licence-overview.png' | relative_url }})

![Olivia's actual group memberships]({{ '/assets/images/active-directory/olivia-group-membership-review.png' | relative_url }})

#### Validate an Employee Outside the Pilot

Validating Olivia alone is not sufficient 

We also need to confirm that our pilot membership has not unintentionally extended to other employees.

Using Ethan Brooks from Operations as an example, his expected security group memberships are:

| Group | Membership method | Result |
|---|---|---|
| `SG-BASE-ALL-STAFF` | Dynamic | Present |
| `SG-DEPT-OPERATIONS-USERS` | Dynamic | Present |
| `SG-ROLE-OPERATIONS-SPECIALIST` | Dynamic | Present |
| `SG-LICENCE-M365-E5` | Assigned | Present |

Unlike Olivia, Ethan should have four intended Wire Finance security group memberships.

He should still receive his Microsoft 365 E5 licence without participating in our initial pilot.

This comparison allows us to validate the distinction between standard workforce membership and deliberately assigned pilot participation.

Finally, open SG-PILOT-IDENTITY directly and inspect its Members.

At this stage, **Olivia Carter** should be its only member.

#### Check for unexpected access as well as missing access.

**Troubleshooting Dynamic Membership**

If an expected dynamic membership is missing, begin by reviewing the relevant identity attributes:

- companyName

- department

- jobTitle

- userType

- accountEnabled

Next, inspect the group's **Dynamic membership rules** and use **Validate rules** to evaluate the relevant identity.

Dynamic membership processing is asynchronous, so a newly created user may not appear in the expected group immediately.

Do not modify a correctly configured membership rule simply because processing has not yet completed.

For further guidance, see [Microsoft's rule-validation instructions](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-rule-validation).

### What We Have Established

Having completed the implementation and validation checks, our expected identity foundation is:

| Component | Implementation Outcome
|---|---|---|
| Standard workforce identities | 8 enabled employee accounts |
| Employee identifiers | 8 unique workforce IDs |
| Dynamic workforce memberships | Company, department, and role groups |
| Initial pilot population | Olivia Carter |
| Microsoft 365 E5 licensing | All 8 standard employees through group-based licensing |
| Wire Finance security groups | 25 |
| Administrative roles on standard accounts | None |

We have established our initial workforce, but several parts of our IAM design are still outstanding.

We have not yet created our dedicated `adm-*` privileged identities, implemented Privileged Identity Management, or configured our planned authentication and access controls.

Self-Service Password Reset also remains a separate implementation activity.

For now, we will avoid signing Olivia into another computer simply to prepare her account.

We want to observe her initial sign-in and authentication experience through the actual corporate device onboarding journey when we reach the endpoint implementation stage.

Our standard workforce identities are now ready to support the next stage of our IAM implementation.

**Next: Administrative Access — establishing dedicated privileged identities and separating everyday workforce access from administrative responsibilities.**