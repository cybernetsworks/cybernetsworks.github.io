---
layout: lesson
title: "Windows Autopilot Registration and Troubleshooting"
series: wire-finance
parent: endpoint-device-management-implementation
order: 7
description: 
---

Our first Windows 11 Pro virtual machine, WF-LT-001, is ready at the initial Out-of-Box Experience (OOBE) region selection screen.

Throughout the previous lessons, we prepared the Microsoft environment that will provision and manage this device.

Now we need to connect the two.

Our objective in this lesson is to register the virtual machine with Windows Autopilot, establish its corporate classification, and verify that it has received our intended deployment profile before Olivia signs in.

We will follow the working registration procedure first, with a separate troubleshooting section covering the problems encountered during our original implementation.

### 1. Understanding the Registration Process

AWindows Autopilot registration associates a device's hardware identity with our organisation.

By applying our CORPORATE Group Tag during registration, the corresponding Microsoft Entra device object should qualify for membership in our corporate Autopilot group.

```text
Windows 11 VM at OOBE
          ↓
Capture and upload hardware identity
          ↓
Group Tag: CORPORATE
          ↓
SG-DEVICES-AUTOPILOT-CORPORATE
          ↓
WF_AP_CORPORATE_USER_DRIVEN assigned
          ↓
Ready for Olivia's first organisational sign-in
```

Notice how the configurations established during our earlier lessons are now becoming relevant to an actual Windows device.

However, **Autopilot registration is not the same as device enrolment**.

At the end of this lesson, our Autopilot device record should still show Not enrolled. Microsoft Entra Join and Intune enrolment will take place during Olivia's user-driven deployment.

Before beginning, confirm that:

- Our virtual machine has outbound internet connectivity.
- WF_AP_CORPORATE_USER_DRIVEN is assigned to SG-DEVICES-AUTOPILOT-CORPORATE.
- An appropriately authorised administrative account is available for the online registration.

For the online registration method used in this lesson, Microsoft documents using an account with at least the Intune Administrator role.

Our custom Intune role and pilot assignment do not, by themselves, establish that an identity has sufficient Microsoft Graph permissions to perform this operation.

We will use our authorised setup account rather than Olivia's standard workforce identity.

### 2. Open Windows PowerShell from OOBE

Start WF-LT-001 in Oracle VirtualBox and leave Windows at the initial country or region selection screen.

Press:

```
Shift + F10
```

This should open Command Prompt.

Depending on your keyboard configuration, you may need to use Fn + Shift + F10.

From Command Prompt, enter:

```
powershell
```

Press Enter to launch Windows PowerShell.

![Windows PowerShell opened from the first OOBE screen in VirtualBox]({{ '/assets/images/active-directory/autopilot-oobe-powershell.png' | relative_url }})

We can now prepare the device for Autopilot registration without completing the normal Windows account setup.

Keep OOBE open. Do not create a local user or sign in as Olivia.

### 3. Prepare PowerShell and Install the Autopilot Script

To register our virtual machine, we will use the Get-WindowsAutopilotInfo PowerShell script.

This script retrieves the hardware information required for Windows Autopilot registration and supports uploading it directly to our Microsoft environment.

Before running it, we need to prepare our Windows PowerShell session and ensure that the script is available.

Run the following commands in order.

```powershell
# Use TLS 1.2 in the current Windows PowerShell session.
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

# Configure the execution policy for the current process.
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned

# Register PowerShell Gallery only if it is missing.
if (-not (Get-PSRepository -Name PSGallery -ErrorAction SilentlyContinue)) {
    Register-PSRepository -Default
}

# Verify the registered repository.
Get-PSRepository

# Confirm that the Autopilot script is available.
Find-Script -Name Get-WindowsAutopilotInfo

# Install the script.
Install-Script -Name Get-WindowsAutopilotInfo -Force
```

# Use TLS 1.2 in the current Windows PowerShell session.
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

# Configure the execution policy for the current process.
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned

# Register PowerShell Gallery only if it is missing.
if (-not (Get-PSRepository -Name PSGallery -ErrorAction SilentlyContinue)) {
    Register-PSRepository -Default
}

# Verify the registered repository.
Get-PSRepository

# Confirm that the Autopilot script is available.
Find-Script -Name Get-WindowsAutopilotInfo

# Install the script.
Install-Script -Name Get-WindowsAutopilotInfo -Force

If prompted to install the NuGet provider or approve the expected PowerShell Gallery source, review the prompt before proceeding.

**Understanding What These Commands Do**

| Command or configuration | Purpose |
|---|---|
| TLS 1.2 | Supports secure communication with services such as PowerShell Gallery in our Windows PowerShell session |
| Process-scoped execution policy | Configures script execution behaviour for the current PowerShell process |
| Get-PSRepository | Identifies registered PowerShell repositories |
| Register-PSRepository -Default | Restores the default repository registration when missing |
| Find-Script | Searches for the published Autopilot script |
| Install-Script | Installs the script into the PowerShell environment |

We are using a process-scoped execution policy rather than permanently changing the machine-wide configuration.

This means that opening a new PowerShell process may require us to configure the execution policy again.

Execution policy is not a security boundary or proof that a script is trustworthy. We should always verify the source and review scripts before executing them with administrative privileges.

**Verify PowerShell Gallery**

The output from Get-PSRepository should include PSGallery.

![PSGallery listed by Get-PSRepository]({{ '/assets/images/active-directory/autopilot-psgallery-verified.png' | relative_url }})

Next, confirm that Find-Script successfully locates Get-WindowsAutopilotInfo.

![Get-WindowsAutopilotInfo discovered through PowerShell Gallery]({{ '/assets/images/active-directory/autopilot-find-script-verified.png' | relative_url }})

These checks are particularly useful because our original implementation encountered a script-discovery problem.

Rather than attempting installation repeatedly without understanding the failure, we are verifying that PowerShell can locate the required repository and script before continuing.

### 4. Register the Virtual Machine with Windows Autopilot

Windows Autopilot supports different registration approaches.

For example, we could capture the hardware hash into a CSV file and import that file through the Intune admin center.

For our first Wire Finance deployment, however, we will use the direct online registration method.

Run the following command:

```powershell
& "C:\Program Files\WindowsPowerShell\Scripts\Get-WindowsAutopilotInfo.ps1" -GroupTag CORPORATE -Online
```

This is the full script path used successfully in our original Windows PowerShell environment.

| Command Component | Purpose |
|---|---|
| & | PowerShell call operator used to execute the script at the specified path |
| Get-WindowsAutopilotInfo.ps1 | Retrieves the device's hardware identification information |
| -GroupTag CORPORATE | Applies our intended corporate Autopilot classification |
| -Online | Authenticates to Microsoft services and uploads the device information directly |

If the script has been installed in a different location, adjust the path accordingly.

We are using the full path deliberately because an installed PowerShell script may not be discoverable by name if its installation directory is not included in the command search path.

During the first execution, the script may install or load additional Microsoft Graph dependencies.

Review any installation or repository prompts and allow the required operations to complete.

### 5. Complete the Administrative Authentication

Because we are uploading device information directly to our organisational environment, the script needs to authenticate to Microsoft services.

When the authentication window appears:

1. Select Work or school account if prompted to choose an account type.
2. Sign in using the authorised Wire Finance administrative account.
3. Complete any authentication requirements that apply to that account.
4. Review any Microsoft Graph permission requests before approving them.

![Microsoft account picker for the administrative registration sign-in]({{ '/assets/images/active-directory/autopilot-work-school-signin.png' | relative_url }})

**Review the Microsoft Graph Permission Request**

During our original registration, the authentication process displayed a Microsoft Graph permission request.

![Microsoft Graph permission prompt used during the online upload]({{ '/assets/images/active-directory/autopilot-graph-permission-consent.png' | relative_url }})

We left **Consent on behalf of your organisation** unchecked.

We do not want to grant organisation-wide application consent unnecessarily simply to complete a single lab registration.

However, leaving this option unchecked does not guarantee that the requested permissions can be granted through individual consent.

If our tenant requires administrator approval, we must review and authorise the required permissions through the appropriate consent process rather than bypassing the restriction.

**Keep the Administrative Sign-In Separate**

If Windows displays a prompt asking whether to use the administrative account across applications and websites on the device, select:

**No, this app only**

![Windows sign-in prompt with No, this app only selected]({{ '/assets/images/active-directory/autopilot-no-this-app-only.png' | relative_url }})

Our administrative authentication is being used to perform the hardware registration operation.

It is not intended to establish the administrator as the employee using this workstation.

Olivia's first organisational sign-in will remain separate and will take place during the actual Autopilot deployment.

### 6. Verify the Autopilot Registration

Once authentication completes, return to the PowerShell window and review the script output.

Our successful registration reported that one device had been imported and the Autopilot synchronisation process had completed.

![Successful online Windows Autopilot import and synchronisation]({{ '/assets/images/active-directory/autopilot-online-import-success.png' | relative_url }})

Although this output indicates that the registration operation completed, we should also verify the resulting device record in Intune.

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
Depending on the portal layout, you may need to select the Windows enrolment tab first.

**Refresh** or **synchronise** the device list where appropriate and locate our newly registered VirtualBox device.

Open the device record and confirm the following:

| Device Property | Wire Finance Value |
|---|---|
| Manufacturer | innotek GmbH |
| Model | VirtualBox |
| Group Tag | CORPORATE |
| Enrollment state | Not enrolled |

![Registered VirtualBox device with the CORPORATE Group Tag and profile initially Not assigned]({{ '/assets/images/active-directory/autopilot-device-initially-unassigned.png' | relative_url }})

Notice that the device initially appeared with its profile status set to Not assigned.

This does not necessarily indicate that registration has failed.

Microsoft Entra dynamic group membership and Autopilot profile assignment still need to be evaluated.

We should not begin Olivia's Windows onboarding until the individual device has received the intended deployment profile.

### 7. Verify Corporate Dynamic Group Membership

During our identity implementation, we created:

SG-DEVICES-AUTOPILOT-CORPORATE

This dynamic device group uses the following membership rule:

```text
(device.devicePhysicalIds -any (_ -eq "[OrderID]:CORPORATE"))
```
The Group Tag applied during our Autopilot registration should allow the corresponding Microsoft Entra device object to qualify for this group.

Open the [Microsoft Entra admin center](https://entra.microsoft.com/) and navigate to:

```
Entra ID
   ↓
Groups
   ↓
All groups
   ↓
SG-DEVICES-AUTOPILOT-CORPORATE
   ↓
Members
```

Locate the newly registered VirtualBox device object.

![Registered VirtualBox device in the corporate Autopilot dynamic group]({{ '/assets/images/active-directory/autopilot-corporate-group-membership.png' | relative_url }})

We can now see our earlier group-design decision being applied to an actual device.

Rather than manually assigning our corporate provisioning configurations to each individual workstation, we can classify devices using the appropriate Autopilot Group Tag and allow dynamic group membership to determine their intended targeting.

However, the presence of this device object in Microsoft Entra does not mean that the Windows operating system has completed Microsoft Entra Join.

Autopilot registration creates an associated Microsoft Entra device object that supports pre-deployment targeting.

We will validate the actual Windows join state after Olivia's deployment.

### 8. Confirm the Device-Specific Deployment Profile Assignment

Now that our device has qualified for the corporate Autopilot group, we need to verify that it has received the intended deployment profile.

Return to the Windows Autopilot device list in the Intune admin center:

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

Refresh the device list and open the VirtualBox device record.

Confirm the following configuration:

| Device property | Expected value |
|---|---|
| Group tag | CORPORATE |
| Profile status | Assigned |
| Assigned profile | WF_AP_CORPORATE_USER_DRIVEN |
| User | Unassigned |
| Enrollment state | Not enrolled |
| Associated Intune device | N/A |

![Corporate Autopilot device record with assigned deployment profile]({{ '/assets/images/active-directory/autopilot-device-profile-assigned.png' | relative_url }})

We should also check that the Date assigned field is populated where displayed in the device properties.

This provides an additional indication that the device-specific profile assignment has completed.

Why Is This Verification Important?

In our Autopilot deployment profile lesson, we confirmed that WF_AP_CORPORATE_USER_DRIVEN had been assigned to our corporate dynamic device group.

That was configuration-level verification.

We are now validating whether our actual device has received the intended profile.

These are different checks.

```
Deployment profile assigned to group
                   ↓
Device becomes a member of the group
                   ↓
Autopilot evaluates the assignment
                   ↓
Individual device profile status: Assigned
```
We should not proceed with employee onboarding until the individual device reports the correct assigned deployment profile.

If the profile remains Not assigned, verify the Group Tag, dynamic group membership, profile targeting, and synchronisation status before proceeding.

### 9. Restart Windows OOBE

With the correct deployment profile assigned, return to the command shell inside WF-LT-001.

Run:

```cmd
shutdown /r /t 0
```

This requests an immediate Windows restart.

Restarting the virtual machine allows Windows OOBE to contact the Autopilot service again and retrieve the applicable provisioning configuration.

Make sure the registration and profile assignment processes have completed before restarting.

After the restart, leave the device within OOBE.

We will not sign in as Olivia yet.

Her initial password preparation, organisational authentication, Microsoft Authenticator registration, Enrolment Status Page experience, and actual Intune enrolment belong in our next lesson.

### Troubleshooting Windows Autopilot Registration

During our original implementation, the registration process did not succeed immediately.

We encountered PowerShell repository problems, script execution and discovery issues, and an expired Microsoft authentication request.

These are useful learning opportunities because successful endpoint administration requires understanding why an operation fails, not simply knowing which command eventually works.

Use the following troubleshooting guidance if you encounter similar problems.

**Problem 1 — PowerShell Cannot Locate the Autopilot Script**

During the initial installation attempt, PowerShell was unable to locate Get-WindowsAutopilotInfo.

![PowerShell failed to locate Get-WindowsAutopilotInfo before repository repair]({{ '/assets/images/active-directory/autopilot-install-script-error.png' | relative_url }})

Before retrying the installation, check whether PowerShell has a usable registered repository:

```
Get-PSRepository
```

If the expected PowerShell Gallery repository is missing, restore its registration:

```
Register-PSRepository -Default -Verbose
```

Verify the repository and search for the script again:

```
Get-PSRepository
Find-Script -Name Get-WindowsAutopilotInfo
```

Once PowerShell can locate the script, retry the installation:

```
Install-Script -Name Get-WindowsAutopilotInfo -Force
```

If the repository is already registered but the script still cannot be located, investigate network connectivity, TLS configuration, repository accessibility, and any applicable proxy restrictions.

**Learning outcome:** A package installation failure does not necessarily mean that the package is unavailable. The problem may be with the environment responsible for locating it.

**Problem 2 — The Script Is Installed but Cannot Be Executed by Name**

Another issue occurred when PowerShell did not recognise the installed script by name.

![PowerShell script name not recognised before using its full path]({{ '/assets/images/active-directory/autopilot-script-path-error.png' | relative_url }})

An installed script may not be accessible through the current command search path.

We can inspect its installation information using:

```
Get-InstalledScript -Name Get-WindowsAutopilotInfo
```

Where necessary, locate the installed script and execute it using its full path.

For our environment, the working command was:

```
& "C:\Program Files\WindowsPowerShell\Scripts\Get-WindowsAutopilotInfo.ps1" -GroupTag CORPORATE -Online
```

This removes the dependency on PowerShell locating the script through its command search path.

**Problem 3 — PowerShell Blocks Script Execution**

If the registration script cannot execute because of the current execution policy, review the effective policies:

```
Get-ExecutionPolicy -List
```

For our lab session, we used:

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Then reran the registration command:

```
& "C:\Program Files\WindowsPowerShell\Scripts\Get-WindowsAutopilotInfo.ps1" -GroupTag CORPORATE -Online
```

Remember that the Process scope applies only to the current PowerShell process.

Opening a new PowerShell session may therefore require the configuration to be repeated.

If an enforced organisational policy takes precedence, investigate the applicable policy rather than attempting to bypass it.

**Learning outcome:** Script installation, script discovery, and script execution are separate activities. Each can fail for a different reason.

**Problem 4 — Microsoft Authentication Request Expires**

During our registration process, we encountered the following Microsoft Entra authentication error:

```
AADSTS70008
```

![AADSTS70008 token-expiry message]({{ '/assets/images/active-directory/autopilot-expired-auth-token.png' | relative_url }})

This error is associated with expired authentication material, such as an expired refresh token or authorisation code.

An expired authentication request should not be treated as an indication that the administrator's password is incorrect or that Autopilot cannot register the device.

To recover:

1. Close the expired authentication window.
2. Confirm that the virtual machine has working network connectivity.
3. Check the system date and time if necessary.
4. Rerun the online registration command to initiate a fresh authentication request.
5. Complete the new work or school account authentication process.

```
& "C:\Program Files\WindowsPowerShell\Scripts\Get-WindowsAutopilotInfo.ps1" -GroupTag CORPORATE -Online
```
If the previous attempt may already have uploaded the device information, first check the existing Autopilot device records before attempting another import.

**Learning outcome:** Authentication failures must be interpreted using their actual error codes and context. Not every authentication failure is caused by incorrect credentials.

**Problem 5 — The Device Remains Not Assigned**

After successful registration, the Autopilot device may initially report:

```
Profile status: Not assigned
```

Before changing the deployment profile or registering the device again, verify the following:

| Check | Expected configuration |
|---|---|
| Autopilot Group Tag | CORPORATE |
| Dynamic group membership | SG-DEVICES-AUTOPILOT-CORPORATE |
| Profile included group | SG-DEVICES-AUTOPILOT-CORPORATE |
| Intended deployment profile | WF_AP_CORPORATE_USER_DRIVEN |

Allow the relevant group membership and profile assignment evaluations to complete.

Synchronise or refresh the relevant device list and check the assignment again.

If the device remains unassigned, investigate the targeting configuration rather than assuming that hardware registration needs to be repeated.

**Problem 6 — OOBE Does Not Retrieve the Corporate Profile**

If the individual Autopilot device reports the correct assigned deployment profile but Windows continues displaying the ordinary setup experience:

- Confirm outbound network connectivity.
- Recheck the device-specific profile assignment.
- Confirm that the assignment date is populated.
- Restart the virtual machine from OOBE.

```
shutdown /r /t 0
```

If the expected provisioning experience still does not appear, investigate the Autopilot diagnostics and consult Microsoft's troubleshooting guidance before considering a reset.

Do not immediately delete the Autopilot record or rebuild the virtual machine.

We should establish which part of the provisioning process has failed before taking corrective action.

### Registration Checkpoint

Before moving into Olivia's first deployment, confirm that our device has reached the intended registration state.

| Verification | Expected Outcome |
|---|---|
| Windows PowerShell launched from OOBE | Completed |
| PowerShell Gallery accessible | Verified |
| Autopilot script installed and executed | Completed |
| Online hardware import | Successful |
| Group Tag | CORPORATE |
| Dynamic device group membership | SG-DEVICES-AUTOPILOT-CORPORATE |
| Device-specific deployment profile | WF_AP_CORPORATE_USER_DRIVEN |
| Profile status | Assigned |
| Autopilot user assignment | Unassigned |
| Intune enrolment | Not yet performed |
| Olivia's organisational sign-in | Not yet performed |

Our first Windows endpoint is now registered with Windows Autopilot and has received its intended corporate deployment profile.

However, we have not yet completed the Windows organisational onboarding process.

**Autopilot registration establishes the device's provisioning association with Wire Finance. It does not, by itself, establish completed Microsoft Entra Join or Intune management.**

**Where This Takes Us**

We have spent the previous lessons preparing our cloud environment, building our first Windows workstation, and establishing its corporate provisioning configuration.

Now it is time to experience the deployment from the employee's perspective.

In the next lesson, we will prepare Olivia's temporary credentials and follow her first organisational sign-in through Windows Autopilot.

We will observe her authentication requirements, Microsoft Authenticator registration, Enrolment Status Page, and initial corporate Windows desktop.

**Next: First Windows Autopilot Deployment — Olivia Carter.**

---

**Microsoft references:** 
- [Manually register Windows Autopilot devices](https://learn.microsoft.com/en-us/autopilot/add-devices) · 
- [Windows Autopilot registration overview](https://learn.microsoft.com/en-us/autopilot/registration-overview)
- [Configure Windows Autopilot profiles](https://learn.microsoft.com/en-us/autopilot/profiles)
- [Windows Autopilot user-driven mode](https://learn.microsoft.com/en-us/autopilot/user-driven) · 
- [Microsoft Entra authentication and authorisation error codes](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes)
- [Windows Autopilot troubleshooting FAQ](https://learn.microsoft.com/en-us/autopilot/troubleshooting-faq)
