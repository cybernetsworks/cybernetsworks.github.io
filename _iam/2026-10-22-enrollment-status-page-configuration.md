---
layout: lesson
title: "Enrollment Status Page Configuration"
series: wire-finance
parent: endpoint-device-management-implementation
order: 3
description: 
---

We have configured who can join Windows devices to our Microsoft Entra tenant and who is within our automatic Intune enrolment scope.

But when Olivia eventually signs in to her new workstation, how will she know whether setup is still running?

And should Windows allow her to start working before the essential provisioning activities have finished?

This is where the **Enrollment Status Page (ESP)** becomes important.

The ESP provides visibility into the provisioning process and allows us to control whether users can access their devices before specified setup requirements have been completed.

For Wire Finance, we will create a custom ESP profile named WF-ESP-CORPORATE.

We are not yet building our Windows device. We are preparing the provisioning experience it will receive when we reach deployment.

### 1. Create the Enrolment Status Page

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```
Devices
   ↓
Device onboarding
   ↓
Enrollment
   ↓
Enrollment Status Page
```

Depending on the portal layout, you may need to select the **Windows** tab and locate **Enrollment Status Page** under Windows Autopilot.

Select **Create** to establish a separate corporate ESP profile rather than modifying the existing default profile.

Under **Basics**, configure the following:

| Field | Value |
|---|---|
| **Name** | `WF-ESP-CORPORATE` |
| **Description** | Corporate Windows Autopilot Enrollment Status Page for the Wire Finance pilot. |

Creating a custom profile allows us to establish a provisioning experience for our intended corporate device population without modifying the default ESP for the entire tenant.

### 2. Configure the Provisioning Experience

Move to **Settings**. 

Here, we need to decide what employees will see during provisioning, how long setup should be allowed to run, and what should happen if an installation fails.

Configure the following settings:

| ESP setting | Selection |
|---|---|
| Show app and profile configuration progress | Yes |
| Show an error when installation takes longer than specified number of minutes | 60 |
| Show custom message when time limit or error occurs | Yes |
| Turn on log collection and diagnostics page for end users | Yes |
| Only show page to devices provisioned by out-of-box experience (OOBE) | Yes |
| Install Windows updates (might restart the device) | No |
| Block device use until all apps and profiles are installed | Yes |
| Allow users to reset device if installation error occurs | No |
| Allow users to use device if installation error occurs | No |
| Block device use until required apps are installed if assigned to the user/device | All — initial setting |

For the custom error message, retain the wording provided in the portal:

> Setup could not be completed. Please try again or contact your support person for help.

![Initial WF-ESP-CORPORATE settings with installation progress, 60-minute timeout, and All required apps selected]({{ '/assets/images/active-directory/esp-initial-all-required-apps.png' | relative_url }})

**Understanding Our Configuration Decisions**

**Show configuration progress — Yes**

Olivia should be able to see that corporate provisioning is taking place rather than being left at an unexplained setup screen.

**Installation timeout — 60 minutes**

This is our initial timeout for the provisioning pilot, not a guarantee that every application will finish installing within an hour.

If provisioning exceeds this limit, we will investigate the underlying cause rather than immediately increasing the timeout.

**Log collection and diagnostics — Yes**

If provisioning fails, we want diagnostic information to be available to support troubleshooting.

An error message tells us that something went wrong. Diagnostic information can help us understand why.

**OOBE-only — Yes**

We want the ESP to focus on the initial device provisioning experience rather than repeatedly appearing whenever another employee signs in to the device for the first time.

**Windows updates during OOBE — No**

For our initial provisioning test, we will avoid introducing the additional Windows update installation and restart stage controlled by this setting.

This does not disable Windows Update or guarantee that no updates occur during setup.

We will establish our ongoing Windows update management configuration separately.

**Allow reset or continued device use on error — No**

If essential provisioning activities fail, we do not want the employee to bypass the failure and begin working on a partially provisioned device.

Instead, IT should investigate the issue and determine the appropriate recovery action.

### 3. Establish Our Initial Application-Blocking Configuration

Our intended Wire Finance provisioning experience is to make Company Portal a blocking application without requiring the entire Microsoft 365 Apps installation to finish before Olivia can access the Windows desktop.

However, we have not yet created Company Portal in Intune.

We cannot select an application that does not exist.

For now, retain All in the required-app blocking selector.

This is an interim configuration that we will revisit during Lesson 5 — Company Portal and Microsoft 365 Apps Deployment.

Once Company Portal exists in Intune, we will return to this profile and make the following adjustment:

```text
Initial ESP configuration
Block required apps: All
                 ↓
Create and assign Company Portal
                 ↓
Finalise ESP configuration                 
Block required apps: Selected
Selected blocking app: Company Portal
```

Microsoft 365 Apps will still be assigned as Required, but its installation will not be an intended blocking requirement for completing ESP.

Required Applications vs Blocking Applications

These are two separate configuration decisions.

| Configuration | What it determines |
|---|---|
| Required application assignment | Whether Intune is instructed to install an application on its targeted users or devices |
| ESP blocking-app selection | Whether ESP must wait for an applicable required application before allowing provisioning to complete |

Adding an application to the ESP blocking list does not deploy that application.

Likewise, assigning an application as Required does not necessarily make it a blocking application when the ESP uses a selected blocking-app list.

For our deployment, the intended outcome will be:

| Configuration | What it determines | Intended ESP behaviour |
|---|---|---|
| Company Portal | Required | Blocking |
| Microsoft 365 Apps | Required | Non-blocking |

We will implement these application assignments and finalise the ESP configuration in Lesson 5.

For now, our initial application-blocking configuration remains set to **All**.

Review the ESP settings and create the profile.

### 4. Assign `WF-ESP-CORPORATE` to Our Autopilot Group

We have now defined our corporate provisioning experience.

However, creating an ESP profile does not automatically make it applicable to our intended corporate devices.

We need to establish its assignment.

Navigate to:

```
Devices
   ↓
Device onboarding
   ↓
Enrollment
   ↓
Enrollment Status Page
   ↓
WF-ESP-CORPORATE
   ↓
Properties
   ↓
Assignments
   ↓
Edit
```

Configure the assignment as follows:

1. Under Included groups, select Add groups.
2. Search for and select SG-DEVICES-AUTOPILOT-CORPORATE.
3. Confirm the group selection.
4. Ensure that no unintended assignment filters or exclusions are configured.
5. Select Review + save, review the configuration, and select Save.

Return to the profile's properties and confirm the saved assignment.

Our expected configuration is:

| Assignment setting | Value |
|---|---|
| Included group | SG-DEVICES-AUTOPILOT-CORPORATE |
| Assignment status | Active |
| Assignment filter | None |
| Excluded groups | None |
| Scope tag | Default |

![Saved ESP assignment showing SG-DEVICES-AUTOPILOT-CORPORATE as an active included group]({{ '/assets/images/endpoint-management/esp-assignment-confirmation.png' | relative_url }})

**Why Are We Targeting This Device Group?**

During Group Creation, we established SG-DEVICES-AUTOPILOT-CORPORATE as a dynamic device security group.

Its membership rule identifies devices registered with the Autopilot Group Tag CORPORATE:

```text
(device.devicePhysicalIds -any (_ -eq "[OrderID]:CORPORATE"))
```
By assigning the ESP profile to this group, we are preparing a consistent provisioning experience for devices that qualify for our corporate Autopilot population.

Notice that we are not assigning the ESP directly to Olivia.

Nor are we assigning it directly to a specific virtual machine that has not yet been created.

Our intended relationship is:

```
WF-ESP-CORPORATE
        ↓
SG-DEVICES-AUTOPILOT-CORPORATE
        ↓
Devices with Group Tag: CORPORATE
        ↓
Corporate provisioning experience
```

When we build and register WF-LT-001 in the upcoming lessons, we will validate its Autopilot classification and dynamic group membership.

For now, we are establishing the policy targeting that the device will depend on.

**Review the ESP Profile Priority**

Return to the Enrollment Status Page profile list.

For our Wire Finance configuration, WF-ESP-CORPORATE appears with Priority 1.

The existing default ESP remains available as the fallback when no applicable custom profile takes precedence.

If multiple custom ESP profiles target the same device population, their priorities help determine which applicable profile is selected. Device-targeted ESP profiles also take precedence over user-targeted profiles.

This is another reason why we need to consider policy targeting and priority rather than assume that every assigned configuration will apply simultaneously.

### 5. Validate Our ESP Configuration

Before moving forward, review the settings we can validate without having an enrolled Windows device.

| Validation Check | Expected Configuration |
|---|---|
| Custom ESP profile | WF-ESP-CORPORATE |
| Target group | SG-DEVICES-AUTOPILOT-CORPORATE |
| Assignment status | Active |
| Profile priority | 1 |
| Progress visibility | Enabled |
| Diagnostics | Enabled |
| Timeout | 60 minutes |
| Device-use blocking | Enabled |
| User reset or bypass on error | Disabled |
| Initial required-app blocking | All |
| Final Company Portal-only blocking | Pending Lesson 5 |
| ESP behaviour on Olivia's device | Not yet tested |

Having confirmed these settings, we have established our initial corporate ESP profile and its intended device assignment.

However, we still need to finalise the blocking-app selection before starting our first Autopilot deployment.

We will also need to observe the actual provisioning experience to determine whether the ESP behaves as intended.

Remember that ESP tracks supported provisioning activities. Its successful completion does not necessarily mean that every Intune policy has finished applying, that every required application is installed, or that the device is compliant.

**A completed Enrolment Status Page is a provisioning milestone, not proof of a fully secured device.**

### Where This Takes Us

Our Enrolment Status Page is now in place.

We have established how provisioning progress should be displayed, how installation failures should be handled, and the initial conditions that must be satisfied before device use is permitted.

But we have not yet defined how Windows should perform its corporate onboarding.

Which join type should the device use?

Should Olivia become a local administrator?

Which devices should receive our corporate deployment configuration?

These decisions belong to the **Windows Autopilot deployment profile.**

While ESP governs the provisioning progress and blocking experience, the Autopilot deployment profile defines important aspects of how the device will be provisioned.

That brings us to our next implementation stage.

**Next: Windows Autopilot Deployment Profile — defining how our corporate Windows devices will be provisioned.**

---

**Microsoft references:** 
- [Set up the Enrollment Status Page](https://learn.microsoft.com/en-us/intune/device-enrollment/windows/setup-status-page) · 
- [User-driven Autopilot: Configure and assign ESP](https://learn.microsoft.com/en-us/autopilot/tutorial/user-driven/azure-ad-join-esp)