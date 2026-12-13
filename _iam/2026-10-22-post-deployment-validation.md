---
layout: lesson
title: "Post-Deployment Validation"
series: wire-finance
parent: endpoint-device-management-implementation
order: 9
description:
---

Olivia Carter has successfully progressed through our first Windows Autopilot deployment and reached a usable Windows desktop.

Company Portal has installed, recognised her device, and reported that it can access company resources. Our productivity applications have also begun arriving through Intune.

But before we consider expanding our deployment or introducing endpoint security policies, we need to answer an important question:

**Does the resulting device state reflect the architecture and configurations we intended to implement?**

Reaching the Windows desktop demonstrates that our initial provisioning process has succeeded. Post-deployment validation allows us to investigate the resulting identity, management, authentication, application, and administrative-access configurations.

Throughout this lesson, we will distinguish between three types of evidence:

| Evidence type | Meaning |
|---|---|
| AAdministrative verification | Information confirmed through Microsoft Entra, Intune, or Windows Autopilot |
| Endpoint verification | Information confirmed directly on the running Windows workstation |
| Outstanding verification | Information that still requires investigation or supporting evidence |

This will establish our reference point before introducing BitLocker, Microsoft Defender for Endpoint, device compliance, and Conditional Access.

### 1. Identify Our Corporate Workstation

During our deployment, Windows generated a computer name different from our original asset identifier.

Before investigating the device across our administrative platforms, we need to establish which identifiers we are working with.

Our test machine has two names with different purposes:

| Reference | Value |
|---|---|
| Corporate asset identifier | WF-LT-001 |
| Oracle VirtualBox VM name | WF-LT-001 |
| Windows hostname | DESKTOP-QDSCPUK |
| Assigned employee | Olivia Carter |
| Department | Finance |
| Autopilot Group Tag | CORPORATE |
| Autopilot deployment profile | WF_AP_CORPORATE_USER_DRIVEN |

As established during our Autopilot profile configuration, we deliberately disabled the device name template.

We will therefore search for DESKTOP-QDSCPUK when locating our Windows workstation in the relevant managed-device records.

However, a computer name alone is not sufficient to establish that records across different services refer to the same device.

Where available, we will also compare their associated device identifiers.

### 2. Verify the Windows Autopilot Registration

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
Devices
```

Locate our registered VirtualBox device and inspect its registration details.

![VirtualBox Autopilot record showing the CORPORATE group tag and assigned profile]({{ '/assets/images/active-directory/wf-autopilot-profile-assigned.png' | relative_url }})

Our original verification confirmed that the device remained registered with Windows Autopilot, with the CORPORATE Group Tag and an assigned deployment profile.

Now that Olivia has completed provisioning, open the individual device record and review the following:

| Property | Expected result |
|---|---|
| Manufacturer | innotek GmbH |
| Model | VirtualBox |
| Group Tag | CORPORATE |
| Profile status | Assigned |
| Assigned profile | WF_AP_CORPORATE_USER_DRIVEN |
| Enrollment state | Enrolled |
| Associated Intune device | Corresponding managed-device record |

Select the record for the VirtualBox device and inspect its Group Tag and profile assignment.

![VirtualBox Autopilot record showing the CORPORATE group tag and assigned profile]({{ '/assets/images/endpoint-management/wf-autopilot-profile-assigned.png' | relative_url }})

The earlier screenshot confirms registration and profile assignment, but it does not directly show all the updated post-enrolment properties.

We therefore need to capture those additional details before considering the Autopilot-to-Intune association fully validated.

### 3. Verify the Intune Managed-Device Record

Having confirmed that our device is recognised by Windows Autopilot, we need to verify that it has established its management relationship with Microsoft Intune.

Navigate to:

```
Devices
   ↓
All devices
```

Search for:

DESKTOP-QDSCPUK (Name might be different for yours)

Our original deployment produced the following managed-device record:

![Intune Windows device list showing corporate ownership, management, compliance label and Olivia as primary user]({{ '/assets/images/active-directory/wf-intune-managed-device.png' | relative_url }})

The available evidence confirms:

| Device Property | Observed Result |
|---|---|
| Device name | DESKTOP-QDSCPUK |
| Managed by | Intune |
| Ownership | Corporate |
| Primary user | Olivia Carter |
| Operating system | Windows |
| Compliance label | Compliant 



This confirms that our virtual workstation has been recognised as a corporate-owned, Intune-managed Windows device associated with Olivia.

**Understanding the Primary User**

The Intune primary user identifies the user associated with the managed device.

In our deployment, this should be Olivia Carter, who completed the user-driven Autopilot provisioning process.

However, being the primary user does not automatically make Olivia a local administrator.

Device ownership, primary-user association, and local administrative permissions are separate considerations.

We will verify her local administrative access later in this lesson.

**Verify the Device's Last Check-In**

Open the individual managed-device record and review its Overview and Properties.

Locate the Last check-in information.

This helps us establish whether the device has recently communicated with Intune.

The timestamp in our original screenshot is truncated, so we cannot use that screenshot alone to confirm that the device's management connection is current.

If the virtual machine has been powered off since deployment, start it and confirm that it has internet connectivity.

Where necessary, initiate a device synchronisation through Intune or through the Windows work-account management settings.

Refresh the managed-device record and confirm that the check-in information has updated.

Before deploying endpoint security policies, we want to establish that our device is available to receive and report on those configurations.

**Why Is Our Device Already Showing as Compliant?**

There is an important observation in our managed-device record.

Intune currently reports the device as Compliant, even though we have not yet implemented our intended Windows compliance policy or completed our endpoint security baseline.

How is that possible?

Intune includes a tenant-wide compliance setting named:

**Mark devices with no compliance policy assigned as**

Depending on its configuration, devices without an applicable compliance policy can be reported as compliant.

We will investigate the actual tenant setting and applicable compliance policies during our dedicated compliance implementation.

For now, the Compliant label does not establish that we have successfully implemented:

BitLocker encryption.

Microsoft Defender for Endpoint onboarding.

Windows Firewall policies.

Attack-surface reduction rules.

Our intended Windows compliance requirements.

Device-based Conditional Access enforcement.

**A compliance status is meaningful only when we understand the requirements against which the device has been evaluated.**

### 4. Validate the Microsoft Entra Device Join

Intune confirms that our workstation is managed, but we also need to independently verify its organisational device identity.

Sign in to WF-LT-001 using Olivia's organisational account and open Command Prompt.

Run:

```
dsregcmd /status
```

This command displays information about the Windows device's registration, join, and organisational authentication state.

Under Device State, we expect the following:

```
AzureAdJoined : YES
DomainJoined  : NO
```

These values would confirm that Windows is Microsoft Entra joined without being joined to an on-premises Active Directory domain.

This aligns with our cloud-only Wire Finance device identity model.

Although the command retains the older AzureAdJoined terminology, it refers to the Microsoft Entra join state.

**Examine the Device Details**

Within the command output, locate the Device Details and Tenant Details sections.

Review the following where available:

| Property | What we want to establish |
|---|---|
| DeviceId | The device identifier associated with its Microsoft Entra identity |
| DeviceAuthStatus | Whether the device identity is present and enabled in Microsoft Entra, where this check is available |
| TenantId | Whether the device belongs to our intended Wire Finance tenant |
| DeviceAuthStatus | The associated organisational tenant |

We can also inspect the following value under SSO State:

```
AzureAdPrt : YES
```

When present in Olivia's user context, this indicates that she has a Microsoft Entra Primary Refresh Token (PRT), which supports organisational single sign-on.

This is an additional authentication-related check, not a replacement for validating device join or management.

**Compare the Device with Its Microsoft Entra Record**

Open the [Microsoft Entra admin center](https://entra.microsoft.com/) and navigate to:

```
Entra ID
   ↓
Devices
   ↓
All devices
```

Search for:

DESKTOP-QDSCPUK

Open the corresponding device record and verify:

| Property | Expected Result |
|---|---|
| Device name | DESKTOP-QDSCPUK |
| Join type | Microsoft Entra joined |
| Enabled | Yes |
| Device ID | Matches the DeviceId reported by Windows |

Return to the Intune managed-device record and locate its associated Microsoft Entra device identifier where available.

Compare that identifier with the Entra device record.

We should distinguish between the different identifiers used throughout our environment.

| Identifier | Purpose |
|---|---|
| Corporate asset identifier | Wire Finance asset tracking |
| Windows hostname | Operating system computer name |
| Microsoft Entra Device ID | Organisational device identity |
| Microsoft Entra Object ID | Identifier of the directory object |
| Intune Device ID | Identifier of the managed-device record in Intune |
| Autopilot hardware identity | Associates the hardware with Windows Autopilot registration |

These identifiers are related, but they are not interchangeable.

Our current screenshot evidence confirms Intune management, but we have not yet captured the dsregcmd /status output or matching Microsoft Entra Device ID.

Complete these checks and retain appropriately redacted evidence before formally marking the device identity correlation as verified.

### 5. Validate Olivia's Local Administrative Access

During our Windows Autopilot deployment profile configuration, we selected:

**User account type = Standard**

We intended Olivia to receive a corporate workstation without routine local administrative privileges.

Now we need to verify that outcome.

While signed in as Olivia, open a normal, non-elevated Command Prompt and run:

```
whoami
```

This identifies the current Windows user context.

Next, run:

```
whoami /groups
```

Review the security groups associated with Olivia's current sign-in session.

We are particularly interested in whether her account has administrative group membership.

Next, inspect the local Administrators group using an appropriately authorised account.

Open Windows PowerShell and run:

```
Get-LocalGroupMember -Group "Administrators"
```

Alternatively, from Command Prompt:

```
net localgroup Administrators
```

Review the listed members.

We do not expect Olivia's standard workforce identity to have been granted local administrator membership through our Autopilot deployment.

However, other legitimate administrative accounts or Microsoft Entra role-related principals may be present.

The Standard user configuration does not remove every other source of administrative access to the device.

**Perform a Practical Privilege Check**

As an additional validation exercise, return to Olivia's normal Windows session and attempt to open an application using Run as administrator.

Depending on the configured User Account Control (UAC) behaviour, a standard user should be denied elevation or prompted to supply an authorised administrator's credentials.

Olivia should not be able to obtain administrative privileges solely through her standard workforce identity.

Cancel the elevation request without entering administrative credentials.

This gives us a practical way to investigate the distinction between standard employee access and privileged endpoint administration.

We have not yet captured the local group membership output or the elevation-test result as part of our documented validation.

These remain practical checks to complete.

Later, we will strengthen our administrative-access model through dedicated privileged identities, local account management, and Windows Local Administrator Password Solution (Windows LAPS).

### 6. Verify Olivia's Authentication Experience

During our previous lesson, Olivia successfully registered Microsoft Authenticator as part of her first organisational sign-in.

We now need to investigate what that authentication experience established.

Remember our three authentication milestones:

- The authentication method is allowed.
- The authentication method is registered.
- An MFA requirement applies and is satisfied.

These are related but separate conditions.

Verify Registered Authentication Methods

In the Microsoft Entra admin center, navigate to:

```
Entra ID
   ↓
Users
   ↓
All users
   ↓
Olivia Carter
   ↓
Authentication methods
```

Review the authentication methods associated with Olivia's account.

We expect to find the Microsoft Authenticator registration completed during our initial Windows onboarding.

Record the registered method without publishing unnecessary personal or authentication-related information.

This will provide administrative evidence of her authentication-method registration.

However, it will not independently establish that an MFA requirement applied to a particular sign-in.

**Investigate Olivia's Sign-In Logs**

Navigate to:

```
Entra ID
   ↓
Monitoring & health
   ↓
Sign-in logs
```

Filter the interactive sign-in records using Olivia's actual tenant username and the approximate deployment date.

Windows Autopilot provisioning and subsequent application authentication can generate multiple sign-in events.

Do not assume that the first event displayed represents the entire onboarding process.

Open the relevant events and examine the available details.

| Sign-in information | What it helps us establish |
|---|---|
| User | Which identity performed the authentication |
| Date and time | When the authentication occurred |
| Application or resource | What the identity attempted to access |
| Status | Whether the authentication succeeded or failed |
| Authentication requirement | Whether single-factor or multifactor authentication was required |
| Authentication Details | Which methods were recorded and how the requirements were satisfied |
| Conditional Access | Which applicable policies were evaluated and their results |
| Device information | Available device identity, join, management, and compliance context |
| Correlation ID | A reference that can support troubleshooting |

Some device information may not be populated during early onboarding events because Windows has not yet completed the organisational join and enrolment process.

Review the events in their proper context.

**Examine the Authentication Details**

Open the **Authentication Details** tab within the relevant sign-in event.

Investigate:

- Which authentication methods were recorded.
- Whether MFA was required.
- Whether the requirement was satisfied.
- Whether a previous authentication claim satisfied the requirement.
- Whether the sign-in encountered an authentication failure.

MFA does not necessarily produce a new interactive approval prompt during every sign-in.

An existing authentication claim may satisfy an applicable requirement, depending on the authentication context and policies.

Where available, inspect the recorded source of the authentication requirement.

This will help us distinguish between existing tenant protections and a deliberately configured Wire Finance Conditional Access policy.

**Examine Conditional Access Evaluation**

Open the **Conditional Access** tab for the relevant sign-in event.

Review any policies listed, their evaluation results, and applicable access requirements.

We have not yet implemented and validated our planned Wire Finance Conditional Access policies.

We must therefore avoid interpreting a successful sign-in or Microsoft Authenticator registration as evidence that our planned MFA enforcement configuration is already operational.

A sign-in event showing no applicable Conditional Access policy does not automatically establish that no other authentication protection influenced the sign-in.

Our objective here is to investigate the authentication that actually occurred.

We have not yet captured the corresponding sign-in logs or administrative authentication-method screenshot, so those verification results remain outstanding.

**Log retention matters:** Our Microsoft Entra ID P2 licensing provides a native 30-day retention period for audit and sign-in logs. If the original onboarding events are no longer available, perform and document a new controlled sign-in test rather than claim that the original authentication events have been verified.

We will introduce centralised log collection and longer-term retention during our security operations implementation.

### 7. Verify Company Portal Installation

During Olivia's first deployment, we confirmed that Company Portal was available on her Windows desktop.

We now need to verify that Intune also reports the application as successfully installed.

Open the Microsoft Intune admin center and navigate to:

```
Apps
  ↓
All apps
  ↓
Company Portal
```

Review the application overview.

![Company Portal Intune app overview showing one installed device and no install failures]({{ '/assets/images/active-directory/wf-company-portal-installed-summary.png' | relative_url }})

Our original application overview reported one installed device with no installation failures.

However, the application summary alone does not identify which device received the application.

Navigate to:

```
Company Portal
      ↓
Monitor
      ↓
Device install status
```

Locate DESKTOP-QDSCPUK.

![Company Portal per-device installation report for DESKTOP-QDSCPUK]({{ '/assets/images/active-directory/wf-company-portal-device-install.png' | relative_url }})

This confirms that Intune reports Company Portal as installed on our specific pilot endpoint.

The administrative evidence agrees with what we observed directly on Olivia's Windows desktop.

We have now verified Company Portal through both the endpoint and its Intune application deployment report.

### 8. Validate Our Microsoft 365 Apps Baseline

Our second Required application configuration was:

Microsoft 365 Apps - Wire Finance Pilot

During the previous lesson, Microsoft 365 Apps was still pending when Olivia initially reached the Windows desktop.

This was consistent with our decision not to include it in the ESP blocking-app list.

We now need to determine whether the deployment subsequently completed.

Open the Windows application catalogue in Intune.

![Intune Windows apps catalogue listing Company Portal and Microsoft 365 Apps Wire Finance Pilot]({{ '/assets/images/active-directory/wf-intune-windows-apps.png' | relative_url }})

This confirms that both application configurations are present in Intune.

However, the existence of an application in the Intune catalogue does not establish its installation on a device.

**Verify the Applications on the Endpoint**

Return to Olivia's Windows workstation.

Open the Start menu or navigate to:

**Settings → Apps → Installed apps**

Inspect the availability of our six selected productivity applications.

| Application | Observed Endpoint Result |
|---|---|
| Microsoft Word | Present |
| Microsoft Excel | Present |
| Microsoft PowerPoint | Present |
| Microsoft Outlook | Present |
| Microsoft OneNote | Present |
| Microsoft Teams | Present |

All six selected applications were confirmed present on our pilot virtual machine following the initial pending state.

This provides endpoint-level evidence of application availability.

However, application presence alone does not establish successful activation, correct application version, or the complete Intune reporting state.

Where necessary, we can launch the applications and verify their functionality and licensing separately.

**Verify the Intune Installation Report**

Return to the Microsoft Intune admin center and navigate to:

```
Apps
  ↓
All apps
  ↓
Microsoft 365 Apps - Wire Finance Pilot
  ↓
Monitor
```

Inspect the available reports:

- Device install status.
- User install status.

Locate Olivia's user record and the corresponding pilot device.

Confirm whether the deployment reports Installed, Pending, Failed, or another applicable status.

Our intended result is a successful installation report corresponding to the application availability observed on the endpoint.

The final Microsoft 365 Apps installation-report screenshot has not yet been collected.

We can confirm that the selected applications are present on the device, but the corresponding final Intune reporting evidence remains outstanding.

**Understanding the Empty Company Portal Catalogue**

During our previous lesson, Company Portal displayed no applications available for self-service installation.

This remains consistent with our current deployment configuration.

| Application | Assignment |
|---|---|
| Company Portal | Required — corporate Autopilot device group |
| Microsoft 365 Apps | Required — pilot user group |
| Optional self-service applications | No Available assignments |

We do not need to change our Required assignments simply to populate the Company Portal self-service catalogue.

When we introduce optional employee applications later, we can deliberately configure Available assignments for the appropriate users.

### 9. Establish Our Pilot Device Management Scope

During our earlier Group Creation and Intune RBAC lessons, we established:

SG-DEVICES-WINDOWS-PILOT

Unlike our corporate Autopilot group, this is an Assigned device security group.

Its membership is not automatically established by the CORPORATE Group Tag.

We have now reached the point where our first Windows workstation exists and can be deliberately included in the pilot management population.

Before adding the device, ensure that we have identified the correct Microsoft Entra device object using the identity correlation checks performed earlier in this lesson.

Open the Microsoft Entra admin center and navigate to:

```
Entra ID
   ↓
Groups
   ↓
All groups
   ↓
SG-DEVICES-WINDOWS-PILOT
   ↓
Members
```

Review the existing group membership.

If our validated pilot device is not already a member:

1. Select **Add members**.
2. Locate DESKTOP-QDSCPUK.
3. Verify that the selected object is the correct Microsoft Entra device record.
4. Confirm the selection.
5. Reopen the group membership and verify that the intended device is present.

Do not add Olivia's user account in place of the device.

Our intended relationship is:

```
SG-PILOT-IDENTITY
        ↓
Olivia Carter
Pilot workforce identity


SG-DEVICES-WINDOWS-PILOT
        ↓
DESKTOP-QDSCPUK
Pilot managed endpoint
```

Our corporate Autopilot group will continue to identify the broader corporate provisioning population.

The Windows pilot device group will allow us to deliberately target our initial endpoint security configurations and support the intended delegated Intune administrative scope.

| Group | Purpose |
|---|---|
| SG-PILOT-IDENTITY | Pilot user-based configurations |
| SG-DEVICES-AUTOPILOT-CORPORATE | Corporate device provisioning |
| SG-DEVICES-WINDOWS-PILOT | Selected pilot endpoint management and security configurations |

We will use the Windows pilot device group when introducing our endpoint security policies.

The current documentation does not contain a screenshot confirming this membership, so verify the existing group and capture the resulting state before assigning those policies.

### 10. Our Final Pilot Evidence Register

We have now brought together the available evidence from our first endpoint deployment and identified the remaining validation activities.

| Validation Check | Current Evidence State |
|---|---|
| Windows Autopilot registration | Verified |
| CORPORATE Group Tag | Verified |
| Corporate dynamic device group membership | Verified during registration |
| Autopilot deployment profile assignment | Verified |
| Updated Autopilot enrolment and Intune association | Still to capture |
| Intune managed-device record | Verified |
| Corporate ownership | Verified |
| Olivia as primary user | Verified |
| Current Intune last check-in | Still to confirm |
| Windows Microsoft Entra Join state | Still to capture |
| Matching Microsoft Entra Device ID | Still to capture |
| Olivia's standard local user privileges | Still to validate |
| Microsoft Authenticator registration during onboarding | Completed |
| Administrative authentication-method verification | Still to capture |
| MFA requirement and authentication log evidence | Still to investigate |
| Company Portal installation on endpoint | Verified |
| Company Portal Intune installation report | Verified |
| Six selected productivity applications | Present on the endpoint |
| Final Microsoft 365 Apps Intune installation report | Still to capture |
| Windows pilot device group membership | Still to confirm |
| BitLocker and endpoint security baseline | Not yet implemented or validated |
| Microsoft Defender for Endpoint onboarding | Not yet implemented or validated |
| Dedicated Windows compliance policy | Not yet implemented or validated |
| Wire Finance Conditional Access enforcement | Not yet implemented or validated |

Our deployment milestone remains:

```
WF-ENDPOINT-PILOT-001

Core provisioning successful
```

We have demonstrated that our Windows Autopilot deployment can take a fresh Windows 11 virtual machine through organisational onboarding and into an Intune-managed corporate working environment.

The available evidence confirms corporate ownership, primary-user association, management, Company Portal installation, and productivity application availability.

However, we should complete the remaining identity, authentication, administrative-access, and management validation checks before formally closing our full post-deployment evidence register.

**Where This Takes Us**

Our first Wire Finance employee now has a managed corporate workstation.

But managing a device is not the same as securing it.

Our next objective is to establish the endpoint security baseline that will protect our corporate data, applications, and employee working environment.

We will introduce modular security configurations covering:

- BitLocker drive encryption.
- Microsoft Defender Antivirus.
- Windows Firewall.
- Attack-surface reduction.
- Microsoft Defender for Endpoint onboarding.
- Local account and administrative-access hardening.
- Device compliance.

Before creating our first BitLocker policy, WF-SEC-WIN-BITLOCKER, we will verify the device's TPM readiness, Secure Boot state, Windows Recovery Environment, existing encryption state, and intended recovery-key management approach.

This will allow us to introduce encryption without assuming that our device is ready simply because Intune reports it as compliant.

### Next: Windows Endpoint Security Implementation — establishing our corporate endpoint security baseline, beginning with BitLocker.

---

**Microsoft references:** 
- [Windows Autopilot registration overview](https://learn.microsoft.com/en-us/autopilot/registration-overview) 
- [Troubleshoot Microsoft Entra devices using dsregcmd](https://learn.microsoft.com/en-us/entra/identity/devices/troubleshoot-device-dsregcmd)
- [Manage local administrators on Microsoft Entra joined devices](https://learn.microsoft.com/en-us/entra/identity/devices/assign-local-admin)
- [Microsoft Entra sign-in log activity details](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details)
- [Microsoft Entra multifactor authentication reporting](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-reporting)
- [Microsoft Entra data retention](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention)
- [Manage apps in Company Portal](https://learn.microsoft.com/en-us/intune/user-help/apps/manage-apps-company-portal-website) 
- [Device compliance policies in Microsoft Intune](https://learn.microsoft.com/en-us/intune/device-security/compliance/overview) 
