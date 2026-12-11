---
layout: lesson
title: "First Windows Autopilot Deployment — Olivia Carter"
series: wire-finance
parent: endpoint-device-management-implementation
order: 8
description: 
---

We have reached an important stage in our Wire Finance deployment.

Our first Windows 11 virtual machine, WF-LT-001, has been built, registered with Windows Autopilot, classified using the CORPORATE Group Tag, and assigned our intended deployment profile:

WF_AP_CORPORATE_USER_DRIVEN

Throughout the previous lessons, we have been preparing the environment from an administrator's perspective.

Now it is time to experience it from the employee's perspective.

**Can Olivia Carter receive a fresh Windows device, authenticate using her organisational identity, and obtain a managed corporate working environment without IT manually configuring her desktop?**

That is what we intend to demonstrate in this lesson.

### 1. Confirm Our Deployment Readiness

Before handing over the device, we need to ensure that the necessary identity, device, and provisioning configurations are in place.

| Readiness check | Wire Finance configuration |
|---|---|
| Employee | Olivia Carter — Finance Analyst |
| Account status | Enabled |
| Account type | Standard Microsoft Entra workforce identity |
| Pilot membership | SG-PILOT-IDENTITY |
| Microsoft 365 licensing | E5 through SG-LICENCE-M365-E5 |
| Microsoft Entra device-join permission | Selected - SG-PILOT-IDENTITY |
| Automatic MDM enrolment | Some - SG-PILOT-IDENTITY |
| Autopilot registration | Completed |
| Group Tag | CORPORATE |
| Deployment profile | WF_AP_CORPORATE_USER_DRIVEN |
| Device-specific profile status | Assigned |
| Enrollment Status Page | WF-ESP-CORPORATE |
| Selected ESP-blocking app | Company Portal |
| Required device application | Company Portal — SG-DEVICES-AUTOPILOT-CORPORATE |
| Required user apps | Microsoft 365 Apps - Wire Finance Pilot — SG-PILOT-IDENTITY |

These configurations represent the foundation of our intended deployment.

However, there is one final activity we need to complete before Olivia can sign in.

We need to prepare her initial credentials.

### 2. Prepare Olivia's Temporary Password

During User Creation, we established our eight standard workforce identities using administrator-generated temporary passwords.

Olivia's account was created before her corporate workstation was ready.

Rather than rely on the original onboarding credential, we will generate a fresh temporary password immediately before deployment.

Open the [Microsoft 365 admin center](https://admin.microsoft.com/) and navigate to:

```
Users
   ↓
Active users
   ↓
Olivia Carter
   ↓
Reset password
```

In the Reset password panel, configure the following:

| Setting | Selection |
|---|---|
| Automatically create a password | Checked |
| Olivia's first organisational sign-in | Checked |

![Olivia password reset options]({{ '/assets/images/active-directory/user-password-change-required.png' | relative_url }})

Select **Reset password**

Once the operation completes, confirm that the portal reports a successful password reset.

![Olivia password reset success]({{ '/assets/images/active-directory/password-reset-confirm.png' | relative_url }})

We have now generated a fresh temporary credential for Olivia and configured her account to require a password change at her next sign-in.

This is an administrative password reset for an individual identity. It is not a tenant-wide authentication policy.

**Securely Handle the Temporary Credential**

The generated password must be treated as sensitive information.

In a production environment, IT should verify the employee's identity and deliver the initial credential through an approved secure handover process.

Temporary credentials should not be published in:

- Project documentation or screenshots.
- Public or private source-code repositories.
- Ordinary support tickets.
- Unprotected email or messaging channels.

Our documentation records the password-reset configuration and its successful completion, not the generated password itself.

**What About Self-Service Password Reset?**

Following the administrative password reset, Microsoft 365 displayed a recommendation to allow users to reset their own passwords.

This introduces another identity-management capability: **Self-Service Password Reset (SSPR)**.

Administrative password reset and SSPR serve different purposes.

| Administrative password reset | Self-Service Password Reset |
|---|---|
| An authorised administrator resets the user's password. | The user resets their password after completing the required identity verification. |
| Useful for initial account preparation and administrative recovery. | Supports independent employee password recovery. |
| Completed for Olivia. | Not yet implemented in Wire Finance. |

We will defer SSPR configuration until our later identity security implementation.

The portal recommendation does not mean that SSPR has been configured or tested.

### 3. Resume the Windows Out-of-Box Experience

IDuring our previous lesson, we restarted WF-LT-001 after confirming that its Autopilot deployment profile had been assigned.

Return to Oracle VirtualBox and resume the virtual machine.

Continue through the Windows Out-of-Box Experience (OOBE).

1. Select the appropriate country or region if prompted.
2. Confirm the keyboard layout where required.
3. Ensure that Windows has working outbound internet connectivity.
4. Continue until Windows retrieves the corporate Autopilot configuration and displays the organisational sign-in experience.

Some Windows setup screens may vary depending on the operating system version, network connectivity, and Autopilot profile processing.

We should not assume that every OOBE prompt will be hidden.

If Windows only presents the ordinary personal computer setup experience, stop and investigate the Autopilot configuration.

Do not create a personal Microsoft account or local employee account simply to progress through setup.

Our intended deployment is **user-driven Windows Autopilot with Microsoft Entra Join**, not a personal Windows installation or an on-premises Active Directory domain join.

### 4. Perform Olivia's First Organisational Sign-In

We deliberately avoided signing Olivia into another computer or browser before preparing her corporate workstation.

We want this deployment to represent her genuine first organisational onboarding experience.

At the Microsoft work-account sign-in page, enter Olivia's actual tenant username.

Our Wire Finance lab still uses its Microsoft-provided tenant domain:

```
olivia.carter@<tenant>.onmicrosoft.com
```

The custom domain introduced during our identity design is not yet our active sign-in domain.

Continue with the following:

1. Enter Olivia's organisational username.
2. Enter the temporary password generated during our password-reset procedure.
3. Complete the required password-change prompt when presented.
4. Choose a new password that satisfies the applicable tenant requirements.
5. Complete any additional identity-verification prompts presented during sign-in.

Remember that we are authenticating using Olivia's standard workforce identity.

We must not use the administrative account that uploaded the device's hardware identity during Windows Autopilot registration.

These identities serve different purposes:

| Identity | Purpose |
|---|---|
| Authorised setup administrator | Register the hardware with Windows Autopilot and prepare the corporate environment |
| Olivia Carter. | Authenticate as the employee and complete the user-driven deployment. |

Olivia's initial sign-in connects her workforce identity to the corporate provisioning process.

### 5. Register Microsoft Authenticator

During Olivia's actual onboarding, we encountered the Microsoft Authenticator registration experience.

This introduces an important part of our identity security model: using an additional authentication method beyond the employee's password.

A password represents something the employee knows. An appropriately registered authenticator can provide verification associated with something the employee possesses.

**Prepare Microsoft Authenticator**

Install or open the official Microsoft Authenticator application on the employee's mobile device.

Follow the authentication registration instructions presented during the organisational sign-in.

Where the QR-code registration flow is presented:

1. Open Microsoft Authenticator.
2. Select **Add account (+).**
3. Choose **Work or school account.**
4. Select **Scan a QR code.**
5. Scan the QR code displayed during the Microsoft authentication registration process.
6. Complete any verification or test approval requested.
7. If number matching is presented, enter the displayed number in Microsoft Authenticator.
8. Confirm that the registration process completes and return to Windows setup.

Microsoft may present a different supported registration experience depending on the existing tenant configuration.

Follow the actual instructions presented rather than assume that every registration flow will be identical.

We completed Olivia's Microsoft Authenticator setup during our original deployment.

However, we did not capture publication-ready screenshots of the registration screens. We will therefore document the supported procedure without introducing reconstructed screenshots or publishing live authentication QR codes.

**Understanding Authentication Registration and MFA Enforcement**

It is important that we do not mistake successful Microsoft Authenticator registration for a fully implemented multifactor authentication policy.

There are three separate milestones.

| Authentication Milestone | What it Establishes |
|---|---|
| Authentication method allowed | The applicable tenant configuration permits the user to use a particular authentication method. |
| Authentication method registered. | The user has associated that authentication method with their organisational identity. |
| MFA required and satisfied. | A sign-in was subject to an MFA requirement, and its authentication evidence shows how the requirement was satisfied. |

Registering Microsoft Authenticator establishes an authentication method for Olivia.

It does not independently establish when multifactor authentication must be performed or which security control required it.

Existing tenant settings, Security Defaults, or other applicable authentication requirements may influence the prompts presented during onboarding.

We have not yet implemented and validated our planned Wire Finance Conditional Access MFA policies.

During our later identity security implementation, we will deliberately configure authentication-method policies and Conditional Access requirements, test their behaviour, and examine the resulting authentication evidence.

During our next lesson, we will also review Olivia's actual authentication activity through the Microsoft Entra sign-in logs.

**Authentication-method registration is not the same as MFA policy enforcement.**

### 6. Observe the Corporate Provisioning Experience

Following Olivia's authentication, Windows continues through the corporate provisioning process.

Our previously configured Microsoft Entra Join permissions, automatic MDM enrolment scope, Autopilot deployment profile, and Intune assignments now work together to establish the intended managed endpoint.

The typical Windows Autopilot provisioning experience includes three stages:

```text
Device preparation
       ↓
Device setup
       ↓
Account setup
       ↓
Windows desktop
```

**Device Preparation**

During this stage, Windows establishes the necessary foundations for organisational device management.

This includes activities associated with establishing the device's organisational identity and preparing its Intune management relationship.

**Device Setup**

Windows processes supported device-targeted configurations and applications.

For our Wire Finance deployment, Company Portal forms part of the intended corporate device application baseline.

**Account Setup**

Windows processes applicable user-targeted provisioning activities associated with Olivia's organisational identity.

The exact screens and duration may vary depending on the Windows version and the configurations being processed.

A restart may also require Olivia to authenticate again.

Remember Our Enrollment Status Page Configuration

During our earlier lessons, we established WF-ESP-CORPORATE and subsequently finalised its application-blocking configuration.

Our relevant settings are:

| ESP configuration | Wire Finance value |
|---|---|
| Show app and profile configuration progress | Yes |
| Installation timeout | 60 minutes |
| Log collection and diagnostics | Enabled |
| Block device use until all apps and profiles are installed | Yes |
| Allow users to reset device on installation error | No |
| Allow users to use device on installation error | No |
| Required-app blocking selection | Selected |
| Selected blocking application | Company Portal |

Company Portal is our selected blocking application.

Microsoft 365 Apps remains assigned as Required, but it is not included in our selected ESP-blocking list.

We therefore do not expect the entire Microsoft 365 Apps installation to be a mandatory condition for reaching the Windows desktop.

Allow the provisioning process to complete.

If an error occurs, use the available diagnostic information and investigate the underlying cause rather than attempting to bypass the provisioning requirements.

During our original deployment, Olivia successfully progressed through the core provisioning experience and reached a usable Windows desktop.

This represents our first successful corporate onboarding milestone.

### 7. Check Company Portal on Olivia's Workstation

Now that Olivia has reached the Windows desktop, we can begin examining the initial outcome of our application deployment configuration.

Open Start, search for Company Portal, and launch the application.

If prompted, authenticate using Olivia's organisational account.

Navigate to the device area and locate This device.

Our original deployment displayed the following:

![Company Portal showing DESKTOP-QDSCPUK as This device and Can access company resources]({{ '/assets/images/active-directory/olivia-company-portal-device-access.png' | relative_url }})

The device information showed:

| Property | Observed Result |
|---|---|
| Device identification | This device |
| Windows hostname | DESKTOP-QDSCPUK |
| Resource-access message | Can access company resources |

**Why Does the Windows Hostname Differ from Our Asset Identifier?**

During our Autopilot deployment profile configuration, we deliberately selected:

**Apply device name template = No**

Windows has therefore generated its own computer name.

Our two identifiers are:

| Identifier | Value |
|---|---|
| Corporate asset identifier and VirtualBox VM name | WF-LT-001 |
| Actual Windows hostname | DESKTOP-QDSCPUK |

This is not a deployment error.

Our asset identifier and Windows hostname serve different purposes, and we have not yet implemented a mechanism to automatically enforce our sequential asset-naming convention within Windows.

**Does This Mean the Device Is Secure?**

Company Portal displays the message:

**Can access company resources**

This is a useful initial indication that the device has progressed into the organisational management environment.

However, it does not independently prove that:

- BitLocker encryption is configured and verified.
- Microsoft Defender for Endpoint onboarding has completed.
- Our intended device compliance requirements are enforced.
- Conditional Access is restricting access to trusted devices.
- Every security configuration has been successfully applied.

Those controls require their own implementation and validation.

We will verify the underlying Microsoft Entra and Intune device records in the next lesson.

### 8. Inspect the Initial Application Deployment

During our application deployment lesson, we established two separate Required assignments:

| Application | Target | ESP blocking |
|---|---|---|
| Company Portal | Corporate Autopilot device group | Yes |
| Microsoft 365 Apps | Pilot user group | No |

We can now observe how those configurations have behaved during the actual deployment.

Within Company Portal, navigate to:

**Downloads & updates**

![Company Portal Downloads and updates showing Company Portal installed and Microsoft 365 Apps pending]({{ '/assets/images/active-directory/olivia-company-portal-app-status.png' | relative_url }})

Our initial application state showed two different outcomes.

| Application | Observed Result |
|---|---|
| Company Portal | Installed |
| Microsoft 365 Apps - Wire Finance Pilot | Pending |

This is consistent with our intended provisioning design.

Company Portal has successfully installed, while Microsoft 365 Apps is still being processed through its Required deployment assignment.

Because Microsoft 365 Apps was not selected as an ESP-blocking application, Olivia was able to reach the Windows desktop without waiting for the complete productivity suite to finish installing.

Outlook and Teams were also observed on the initial Windows desktop.

However, their presence does not establish that Intune has successfully installed and verified the complete six-application Microsoft 365 Apps baseline.

We will investigate the full application deployment status during post-deployment validation.

**Why Are There No Available Applications in Company Portal?**

Return to the Company Portal Home page.

Our original deployment displayed the following:

![Company Portal Home showing no recently published apps available to Olivia]({{ '/assets/images/active-directory/olivia-company-portal-no-available-apps.png' | relative_url }})

This is expected for our current application deployment model.

During our application deployment lesson, we configured Required applications.

We have not yet published applications through Available assignments for employee self-service installation.

These are different deployment behaviours:

| Assigment Type | Employee Experience |
|---|---|
| Required | Intune attempts to install the application automatically |
| Available | The employee can select an eligible application for installation through Company Portal. |

An empty self-service application catalogue does not, by itself, indicate that Required application deployment has failed.

### 9. Troubleshooting the Initial Employee Deployment

Although our first corporate deployment reached the Windows desktop, other devices may encounter problems during authentication or provisioning.

Use the following checks to investigate common issues.

| Symptom | Investigation |
|---|---|
| Corporate sign-in doesn't appear | Confirm network connectivity, Autopilot registration, Group Tag, and device-specific profile assignment. |
| Olivia cannot authenticate | Verify her actual tenant username, current credential, account status, and applicable authentication requirements. Examine the Entra sign-in error. |
| Device join or enrolment fails | Check SG-PILOT-IDENTITY membership, device-join permissions, automatic MDM scope, licensing, enrolment restrictions, and applicable device limits. |
| Microsoft Authenticator registration fails | Follow the displayed registration instructions, verify mobile connectivity, and use the approved authentication recovery process if necessary. |
| ESP exceeds the 60-minute timeout | Review ESP diagnostics, applicable configurations, and Company Portal installation status. |
| Microsoft 365 Apps remains pending | Verify its Required user assignment and installation status through Intune. |
| Company Portal displays no Available applications | Confirm whether any applications have actually been assigned as Available. |
| Windows hostname differs from WF-LT-001 | Expected in our configuration because the Autopilot naming template is disabled. |

When troubleshooting, establish which part of the deployment has failed before changing configurations.

An authentication failure, device-join failure, Intune enrolment failure, and application installation failure are different problems, even when they appear during the same onboarding experience.

**Our First Corporate Deployment Checkpoint**

Our first Wire Finance employee has now progressed through the Windows Autopilot provisioning journey.

| Validation Check | Observed Outcome |
|---|---|
| Corporate Autopilot experience | Completed |
| Olivia's temporary credential preparation | Completed |
| First organisational sign-in | Completed |
| Microsoft Authenticator registration | Completed |
| Core device provisioning | Completed |
| Enrollment Status Page | Provisioning Completed |
| Windows desktop | Reached |
| Company Portal installation | Confirmed |
| Company Portal resource-access message | Can access company resources |
| Corporate asset identifier | WF-LT-001 |
| Windows hostname | DESKTOP-QDSCPUK |
| Microsoft 365 Apps | Required deployment pending at initial inspection |
| Detailed Microsoft Entra Join validation | Pending Lesson 9 |
| Detailed Intune management validation | Pending Lesson 9 |
| Wire Finance Conditional Access MFA enforcement | Not yet implemented or validated |
| Endpoint security and compliance controls | Require further implementation and validation |

This establishes our first endpoint deployment milestone:

```
WF-ENDPOINT-PILOT-001

Core provisioning successful
```

We have demonstrated that our initial Autopilot configuration can take a fresh Windows virtual machine through organisational authentication and into a usable corporate working environment.

However, a usable desktop is not the finish line.

**Where This Takes Us**

Throughout this chapter, we have gradually brought together identity management, administrative access, device enrolment, Autopilot provisioning, authentication, and application deployment.

We now need to verify that the resulting device state reflects our intended architecture.

During our next lesson, we will investigate:

- The Microsoft Entra device record and actual Windows join state.
- The Intune managed-device record.
- Device ownership and primary user.
- Device management and check-in information.
- The relationship between the Autopilot record and the managed device.
- Olivia's authentication-method registration and available sign-in evidence.
- The complete application deployment state.
- The resulting local administrative-access configuration.

We will distinguish what has been successfully configured from what has actually been applied and verified.

Only then can we establish a reliable baseline for our subsequent endpoint security implementation.

**Next: Post-Deployment Validation — confirming that our first corporate Windows endpoint reflects our intended identity and management architecture.**

---

**Microsoft references:** 

- [Reset password in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/resend-user-password)
- [Microsoft Authenticator - Add a work or school account](https://support.microsoft.com/en-us/authenticator/how-to-add-your-accounts-to-microsoft-authenticator)
- [Windows Autopilot user-driven mode](https://learn.microsoft.com/en-us/autopilot/user-driven)
- [Set up the Enrollment Status Page](https://learn.microsoft.com/en-us/intune/device-enrollment/windows/setup-status-page)
- [Microsoft Entra sign-in log activity details](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-in-log-activity-details)
- [Self-service password reset implementation](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr)