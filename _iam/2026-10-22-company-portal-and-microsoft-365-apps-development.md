---
layout: lesson
title: "Company Portal and Microsoft 365 Apps Deployment"
series: wire-finance
parent: endpoint-device-management-implementation
order: 5
description: 
---

We have prepared our device-join and enrolment settings, established WF-ESP-CORPORATE, and assigned our corporate user-driven Windows Autopilot deployment profile.

But providing Olivia with a managed Windows device is only part of the onboarding process.

She also needs the applications required to perform her everyday responsibilities.

Our next question is therefore:

When Olivia receives her corporate workstation, which applications should arrive automatically, and how should we deploy them?

For our initial deployment, we will introduce two application configurations:

- Company Portal as part of our corporate device provisioning baseline.
- Microsoft 365 Apps as part of our pilot user's productivity environment.

We will prepare both configurations in Intune before building our first Windows virtual machine.

### 1. Understanding Our Application Deployment Approach

Although both applications will be deployed through Microsoft Intune, we will target them differently.

| Application | Deployment type | Required assignment | ESP blocking |
|---|---|---|---|
| Company Portal | Microsoft Store app (new), System install | SG-DEVICES-AUTOPILOT-CORPORATE (devices) | Yes — selected blocking app |
| Microsoft 365 Apps - Wire Finance Pilot | Microsoft 365 Apps (Windows 10 and later) | SG-PILOT-IDENTITY (users) | No |

This distinction is deliberate. 

Company Portal forms part of our corporate device baseline. We want it to be available on devices that go through our corporate Autopilot provisioning process.

Microsoft 365 Apps, on the other hand, will be targeted at our approved pilot user.

Although all eight Wire Finance employees have Microsoft 365 E5 licensing, only Olivia currently belongs to SG-PILOT-IDENTITY.

The remaining seven employees will retain their Microsoft 365 service entitlements without receiving this particular Intune application assignment.

This introduces an important distinction:

**Licensing determines which services a user is entitled to use. Application assignments determine which software Intune is instructed to deploy.**

Intune also provides different application assignment options:

| Assignment Type | Purpose |
|---|---|
| Required | Intune attempts to install the application automatically for the targeted population. |
| Available | Eligible users can choose to install the application through Company Portal. |
| Uninstall | Intune attempts to remove the application where the application type and assignment support it. |

For our initial application baseline, we will use Required assignments.

We are not yet introducing self-service application deployments.

### 2. Create Company Portal in Microsoft Intune

Company Portal provides employees with an interface through which they can interact with their organisation's managed application and device environment.

As our endpoint implementation develops, employees will be able to use Company Portal to discover available applications, review device information, and perform supported self-service activities.

For now, we want to establish Company Portal as part of our corporate device provisioning baseline.

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```
Apps
  ↓
All apps
  ↓
Create
```

Under **Select app type**, choose:

**Microsoft Store app (new)**

Select **Select** to continue.

On the **App information** page:

1. Select **Search the Microsoft Store app (new)**.
2. Search for Company Portal.
3. Select the application published by Microsoft Corporation.
4. Confirm the selection.

Review the populated application information and configure the following:

| Field | Wire Finance Configuration |
|---|---|
| Name | Company Portal |
| Publisher | Microsoft Corporation |
| Package identifier | 9WZDNCRFJ3PZ (populated by the Store picker) |
| Installer type | UWP (populated automatically) |
| Install behavior | System |
| Category | No category selected |
| Show as a featured app | No |

The package identifier, installer type, description, and other application information should be populated through the Microsoft Store integration.

We do not need to manually download or upload an installation package.

![Company Portal app information with System install behavior selected]({{ '/assets/images/active-directory/company-portal-system-install.png' | relative_url }})

**Why Are We Selecting System?**

Our objective is to deploy Company Portal as part of the corporate device provisioning process.

Selecting System allows Company Portal to be installed in the device context, rather than depending on the employee initiating a personal application installation.

This aligns with our decision to target the corporate Autopilot device population.

Company Portal will therefore form part of our intended device baseline, regardless of which approved employee eventually uses that corporate device.

### 3. Assign Company Portal as Required

Select **Next**, review the **Scope tags** stage, and continue to Assignments.

Under **Required**, select **Add group** and add:

SG-DEVICES-AUTOPILOT-CORPORATE

Configure the assignment using the following settings:

| Assignment option | Value |
|---|---|
| Group mode | Included |
| Group | SG-DEVICES-AUTOPILOT-CORPORATE |
| Assignment filter | None |
| Installation deadline | As soon as possible |
| Restart grace period | Disabled |
| Available for enrolled devices | No assignment |
| Uninstall | No assignment |

![Company Portal Required assignment to the corporate Autopilot device group]({{ '/assets/images/active-directory/company-portal-required-assignment.png' | relative_url }})

Select **Next** → **Review + create → Create**.

Once the application has been created, return to:

```
Apps
  ↓
All apps
  ↓
Company Portal
  ↓
Properties
  ↓
Assignments
```

Confirm that our corporate Autopilot device group appears under the Required assignment.

![Company Portal Required assignment to the corporate Autopilot device group]({{ '/assets/images/active-directory/company-portal.png' | relative_url }})

Our intended application deployment relationship is now:

```
Company Portal
      ↓
Required assignment
      ↓
SG-DEVICES-AUTOPILOT-CORPORATE
      ↓
Corporate Autopilot devices
```

Notice that we are targeting our corporate provisioning population rather than assigning Company Portal directly to Olivia.

The application and its assignment are now in place, but we have not yet built or registered our first Windows device.

We will validate the actual installation during our Autopilot deployment.

### 4. Create Our Microsoft 365 Apps Baseline

Company Portal provides an interface into our managed endpoint environment, but Olivia also needs the productivity applications required for her role as a Finance Analyst.

Rather than asking her to install each application manually, we will prepare a managed Microsoft 365 Apps deployment through Intune.

Return to:

```
Apps
  ↓
All apps
  ↓
Create
```

From the application type selector, choose:

**Microsoft 365 Apps → Windows 10 and later**

Depending on the portal layout, this option may appear under the Windows application category.

Under App suite information, configure the following:

| Field | Value used |
|---|---|
| Suite name | Microsoft 365 Apps - Wire Finance Pilot |
| Description | Microsoft 365 Apps for Windows 10 and later |
| Publisher | Microsoft |
| Category | Productivity |
| Featured app | No |

![Microsoft 365 Apps suite information for the Wire Finance pilot]({{ '/assets/images/active-directory/m365-apps-suite-information.png' | relative_url }})

**Select Our Productivity Applications**

Under **Configure app suite**, select **Configuration designer**.

For our initial productivity baseline, select the following six applications:

- Microsoft Word
- Microsoft Excel
- Microsoft PowerPoint
- Microsoft Outlook
- Microsoft OneNote
- Microsoft Teams

We will leave Access, Publisher, and Skype for Business unselected where these options are available.

Our objective is to introduce the productivity applications required for our initial deployment rather than install every available Microsoft application.

**Configure the Application Suite**

Continue with the following settings:

| Configuration | Wire Finanace Selection |
|---|---|
| Architecture | 64-bit |
| Default file format | Office Open XML Format |
| Update channel | Current Channel |
| Remove other versions | Yes |
| Version to install | Latest |
| Shared computer activation | No |
| Accept Microsoft Software License Terms for users | Yes |
| Install background service for Microsoft Search in Bing | Yes (left enabled in this pilot) |
| Languages | No additional language explicitly selected |

![Earlier Microsoft 365 Apps configuration before correcting the app selection and update channel]({{ '/assets/images/active-directory/m365-apps-initial-settings-before-correction.png' | relative_url }})

**Architecture — 64-bit**

Our intended Windows 11 environment supports 64-bit applications. We will use the 64-bit Microsoft 365 Apps installation for this deployment.

**Update channel — Current Channel**

For our initial pilot, we want to evaluate the productivity applications using Microsoft's Current Channel.

The update channel determines the feature-update release cadence for Microsoft 365 Apps.

As our environment grows, we may introduce a more structured application update strategy based on organisational requirements.

**Remove other versions — Yes**

This setting helps address compatibility with existing MSI-based Office installations.

Because we are preparing a fresh Windows 11 virtual machine, we do not expect an existing Office installation to be present.

In an established production environment, however, we would assess the impact of removing existing Office versions before deploying this configuration.

**Shared computer activation — No**

Our first corporate workstation is intended for an individual employee.

We are not establishing a shared workstation, Remote Desktop Services environment, or another shared-computer deployment scenario.

For that reason, shared computer activation is not required for our initial implementation.

**Additional languages**

We are not introducing additional language requirements for this application baseline. The installation will use the applicable default language behaviour.

### 5. Assign Microsoft 365 Apps to Our Pilot Users

Move to **Assignments.**

Under **Required**, add:

SG-PILOT-IDENTITY

We will not assign this application suite to All users.

We will also leave the Available and Uninstall assignment categories unconfigured.

![Microsoft 365 Apps Required assignment to SG-PILOT-IDENTITY]({{ '/assets/images/active-directory/m365-apps-required-assignment.png' | relative_url }})

Select **Next → Review + create → Create**.

Once the application suite has been created, return to:

```
Apps
  ↓
All apps
  ↓
Microsoft 365 Apps - Wire Finance Pilot
  ↓
Properties
```

Review the application suite configuration and confirm that SG-PILOT-IDENTITY appears under its Required assignment.

**Why Are We Targeting a User Group?**

Company Portal is part of our corporate device baseline.

Microsoft 365 Apps represents a productivity requirement associated with our approved pilot user.

By keeping these assignments separate, we can expand or modify either deployment without unnecessarily changing the other.

At this stage, our application targeting looks like this:

```
Company Portal
      ↓
Required — device-based assignment
      ↓
SG-DEVICES-AUTOPILOT-CORPORATE


Microsoft 365 Apps
      ↓
Required — user-based assignment
      ↓
SG-PILOT-IDENTITY
      ↓
Olivia Carter
```

Olivia is currently the only employee receiving our pilot-targeted Microsoft 365 Apps assignment.

The other seven employees remain licensed, but they are outside this particular deployment scope.

When we are ready to expand the productivity application rollout, we can review its targeting independently of our initial device provisioning baseline.

### 6. Finalise Our Enrolment Status Page Configuration

We have now created both application configurations, but there is one outstanding dependency from Lesson 3.

When we initially created WF-ESP-CORPORATE, we selected **All** required applications as blocking applications because Company Portal did not yet exist in Intune.

Now that Company Portal has been created and assigned, we can finalise our intended ESP configuration.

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
Settings
   ↓
Edit
```

Leave our existing ESP settings unchanged, including:

| Existing Setting | Value |
|---|---|
| Installation timeout | 60 minutes |
| Show app and profile configuration progress | Yes |
| Log collection and diagnostics | Yes |
| Block device use until all apps and profiles are installed | Yes |
| Allow users to reset device on error | No |
| Allow users to use device on error | No |

Locate the setting:

**Block device use until required apps are installed if they're assigned to the user/device**

Configure the following:

1. Change **All** to **Selected**.
2. Select **Select apps**.
3. Search for and select **Company Portal**.
4. Confirm the application selection.
5. Verify that Company Portal is the only application in the Blocking apps list.
6. Set **Only fail selected blocking apps in technician phase** to **Yes**.
7. Select **Review + save → Save**.

Reopen the ESP settings and confirm that the intended blocking application selection has been saved.

![Final Enrollment Status Page blocking app selection: Company Portal only]({{ '/assets/images/active-directory/esp-final-company-portal-blocker.png' | relative_url }})

**Understanding the Technician-Phase Setting**

The **Only fail selected blocking apps in technician phase** setting relates to Windows Autopilot pre-provisioning.

In that deployment approach, a technician can prepare certain aspects of a device before it is handed to the employee.

Our current deployment uses the user-driven Autopilot approach, with pre-provisioning disabled.

Although we have selected Yes to match our intended ESP configuration, we will not be exercising the technician phase during this deployment.

**Why Are We Blocking Only on Company Portal?**

Our objective is to establish a manageable initial provisioning experience without unnecessarily delaying Olivia's access to the Windows desktop.

Company Portal is part of our essential corporate device baseline, so we want ESP to wait for its installation.

Microsoft 365 Apps remains a Required application assignment, but we do not intend its complete installation to become a condition for leaving ESP.

| Application | Required Assignment | ESP blocking |
|---|---|---|
| Company Portal | Yes | Yes |
| Microsoft 365 Apps | Yes | No|

Microsoft 365 Apps may continue installing after initial provisioning has completed.

Microsoft also documents potential installation-concurrency issues when the native Microsoft 365 Apps deployment is tracked during ESP alongside certain Win32 application installations.

Our selected blocking-app configuration avoids intentionally making the full Microsoft 365 Apps suite an ESP completion requirement.

However, it does not guarantee that application installations cannot encounter other problems.

We will observe the actual application deployment behaviour during Olivia's provisioning and post-deployment validation.

Remember the distinction we established during Lesson 3:

**A Required assignment instructs Intune to deploy an application. An ESP blocking-app selection determines whether ESP waits for that applicable application to install.**

### 7. Validate Our Application Deployment Configuration

Before building our first Windows device, review the application configurations and assignments we have established.

| Validation Check | Expected Configuration |
|---|---|
| Company Portal application | Created |
| Application type | Microsoft Store app (New) |
| Company Portal install behavior | System |
| Company Portal Required assignment | SG-DEVICES-AUTOPILOT-CORPORATE |
| Microsoft 365 Apps suite | Created |
| Selected productivity applications | Six |
| Microsoft 365 Apps update channel | Current Channel |
| Microsoft 365 Apps Required assignment | SG-PILOT-IDENTITY |
| Current Microsoft 365 Apps pilot user | Olivia Carter |
| ESP required-app blocking | Selected |
| Selected blocking application | Company Portal only |
| Actual application installation | Not yet validated |

We have now completed our initial application deployment configuration and resolved the outstanding ESP dependency.

However, we have not yet observed either application installing on a corporate Windows device.

During post-deployment validation, we will examine the application installation status in Intune and verify the applications available on Olivia's workstation.

**Our Cloud-Side Preparation Is Complete**

Throughout the previous lessons, we have gradually established the components required for our first corporate Windows deployment.

```
Intune administrative-access configuration
                  ↓
Microsoft Entra device-join permissions
                  ↓
Automatic Intune MDM enrolment
                  ↓
Corporate Enrollment Status Page
                  ↓
Windows Autopilot deployment profile
                  ↓
Required application assignments
                  ↓
Final ESP blocking-app configuration
                  ↓
Ready to prepare our first Windows device
```

Until now, we have been preparing the environment that will manage and provision our corporate endpoint.

It is now time to introduce the endpoint itself.

We will build our first Windows 11 virtual machine in Oracle VirtualBox, associate it with our planned asset identifier WF-LT-001, and prepare it for Windows Autopilot registration.

We will preserve the Windows Out-of-Box Experience rather than complete the normal personal device setup.

**Next: Building Our First Windows 11 Virtual Machine — preparing Olivia Carter's first corporate endpoint.**

---

**Microsoft references:** 
- [Add the Windows Company Portal app](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-company-portal-autopilot) 
- [Deploy Microsoft 365 Apps to Windows](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-microsoft-365-windows) 
- [Configure the Enrollment Status Page](https://learn.microsoft.com/en-us/intune/device-enrollment/windows/setup-status-page)