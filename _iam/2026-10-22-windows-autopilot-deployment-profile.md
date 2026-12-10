---
layout: lesson
title: "Windows Autopilot Deployment Profile"
series: wire-finance
parent: endpoint-device-management-implementation
order: 4
description:
---

Our Enrolment Status Page is now in place, with its initial provisioning and application-blocking settings configured.

But there is another question we need to answer before Olivia receives her workstation:

**How will Windows recognise that this device belongs to Wire Finance, which organisation it should join, and what kind of account Olivia should have on it?**

This is where Windows Autopilot registration and the **Windows Autopilot deployment profile work together**.

Registration associates the device with our organisation, while the deployment profile defines how that device should be provisioned.

The Enrollment Status Page controls provisioning progress and blocking behaviour. The Autopilot deployment profile defines important aspects of the corporate Windows setup experience.

We need both, but they serve different purposes.

### 1. Create Our Corporate Autopilot Profile

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```
Devices
   ↓
Device onboarding
   ↓
Enrollment
   ↓
Windows Autopilot
   ↓
Deployment profiles
```

Depending on the portal layout, you may need to select **Windows** before accessing the enrolment settings.

Under **Deployment profiles**, select:

**Create profile → Windows PC**

Under **Basics**, configure the following:

| Setting | Value |
|---|---|
| Name | `WF_AP_CORPORATE_USER_DRIVEN` |
| Description | Provides the standard Wire Finance user driven Windows Autopilot deployment experience for corporate Windows endpoints using Microsoft Entra Join and automatic Intune enrollment. |
| Convert all targeted devices to Autopilot | No |

For this implementation, we will use the profile name WF_AP_CORPORATE_USER_DRIVEN consistently throughout our deployment.

**Why Are We Not Converting All Targeted Devices to Autopilot?**

Our first Windows device will be explicitly registered with Windows Autopilot using its hardware identity.

During registration, we will apply the CORPORATE Group Tag, which will allow the device to qualify for our corporate Autopilot group.

We are not attempting to automatically register an existing population of Intune-managed devices simply by assigning this deployment profile.

For that reason, we will leave **Convert all targeted devices to Autopilot** set to **No**.

Select **Next** to configure the Windows setup experience.

The original design used a hyphenated profile name, but the name I ultimately saved in Intune uses underscores: **`WF_AP_CORPORATE_USER_DRIVEN`**. That's the name to use throughout the implementation.

### 2. Configure the Windows Out-of-Box Experience

The Windows **Out-of-Box Experience (OOBE)** is the setup process presented when a device is first started or reset into its initial configuration state.

Through our Autopilot deployment profile, we can influence how this experience behaves for our corporate devices.

Under **Out-of-box experience (OOBE)**, configure the following:

| Setting | Wire Finance Configuration |
|---|---|
| Deployment mode | User-Driven |
| Join to Microsoft Entra ID as | Microsoft Entra joined |
| Language (Region) | Operating system default |
| Automatically configure keyboard | Yes |
| Microsoft Software License Terms | Hide |
| Privacy settings | Hide |
| Hide change account options | Hide |
| User account type | Standard |
| Allow pre-provisioned deployment | No |
| Apply device name template | No |

These settings are not arbitrary. Each one contributes to the corporate onboarding experience we intend to establish.

**User-Driven Deployment**

We are selecting **User-Driven** because Olivia will authenticate using her own Wire Finance identity during Windows setup.

This will allow us to observe her initial organisational sign-in, password-change requirements, and any authentication-method registration prompts during the actual deployment.

We are not using an unattended self-deploying configuration or a technician-led pre-provisioning process.

**Microsoft Entra Joined**

Our Wire Finance identity environment is cloud-only.

We have not deployed an on-premises Active Directory domain or domain controllers that our Windows device needs to join.

We will therefore use **Microsoft Entra joined** rather than Microsoft Entra hybrid joined.

This aligns with the device identity and provisioning model established earlier in our design.

**Standard User**

Olivia is a Finance Analyst. She needs access to the resources and applications required to perform her responsibilities, not unrestricted administrative control over her workstation.

By selecting Standard as the user account type, we intend to prevent her onboarding identity from receiving local administrator privileges through the Autopilot deployment process.

This also reinforces our separation between standard workforce identities and privileged administrative access.

When we reach post-deployment validation, we will verify the resulting local administrator membership rather than assume that selecting Standard has established every aspect of our intended administrative boundary.

**Simplifying the Windows Setup Experience**

We will hide the Microsoft Software License Terms, privacy settings, and change-account options where supported.

We will also retain the operating system's default language and enable automatic keyboard configuration.

These settings are intended to reduce unnecessary interaction during Windows setup.

However, they do not remove the requirement for Olivia to authenticate using her organisational identity.

Some OOBE settings also depend on network connectivity or additional tenant configuration. For example, hiding the change-account options requires Microsoft Entra company branding to be configured.

We will observe the actual behaviour during deployment.

Hiding privacy settings can also affect settings such as location services. If Wire Finance later requires location services for an operational purpose, we will manage that requirement through an appropriate configuration policy.

### 3. Why We Are Not Applying a Device Name Template

Earlier in our device design, we established an asset identification convention such as:

```
WF-LT-001
WF-LT-002
WF-LT-003
```
It might seem reasonable to use our Autopilot deployment profile to automatically assign these names to our Windows devices.

However, native Windows Autopilot naming templates support patterns using values such as:

| Variable | Purpose |
|---|---|
| %SERIAL% | Incorporate the device serial number |
| %RAND% | Generate a random numeric value of the specified length |

These templates do not automatically maintain the controlled sequential asset numbering model we designed for Wire Finance.

For that reason, we will configure:

**Apply device name template = No**

Our first virtual machine will represent the corporate asset WF-LT-001, but Windows may use a different computer name during setup.

We will inspect the actual Windows hostname during post-deployment validation and distinguish it from our asset identifier.

| Identifier | Purpose |
|---|---|
| Asset identifier | Identifies the device within our organisational asset inventory |
| Windows hostname | Identifies the computer within the operating system and relevant management services |

**An asset identifier and a Windows hostname serve related purposes, but they do not have to be identical.**

We have established an asset identification convention, but we have not implemented an automated sequential device-naming mechanism.

### 4. Assign the Profile to Our Corporate Autopilot Group

Having configured the deployment experience, we now need to determine which devices should receive it.

Move to **Assignments**.

Under **Included groups**, add:

SG-DEVICES-AUTOPILOT-CORPORATE

We will not target **All devices**, and we will not use SG-PILOT-IDENTITY for this deployment profile.

Our Autopilot profile needs to target the intended corporate device population rather than a population of employee identities.

During Group Creation, we established SG-DEVICES-AUTOPILOT-CORPORATE as a dynamic device security group using the following membership rule:

```text
(device.devicePhysicalIds -any (_ -eq "[OrderID]:CORPORATE"))
```

When we register a device with Windows Autopilot and apply the CORPORATE Group Tag, the corresponding Microsoft Entra device object should qualify for this group.

Our intended provisioning relationship is:

```text
Windows Autopilot device registration
                      ↓
Group Tag: CORPORATE
                      ↓
Dynamic membership evaluation
SG-DEVICES-AUTOPILOT-CORPORATE
                      ↓
Deployment profile assignment
WF_AP_CORPORATE_USER_DRIVEN
                      ↓
Corporate user-driven OOBE
```

Notice how our earlier group design is now becoming part of our practical endpoint implementation.

We are using the same corporate Autopilot device group for two different provisioning configurations:

| Configuration | Assigned group | Purpose |
|---|---|
| WF-ESP-CORPORATE | SG-DEVICES-AUTOPILOT-CORPORATE | Provisioning progress and blocking behaviour
| WF_AP_CORPORATE_USER_DRIVEN | SG-DEVICES-AUTOPILOT-CORPORATE | Corporate Windows onboarding experience |

Both configurations target the same intended device population, but each performs a different function.

At this stage, we are assigning these configurations to a group, not directly to an existing Windows virtual machine.

We have not yet built or registered WF-LT-001.

When we reach Windows Autopilot registration in Lesson 7, we will validate the device's dynamic group membership and confirm that it has received the intended deployment profile.

**Do We Need to Assign Olivia to the Autopilot Device?**

Windows Autopilot also supports associating a specific user with a registered device.

For our initial user-driven deployment, we will not configure that optional association beforehand.

Olivia will authenticate using her Wire Finance account during Windows setup.

Her ability to complete the intended onboarding process will depend on the device-join permissions, automatic MDM enrolment scope, licensing, and applicable authentication requirements we have established.

We should not confuse assigning a deployment profile to a device with assigning an employee to that device.

Review the configuration and select **Create**.

### 5. Verify the Saved Deployment Profile

Return to the Windows Autopilot deployment profiles list.

Our newly created profile should appear with the following information:

| Property | Expected Value | Purpose |
|---|---|
| Name | WF_AP_CORPORATE_USER_DRIVEN |
| Join type | Microsoft Entra joined |
| Assigned | Yes |

![Saved Wire Finance Windows Autopilot deployment profile in Intune showing its name, join type, and assigned status]({{ '/assets/images/active-directory/windows-ap-corporate-user-driven-confirmation.png' | relative_url }})

Open the profile and review its saved properties.

Confirm that the deployment mode, join type, user account type, device naming configuration, and group assignment match our intended design.

![Saved Wire Finance Autopilot profile properties showing user-driven Entra join, Standard user, naming-template choice, and active corporate group assignment]({{ '/assets/images/endpoint-management/wf-ap-corporate-assign-confirmation.png' | relative_url }})

There is an important distinction to understand here.

**Assigned = Yes** on the deployment profile list indicates that the profile has an assignment.

It does not establish that an individual device has received that profile.

When we register our first Windows device, we will inspect its specific Autopilot device record and confirm that:

- Its Profile status is **Assigned**.
- The assigned profile is **WF_AP_CORPORATE_USER_DRIVEN**.
- The profile assignment date is populated.

We will complete these checks before beginning Olivia's corporate provisioning experience.

### Our Configuration Checkpoint

Before moving forward, confirm that our deployment profile reflects the intended configuration.

| Validation Check | Expected Configuration |
|---|---|
| Autopilot deployment profile | WF_AP_CORPORATE_USER_DRIVEN |
| Deployment mode | User-Driven |
| Join type | Microsoft Entra Joined |
| User account type | Standard |
| Pre-provisioning | Disabled |
| Device name template | Disabled |
| Included group | SG-DEVICES-AUTOPILOT-CORPORATE |
| Profile assignment | Configured |
| First Windows VM registration | Not yet |
| Profile assigned to the first device | Not yet validated |
| Olivia's actual Windows sign-in | Not yet performed |

Our corporate Autopilot deployment profile is now in place.

Together with our earlier configurations, we have established:

```
Microsoft Entra Join permissions
              +
Automatic Intune MDM enrolment
              +
Corporate Enrollment Status Page
              +
Corporate Autopilot deployment profile
              ↓
Windows provisioning foundation
```

However, we have not yet completed our cloud-side preparation.

Olivia will need more than a device that joins Microsoft Entra and enrols into Intune.

She also needs the applications required to access organisational resources and perform her everyday responsibilities.

**Where This Takes Us** 

Before building and registering our first Windows virtual machine, we need to prepare our application deployment configurations.

In the next lesson, we will introduce Company Portal and Microsoft 365 Apps into Intune and configure their required application assignments.

We will also return to **WF-ESP-CORPORATE** and finalise its application-blocking configuration:

```
Block required apps: Selected
Selected blocking app: Company Portal
```

Once these configurations are established, we will be ready to begin building our first corporate Windows endpoint.

**Next: Company Portal and Microsoft 365 Apps Deployment — preparing the applications required for our corporate Windows environment.**
---

**Microsoft references:** 
- [Configure Windows Autopilot profiles](https://learn.microsoft.com/en-us/autopilot/profiles) 
- [User-driven Microsoft Entra join: Create and assign the Autopilot profile](https://learn.microsoft.com/en-us/autopilot/tutorial/user-driven/azure-ad-join-autopilot-profile)