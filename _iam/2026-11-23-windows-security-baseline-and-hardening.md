---
layout: lesson
title: "Windows Security Baseline and Hardening — Pilot Deployment and Validation"
series: wire-finance
parent: endpoint-security-and-compliance-implementation
order: 6
description: "Customise the Windows 26H2 Intune security baseline around our existing endpoint policies, deploy it remotely to the pilot, and verify its effect on Windows auditing and event logging."
---

Our Windows pilot workstation is now onboarded to Microsoft Defender for Endpoint.

We can retrieve endpoint process telemetry through Advanced Hunting, investigate security alerts and monitor our workstation remotely.

However, being able to investigate a device is different from having a consistent security configuration enforced on it.

Throughout our previous lessons, we configured BitLocker, Microsoft Defender Antivirus, Windows Firewall, Attack Surface Reduction and EDR onboarding.

We now need to strengthen the underlying Windows operating system configuration without introducing settings that conflict with those existing policies.

This introduces our next implementation stage: **Windows Security Baseline and Hardening**.

Microsoft provides security baselines containing recommended security configurations. Rather than individually discovering every available Windows security setting, we can use these recommendations as a starting point.

However, applying a baseline without reviewing its configuration could introduce overlapping policies, unexpected restrictions or hardware compatibility problems.

Our objective is to establish a carefully reviewed Windows security baseline, deploy it through Microsoft Intune and verify the resulting configuration on our pilot workstation.

### 1. Understand Our Security Baseline Strategy

Our existing endpoint security architecture already contains several dedicated configuration policies.

| Security capability | Configuration owner |
|---|---|
| BitLocker | `WF-SEC-WIN-BITLOCKER` |
| Microsoft Defender Antivirus | `WF-SEC-WIN-ANTIVIRUS` |
| Windows Firewall | `WF-SEC-WIN-FIREWALL` |
| Attack Surface Reduction | `WF-SEC-WIN-ASR` |
| Endpoint detection and response | `WF-SEC-WIN-EDR-ONBOARDING` |
| Windows operating system hardening | `WF-SEC-WIN-BASELINE` — upcoming |

Our new baseline should complement these policies rather than compete with them.

For example, our Antivirus policy already configures Network Protection in Audit mode, while our ASR policy contains three rules in Block mode and fifteen rules in Audit mode.

Allowing the baseline to introduce different values for these settings could conflict with our existing security decisions.

One principle will guide our implementation:

**Each security setting should have one clear configuration owner wherever practicable.**

We will therefore follow a controlled implementation sequence:

```text
Review Microsoft baseline recommendations
                     ↓
Identify existing configuration ownership
                     ↓
Assess hardware compatibility
                     ↓
Configure the Windows security baseline
                     ↓
Create the profile without assignment
                     ↓
Capture the endpoint's existing state
                     ↓
Assign the baseline to our pilot group
                     ↓
Initiate remote device synchronisation
                     ↓
Verify policy delivery and effective settings
```

### 2. Select Our Windows Security Baseline

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```text
Endpoint security
       ↓
Security baselines
```

Our tenant displayed several available security baseline templates, including:

- Microsoft Defender for Endpoint.
- Microsoft Edge.
- Microsoft 365 Apps.
- Security Baseline for Windows 10 and later.

![Available security baseline templates in Intune]({{ '/assets/images/active-directory/wf-baseline-templates-26h2.png' | relative_url }})

During our implementation, the Windows security baseline was available in version **26H2**.

Select:

**Security Baseline for Windows 10 and later — version 26H2**

Despite its name, this baseline also applies to supported Windows 11 devices.

The available baseline versions may change over time. We will document the version used during our implementation rather than assume that every tenant will display the same template.

#### Establish Our Baseline Profile

| Reference | Wire Finance configuration |
|---|---|
| Profile name | `WF-SEC-WIN-BASELINE` |
| Platform | Windows |
| Baseline version | 26H2 |
| Scope tag | Default |
| Intended target group | `SG-DEVICES-WINDOWS-PILOT` |
| Corporate asset / VM name | `WF-LT-001` |
| Windows hostname | `DESKTOP-QDSCPUK` |
| Assigned employee | Olivia Carter — Finance Analyst |
| Initial assignment | None |

Although this profile is intended to support our wider corporate Windows security standard, we will initially validate it only on our existing pilot workstation.

Unlike an empty configuration profile, Microsoft's security baseline already contains preselected recommended settings.

Leaving a setting untouched does not necessarily mean that it is Not configured.

It may already contain a value that Intune will attempt to enforce when the profile is assigned.

We must therefore review its configuration before deployment.

### 3. Examine Our Windows Platform and Hardware Readiness

Some Windows security baseline settings depend on hardware-backed security and virtualisation capabilities.

Our pilot workstation runs within Oracle VirtualBox, so we need to establish which protections are available and operational before configuring those settings.

During our original implementation, the managed endpoint reported:

| Windows property | Observed result |
|---|---|
| Operating system edition | Windows 11 Enterprise |
| Operating system version | `10.0.26300` |
| Windows release recorded during implementation | 26H2 |
| Virtualisation platform | Oracle VirtualBox |

During our earlier virtual machine build, we installed Windows 11 Pro.

The endpoint subsequently reported Windows 11 Enterprise. Our Microsoft 365 E5 licensing provides Windows Enterprise subscription capabilities, although we did not independently capture the edition activation process.

#### Inspect Virtualisation-Based Security

On Olivia's workstation, open **Windows PowerShell as Administrator** using an appropriately authorised administrative identity.

Run:

```powershell
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard `
    -ClassName Win32_DeviceGuard |
    Select-Object VirtualizationBasedSecurityStatus,
                  SecurityServicesConfigured,
                  SecurityServicesRunning,
                  AvailableSecurityProperties |
    Format-List

Confirm-SecureBootUEFI
```

Our original inspection returned:

| Validation property | Observed result |
|---|---|
| Secure Boot | `True` |
| VirtualizationBasedSecurityStatus | `0` — VBS not enabled |
| SecurityServicesConfigured | `{0}` |
| SecurityServicesRunning | No services listed |
| AvailableSecurityProperties | `{2}` — Secure Boot reported |

![PowerShell Device Guard results before the baseline]({{ '/assets/images/active-directory/wf-baseline-vbs-predeployment.png' | relative_url }})

Secure Boot was enabled, but Virtualisation-Based Security was not active on our pilot workstation.

#### Understand the Hardware-Backed Security Capabilities

| Capability | Purpose |
|---|---|
| Virtualisation-Based Security (VBS) | Establishes an isolated environment for supported Windows security services |
| Credential Guard | Helps isolate and protect sensitive authentication material |
| Hypervisor-Protected Code Integrity (HVCI) | Helps protect kernel-mode code integrity; also known as Memory Integrity |
| Secure Boot | Helps ensure trusted boot components are used during startup |

These protections provide important security benefits on supported endpoints.

However, our current virtual machine has not demonstrated that the necessary VBS capabilities are available and operational.

During our baseline review, we identified the following initial configurations:

| Baseline area | Initial configuration |
|---|---|
| Device Guard — Credential Guard | Enabled with UEFI lock |
| Virtualization Based Technology — HVCI | Enabled with UEFI lock |

![Initial UEFI-lock defaults under Device Guard]({{ '/assets/images/active-directory/wf-baseline-device-guard-uefi-defaults.png' | relative_url }})

UEFI lock can make supported security configurations more resistant to unauthorised modification.

However, firmware-locked settings may require additional recovery procedures when changes need to be reversed.

Rather than introduce these configurations before validating the necessary hardware and recovery capabilities, we reviewed the available configuration options.

![Credential Guard dropdown with Not configured available]({{ '/assets/images/active-directory/wf-baseline-credential-guard-not-configured-option.png' | relative_url }})

The **Not configured** option allows us to exclude the setting from this baseline without explicitly disabling the underlying Windows security feature.

This does not establish that VirtualBox can never support VBS.

It establishes that we have not validated the necessary configuration on this particular virtual machine.

Our decision to defer these protections is specific to our controlled lab environment, not a recommendation to omit them from supported production endpoints.

### 4. Create Our Windows Security Baseline

Return to the Microsoft Intune admin center and navigate to:

```text
Endpoint security
       ↓
Security baselines
       ↓
Security Baseline for Windows 10 and later
       ↓
Create profile
```

Under **Basics**, enter:

```text
WF-SEC-WIN-BASELINE
```

Select **Next** to proceed to **Configuration settings**.

We will now review the baseline categories and apply our Wire Finance configuration decisions.

### 5. Configure the Windows Security Baseline

Our approach is to retain the reviewed Microsoft defaults except where we have made a deliberate Wire Finance configuration decision.

We will:

- Remove configurations that overlap with our existing dedicated endpoint security policies.
- Defer hardware-dependent protections that have not been validated on our VirtualBox workstation.
- Reserve selected capabilities for subsequent implementation lessons.
- Retain the remaining reviewed Microsoft hardening recommendations.

#### Complete Security Baseline Configuration Map

Review each configuration category in the following order.

| Configuration area | Wire Finance configuration | Reason |
|---|---|---|
| **Administrative Templates** | Retain the Microsoft defaults except for the five individual settings listed in the next table. | Preserve additional Windows hardening while maintaining existing policy ownership. |
| **Auditing** | Retain all defaults. | Establish additional Windows security auditing. |
| **Browser** | Retain all defaults. | Maintain recommended browser security restrictions. |
| **Data Protection** | All settings **Not configured**. | Defer untested direct memory access restrictions. |
| **Defender** | All settings **Not configured**. | Retain configuration ownership through `WF-SEC-WIN-ANTIVIRUS` and `WF-SEC-WIN-ASR`. |
| **Device Guard** | All settings **Not configured**. | Defer Credential Guard, VBS and related hardware-dependent protections. |
| **Device Lock** | Retain all defaults. | Maintain the configured device password requirements. |
| **Dma Guard** | All settings **Not configured**. | Avoid untested DMA restrictions on our VirtualBox workstation. |
| **Experience** | Retain all defaults. | Maintain recommended Windows experience and consumer-feature restrictions. |
| **Firewall** | All settings **Not configured**. | Retain configuration ownership through `WF-SEC-WIN-FIREWALL`. |
| **Kerberos** | Retain all defaults. | Maintain recommended Kerberos cryptographic settings. |
| **Lanman Server** | Retain all defaults. | Maintain SMB server hardening and auditing. |
| **Lanman Workstation** | Retain all defaults. | Maintain SMB client hardening and auditing. |
| **Local Policies Security Options** | Retain all defaults except **User Account Control Behavior Of The Elevation Prompt For Standard Users**, which must be set to **Prompt for credentials on the secure desktop**. | Allow authorised administrative elevation while Olivia remains a standard user. |
| **Local Security Authority** | Set **Configure Lsa Protected Process** to **Not configured**. | Defer the firmware-locked LSA protection configuration. |
| **Microsoft App Store** | Retain all defaults. | Maintain recommended application installation and gaming restrictions. |
| **Microsoft Edge** | Retain all defaults. | Maintain Microsoft Edge SmartScreen protections. |
| **Privacy** | Retain all defaults. | Maintain recommended privacy and lock-screen restrictions. |
| **Search** | Retain all defaults. | Prevent indexing of encrypted stores or items. |
| **Smart Screen** | Retain all defaults, including Enhanced Phishing Protection. | Maintain malicious content and phishing protections. |
| **Sudo** | Retain the default — **Sudo is disabled**. | Avoid introducing another elevation mechanism during our pilot. |
| **System Services** | Retain all defaults. | Maintain recommended restrictions on Xbox-related services. |
| **Task Scheduler** | Retain all defaults. | Maintain the recommended Xbox Game Save task restriction. |
| **User Rights** | All settings **Not configured**. | Avoid untested changes to sign-in, administrative and recovery rights. |
| **Virtualization Based Technology** | Set **Hypervisor Enforced Code Integrity** to **Not configured**. | Avoid enabling untested HVCI with UEFI lock. |
| **Wi-Fi Settings** | Retain all defaults. | Maintain recommended wireless connectivity restrictions. |
| **Windows Hello For Business** | All settings **Not configured**. | Reserve authentication configuration for a separate implementation stage. |
| **Windows Ink Workspace** | Retain all defaults. | Maintain the recommended lock-screen access restriction. |
| **LAPS** | Set **Backup Directory** to **Not configured**. | Reserve Windows LAPS configuration for Lesson 7. |
| **Printers** (top-level category) | Set **Configure Windows Ready Print Driver Ranking** to **Not configured**. | Defer this particular printer setting while retaining Administrative Templates printer hardening. |

**Important:** Retaining a Microsoft default means preserving its original value in the 26H2 template. It does not mean setting every configuration to Enabled.

Similarly, Not configured does not mean Disabled. It means that this particular baseline does not explicitly configure the setting.

The configuration map reflects our reviewed Wire Finance configuration, including the setting-level refinements established during our subsequent lab reimplementation.

#### Administrative Templates — Required Changes

Unlike the top-level Defender and Firewall categories, we are not setting the entire Administrative Templates category to Not configured.

Expand **Administrative Templates** and locate the following five individual settings.

| Configuration path within Administrative Templates | Setting | Wire Finance selection |
|---|---|---|
| Windows Components → BitLocker Drive Encryption → Fixed Data Drives | Deny write access to fixed drives not protected by BitLocker | **Not configured** |
| Windows Components → BitLocker Drive Encryption → Removable Data Drives | Deny write access to removable drives not protected by BitLocker | **Not configured** |
| Windows Components → Microsoft Defender Antivirus → MAPS | Configure the 'Block at First Sight' feature | **Not configured** |
| Windows Components → Microsoft Defender Antivirus → Real-time Protection | Turn on process scanning whenever real-time protection is enabled | **Not configured** |
| Windows Components → Microsoft Defender Antivirus | Turn off routine remediation | **Not configured** |

We are leaving the fixed and removable drive restrictions unconfigured because our current BitLocker implementation focuses on operating system drive protection.

The three Microsoft Defender Antivirus exclusions maintain our decision to manage antivirus configuration through a dedicated policy.

These exclusions do not establish that the corresponding antivirus protections are disabled on Windows, nor do they establish that each excluded setting is already explicitly configured by our Antivirus policy.

Any additional antivirus configuration requirements should be reviewed within our dedicated Antivirus policy.

**Retain every other Administrative Templates setting at its original 26H2 baseline value.**

#### Administrative Templates — Important Settings to Retain

To ensure that we have not accidentally removed additional hardening configurations, verify the following selected settings.

| Configuration path | Setting | Required value |
|---|---|---|
| MS Security Guide | Apply UAC restrictions to local accounts on network logons | Enabled |
| MS Security Guide | Configure SMB v1 client driver | Enabled |
| MS Security Guide | Configure MrxSmb10 driver | Disable driver (recommended) |
| MS Security Guide | Configure SMB v1 server | Disabled |
| MS Security Guide | Enable Structured Exception Handling Overwrite Protection (SEHOP) | Enabled |
| Printers | Configure Redirection Guard | Enabled — Redirection Guard Enabled |
| Printers | Limits print driver installation to Administrators | Enabled |
| System → Audit Process Creation | Include command line in process creation events | Enabled |
| System → Local Security Authority | Allow Custom SSPs and APs to be loaded into LSASS | Disabled |
| Windows Components → Auto Play Policies | Turn off Autoplay | Enabled — All drives |
| Windows Components → Auto Play Policies | Set the default behavior for AutoRun | Enabled — Do not execute any autorun commands |
| Windows Components → Event Log Service → Application | Specify the maximum log file size (KB) | Enabled — 32768 KB |
| Windows Components → Event Log Service → Security | Specify the maximum log file size (KB) | Enabled — 196608 KB |
| Windows Components → Event Log Service → System | Specify the maximum log file size (KB) | Enabled — 32768 KB |
| Windows Components → File Explorer | Configure Windows Defender SmartScreen | Enabled — Warn and prevent bypass |
| Windows Components → Windows Power Shell | Turn on PowerShell Script Block Logging | Enabled |
| Windows Components → Windows Power Shell | Log script block invocation start / stop events | False |
| Windows Components → Windows Remote Management Win RM → Win RM Client | Allow Basic authentication | Disabled |
| Windows Components → Windows Remote Management Win RM → Win RM Client | Allow unencrypted traffic | Disabled |
| Windows Components → Windows Remote Management Win RM → Win RM Client | Disallow Digest authentication | Enabled |
| Windows Components → Windows Remote Management Win RM → Win RM Service | Allow Basic authentication | Disabled |
| Windows Components → Windows Remote Management Win RM → Win RM Service | Allow unencrypted traffic | Disabled |
| Windows Components → Windows Remote Management Win RM → Win RM Service | Disallow WinRM from storing RunAs credentials | Enabled |

These are selected verification checkpoints, not an exhaustive list of the Administrative Templates settings retained.

Notice that we have retained LSASS-related hardening under Administrative Templates even though we left Configure Lsa Protected Process unconfigured within the separate top-level Local Security Authority category.

The same principle applies to Printers. Our top-level Printers setting is Not configured, while the recommended Administrative Templates printer restrictions remain configured.

Do not remove those retained settings simply because a similarly named top-level category has been excluded.

#### Additional Configuration Verification

Before completing the configuration, verify the following settings across the remaining baseline categories.

| Configuration area | Setting | Required value |
|---|---|---|
| Auditing | Account Logon Audit Credential Validation | Success and Failure |
| Auditing | Account Logon Logoff Audit Group Membership | Success |
| Auditing | Audit File Share Access | Success and Failure |
| Auditing | Detailed Tracking Audit Process Creation | Success |
| Device Lock | Device Password Enabled | Enabled |
| Device Lock | Min Device Password Length | 14 |
| Device Lock | Device Password History | 24 |
| Lanman Server | Enable Auth Rate Limiter | Enabled |
| Lanman Server | Auth Rate Limiter Delay In Ms | 2000 |
| Lanman Server | Min Smb2 Dialect | SMB 3.0.0 |
| Lanman Server | Max Smb2 Dialect | SMB 3.1.1 |
| Lanman Workstation | Min Smb2 Dialect | SMB 3.0.0 |
| Lanman Workstation | Max Smb2 Dialect | SMB 3.1.1 |
| Lanman Workstation | Enable Insecure Guest Logons | Disabled |
| Lanman Workstation | Require Encryption | Disabled |
| Local Policies Security Options | Interactive Logon Machine Inactivity Limit | 900 seconds |
| Local Policies Security Options | Microsoft Network Client Digitally Sign Communications Always | Enable |
| Local Policies Security Options | Microsoft Network Server Digitally Sign Communications Always | Enable |
| Local Policies Security Options | User Account Control Behavior Of The Elevation Prompt For Administrators | Prompt for consent on the secure desktop |
| Local Policies Security Options | User Account Control Behavior Of The Elevation Prompt For Standard Users | Prompt for credentials on the secure desktop |
| Local Security Authority | Configure Lsa Protected Process | Not configured |
| Virtualization Based Technology | Hypervisor Enforced Code Integrity | Not configured |
| Windows Hello For Business | Facial Features Use Enhanced Anti Spoofing | Not configured |
| LAPS | Backup Directory | Not configured |
| Printers | Configure Windows Ready Print Driver Ranking | Not configured |

Our configuration now preserves the intended Windows hardening recommendations while respecting our existing modular endpoint security architecture.

#### Preserve the Complete Configuration Record

The configuration tables above identify our deliberate deviations from the Microsoft baseline and selected settings that we want to verify.

They are not intended to reproduce every unchanged Microsoft default.

During our subsequent lab reimplementation, we captured the complete configuration settings, including individual setting names and selected values.

Retaining that configuration record gives us a more reliable reference for reproducing the profile, investigating configuration drift and comparing future baseline versions.

When Microsoft releases a newer baseline version, we should review its settings rather than automatically assume that retaining the new defaults will reproduce our existing configuration.

### 6. Understand the Hardening Controls We Retained

Before deploying the baseline, it is worth understanding how some of its retained settings support our wider security objectives.

#### Advanced Audit Policy

Our baseline introduces additional Windows auditing capabilities.

| Audit subcategory | Security visibility provided |
|---|---|
| Process Creation | Records successful process-creation activity |
| Credential Validation | Records applicable successful and failed credential-validation activity |
| Group Membership | Records group membership information associated with applicable logon events |
| File Share | Records applicable network-share access activity |

Process Creation auditing can generate Windows Security Event ID 4688.

Our retained Administrative Templates configuration also enables command-line information in process-creation events.

This provides additional investigation context when examining how a process was started.

Group Membership auditing should not be confused with Security Group Management auditing, which addresses changes to security group membership. Our baseline also retains the separate Security Group Management audit configuration.

These settings will support our later security operations investigations.

#### Windows Event Log Capacity

Enabling additional auditing increases the amount of security information recorded locally.

Our baseline configures the following maximum log capacities:

| Event Log | Configured maximum |
|---|---|
| Security | 192 MiB |
| Application | 32 MiB |
| System | 32 MiB |

Increasing the Security Event Log maximum provides additional capacity for retaining security events.

However, a larger log does not guarantee a particular retention period. Retention depends on event volume and the applicable log-management configuration.

It also does not automatically forward those events to Microsoft Sentinel.

Centralised log collection and retention will be introduced during our later security operations implementation.

#### PowerShell Script Block Logging

PowerShell Script Block Logging provides additional visibility into script content processed by the applicable PowerShell engine.

For supported Windows PowerShell activity, this can generate Event ID 4104 within the PowerShell Operational event log.

This will be useful when investigating administrative scripts, automation and potentially suspicious PowerShell activity.

However, recorded script content and process command lines may contain sensitive information.

Access to these logs must therefore be appropriately restricted.

We have retained these configurations, but functional event-generation tests remain separate validation activities.

#### SMB Hardening

Server Message Block (SMB) supports network file sharing and related Windows communication.

Our retained baseline settings disable SMBv1, require SMB signing and establish SMB 3.0.0 as the minimum configured client and server dialect.

This reduces exposure to legacy protocol behaviour and helps protect the integrity of SMB communication.

However, SMB signing and SMB encryption are separate capabilities.

Our Lanman Workstation configuration leaves Require Encryption disabled, meaning that encryption is not mandatory through that particular setting.

It does not prevent SMB encryption from being negotiated or required elsewhere.

The minimum SMB dialect may also affect compatibility with older file servers and network devices.

Those dependencies will require assessment before wider corporate deployment.

#### Local Password and Session Security

Our baseline retains a minimum device password length of 14 characters, a password history of 24 and an interactive inactivity limit of 900 seconds.

The inactivity limit corresponds to 15 minutes.

This helps reduce exposure associated with unattended workstations.

Because Wire Finance uses Microsoft Entra identities, we must distinguish device-level password configurations from cloud-managed workforce password requirements.

These settings do not replace Microsoft Entra password protection, authentication methods, multifactor authentication or Conditional Access.

### 7. Understand Our User Account Control Adjustment

One baseline recommendation required an intentional change to support our pilot administrative model.

Navigate to:

```text
Local Policies Security Options
              ↓
User Account Control Behavior Of The
Elevation Prompt For Standard Users
```

Confirm that the setting has been changed as follows:

| Configuration | Value |
|---|---|
| Original Microsoft baseline value | Automatically deny elevation requests |
| Wire Finance pilot value | **Prompt for credentials on the secure desktop** |

During our Windows Autopilot implementation, we configured Olivia's Windows account type as Standard.

We do not want her normal workforce identity to possess routine administrative privileges.

However, our controlled lab still requires an authorised administrator to perform tasks that need elevation, such as inspecting security configurations and troubleshooting endpoint problems.

Automatically denying elevation requests would prevent our normal credential-based elevation workflow.

By selecting Prompt for credentials on the secure desktop, Windows can request the credentials of an appropriately authorised administrator.

This does not grant Olivia administrative privileges.

```text
Olivia's standard Windows session
                 ↓
Administrative action requested
                 ↓
UAC credential prompt on secure desktop
                 ↓
Authorised administrator credentials required
                 ↓
Administrative operation
```

Retain the existing administrator elevation-prompt setting:

**Prompt for consent on the secure desktop**

The administrator and standard-user prompt settings serve different purposes.

In a production environment, an organisation may choose a stricter elevation model supported by dedicated privilege-management or remote-support capabilities.

Our selected configuration supports the controlled administrative activities required during this lab.

We will strengthen our local administrator credential-management model during the Windows LAPS lesson.

### 8. Create the Baseline Without Assigning It

We have now reviewed our intended configuration.

However, finishing the configuration does not mean that we are ready to deploy it.

We will deliberately separate profile creation from policy assignment.

Configure the remaining wizard sections as follows:

| Wizard section | Wire Finance selection |
|---|---|
| Profile name | `WF-SEC-WIN-BASELINE` |
| Scope tags | Default |
| Included groups | None |
| Excluded groups | None |

If the Windows pilot group has already been selected within the wizard, remove it before creating the profile.

Select **Review + create**.

Review the selected security settings and confirm that no device group is included.

Select **Create**.

Return to:

```text
Security Baseline for Windows 10 and later
                     ↓
Profiles
```

Locate:

`WF-SEC-WIN-BASELINE`

Our original implementation reported:

| Profile property | Observed result |
|---|---|
| Profile name | `WF-SEC-WIN-BASELINE` |
| Baseline version | 26H2 |
| Assigned | No |

![Created profile with Assigned No]({{ '/assets/images/active-directory/wf-baseline-profile-created-unassigned.png' | relative_url }})

We have successfully created our Windows security baseline without deploying it to any endpoint.

This gives us a controlled checkpoint before introducing the configuration to Olivia's workstation.

### 9. Capture the Endpoint's Pre-Deployment Security State

Before assigning the baseline, we need to establish which security configurations are already effective on Windows.

Otherwise, a successful deployment report would not tell us which protections actually changed.

#### Verify Existing BitLocker Protection

On Olivia's workstation, open elevated Windows PowerShell and run:

```powershell
Get-BitLockerVolume -MountPoint C: |
    Select-Object MountPoint, VolumeStatus,
                  ProtectionStatus, EncryptionPercentage
```

Also confirm Secure Boot:

```powershell
Confirm-SecureBootUEFI
```

Our original results were:

| Validation property | Observed result |
|---|---|
| Operating system volume | `C:` |
| Volume status | FullyEncrypted |
| Protection status | On |
| Encryption percentage | 100% |
| Secure Boot | True |

![BitLocker and Secure Boot verified before the baseline]({{ '/assets/images/active-directory/wf-baseline-bitlocker-before-deployment.png' | relative_url }})

This confirms that our previously established disk-protection configuration remained operational before introducing the Windows security baseline.

#### Inspect the Existing Audit Configuration

Run:

```powershell
auditpol /get /category:*
```

During our original inspection, four selected audit subcategories reported:

| Audit subcategory | Before deployment |
|---|---|
| Process Creation | No Auditing |
| Credential Validation | No Auditing |
| Group Membership | No Auditing |
| File Share | No Auditing |

![Audit policy before the baseline]({{ '/assets/images/active-directory/wf-baseline-auditing-before-deployment.png' | relative_url }})

These four settings provide useful before-and-after validation targets.

Our intended baseline explicitly configures them, while the original endpoint state showed that they were not yet enabled.

When reproducing this implementation, some auditing settings may already be configured through Windows defaults or other policies.

Record the actual starting state rather than changing an existing configuration simply to reproduce our original results.

#### Inspect the Existing SMB Configuration

Run:

```powershell
Get-SmbServerConfiguration |
    Select-Object EnableSMB1Protocol,
                  EnableSMB2Protocol,
                  RequireSecuritySignature

Get-SmbClientConfiguration |
    Select-Object EnableInsecureGuestLogons,
                  RequireSecuritySignature
```

Our original inspection established:

| SMB property | Observed result |
|---|---|
| SMB server — SMBv1 | Disabled |
| SMB server — SMBv2/3 | Enabled |
| SMB server — signing required | True |
| SMB client — signing required | True |
| SMB client — insecure guest logons | Disabled |

Several of our intended SMB security settings were already effective before deploying the baseline.

We should therefore not present them as newly introduced protections simply because our baseline contains corresponding settings.

The baseline establishes our intended centrally managed configuration.

#### Inspect the Security Event Log Maximum

Run:

```powershell
Get-WinEvent -ListLog Security |
    Select-Object LogName, MaximumSizeInBytes
```

Our original endpoint returned:

```text
LogName            : Security
MaximumSizeInBytes : 20971520
```

This corresponds to 20 MiB.

![SMB client and Event Log checks before deployment]({{ '/assets/images/active-directory/wf-baseline-smb-client-eventlog-before.png' | relative_url }})

Our intended baseline configures a maximum of 192 MiB.

This provides another useful post-deployment validation target.

#### Confirm Recovery Readiness

Operating system hardening can affect administrative access, authentication, application behaviour and device recovery.

Before deploying these changes, verify that:

- An authorised administrator can retrieve the current BitLocker recovery password.
- Appropriate administrative access remains available.
- A suitable recovery or rollback mechanism exists.
- Sufficient storage capacity is available for any planned virtual machine backup or snapshot.

During our original implementation, we discussed taking a powered-off VirtualBox snapshot as an additional recovery point.

However, our host computer had approximately 30 GB of available storage, which introduced a storage-capacity concern.

A snapshot can consume additional disk space as the virtual machine continues operating and should not be treated as an independent backup of the entire virtual machine.

As established during our BitLocker implementation, a recoverable virtual machine backup should account for the virtual disk, machine configuration, virtual TPM state and relevant EFI/NVRAM information.

We did not capture evidence confirming that the proposed snapshot was completed or that a fresh recovery-key access check was performed immediately before the original baseline deployment.

These remain limitations of our historical implementation evidence.

For our current deployment, confirm recovery readiness before assigning the policy.

### 10. Assign the Windows Security Baseline

Return to the Intune admin center and navigate to:

```text
Endpoint security
       ↓
Security baselines
       ↓
Security Baseline for Windows 10 and later
       ↓
Profiles
       ↓
WF-SEC-WIN-BASELINE
       ↓
Properties
       ↓
Assignments
```

Edit the assignment and configure:

| Assignment setting | Wire Finance configuration |
|---|---|
| Included groups | `SG-DEVICES-WINDOWS-PILOT` |
| Excluded groups | None |
| Intended endpoint | `DESKTOP-QDSCPUK` |
| Scope tag | Default |

Confirm that the Windows pilot group contains the correct Microsoft Entra device object associated with our enrolled workstation.

Remember that this group uses Assigned membership.

Save the assignment.

We have now made the Windows security baseline applicable to our pilot workstation.

### 11. Initiate Remote Device Synchronisation

As established during our BitLocker implementation, we do not want to wait for the next automatic device check-in every time we create or assign a security policy during our lab.

We will therefore initiate a remote synchronisation to accelerate policy delivery and validation.

From the Microsoft Intune admin center, navigate to:

```text
Devices
   ↓
Windows
   ↓
Windows devices
   ↓
DESKTOP-QDSCPUK
   ↓
Sync
```

Select **Sync** and confirm the action if prompted.

Ensure that the virtual machine is running and has an active internet connection.

Our original remote synchronisation produced:

| Synchronisation stage | Observed result |
|---|---|
| Notifying device | Completed |
| Policies | 8 of 8 succeeded |
| Application stage | Completed |
| Script stage | Completed |

![Completed remote sync from Intune]({{ '/assets/images/active-directory/wf-baseline-intune-remote-sync-completed.png' | relative_url }})

The synchronisation was requested and monitored through Intune.

We did not need Olivia to manually initiate the management check-in from Windows Settings.

This demonstrates how our IT administrators can manage corporate endpoints remotely.

However, successful device synchronisation does not independently establish that every baseline setting has been successfully applied or become effective on Windows.

We must still inspect the named baseline profile's deployment status.

### 12. Verify Baseline Deployment in Intune

Return to:

```text
Endpoint security
       ↓
Security baselines
       ↓
Security Baseline for Windows 10 and later
       ↓
Profiles
       ↓
WF-SEC-WIN-BASELINE
```

Open **Device assignment status**.

Generate the report if necessary and locate `DESKTOP-QDSCPUK`.

Our original deployment produced:

| Assignment status | Count |
|---|---:|
| Success | **1** |
| Pending | 0 |
| Not applicable | 0 |
| Error | 0 |
| Conflict | 0 |

![Baseline device assignment succeeded]({{ '/assets/images/active-directory/wf-baseline-device-assignment-success.png' | relative_url }})

Intune reported successful baseline deployment to our pilot endpoint.

#### Review Individual Configuration Results

Open **Per setting status**.

During our original implementation, the entries we examined reported Succeeded, including configurations associated with:

- Advanced audit policy.
- SMBv1 restrictions.
- User Account Control.
- Windows Event Log settings.

We did not independently inspect every row of the full historical per-setting report.

When reviewing individual results, pay attention to the selected configuration rather than only the setting name.

For example:

```text
Allow Basic authentication — Succeeded
```

This does not mean Basic authentication was enabled.

Our selected value was:

```text
Disabled
```

Succeeded indicates that Intune reported successful processing of the selected configuration.

We must interpret the setting's name together with its configured value.

### 13. Verify the Auditing Changes on Windows

Intune's successful deployment report is encouraging, but we also need to verify the resulting Windows configuration.

Return to Olivia's workstation and open elevated Windows PowerShell.

Repeat our four targeted audit-policy checks:

```powershell
auditpol /get /subcategory:"Process Creation"

auditpol /get /subcategory:"Credential Validation"

auditpol /get /subcategory:"Group Membership"

auditpol /get /subcategory:"File Share"
```

Our original post-deployment inspection returned:

| Audit subcategory | Before deployment | After deployment |
|---|---|---|
| Process Creation | No Auditing | **Success** |
| Credential Validation | No Auditing | **Success and Failure** |
| Group Membership | No Auditing | **Success** |
| File Share | No Auditing | **Success and Failure** |

![Auditing enabled after baseline deployment]({{ '/assets/images/active-directory/wf-baseline-auditing-after-deployment.png' | relative_url }})

Our endpoint's effective audit configuration now matched the intended baseline values for all four selected subcategories.

The post-deployment evidence also confirmed that BitLocker remained FullyEncrypted with Protection On.

Notice that the local PowerShell and `auditpol` commands did not configure these settings.

**Intune delivered the configuration centrally.**

The local commands provided independent evidence of the resulting Windows configuration.

Functional event-generation tests for every configured audit subcategory remain separate validation activities.

### 14. Verify the Security Event Log Configuration

Our baseline configures the Security Event Log maximum as:

```text
196608 KB
```

The corresponding Windows Event Log maximum should be:

```text
201326592 bytes
```

Run:

```powershell
Get-WinEvent -ListLog Security |
    Select-Object LogName, MaximumSizeInBytes |
    Format-List
```

During our original implementation, this check produced an unexpected result.

Although Intune reported that the Event Log setting had succeeded, Windows still returned:

```text
LogName            : Security
MaximumSizeInBytes : 20971520
```

The effective maximum remained at 20 MiB.

This raised an important troubleshooting question:

**Had Intune failed to deliver the configuration, or had Windows not yet applied it to the effective Event Log settings?**

If your endpoint already reports the intended 192 MiB maximum, record the successful result.

If the effective value remains different from the delivered configuration, investigate the discrepancy using the following troubleshooting procedure.

---

### Troubleshooting — Security Event Log Size Does Not Match the Policy

Our original Windows security baseline deployment reported Success, and the selected auditing configurations were already effective.

However, the Security Event Log maximum had not immediately changed to the intended value.

Rather than manually change the configuration, we investigated the delivered policy and the effective Windows setting.

#### Step 1 — Inspect the Effective Event Log Configuration

Run:

```powershell
wevtutil gl Security
```

This command displays configuration information associated with the Windows Security Event Log, including its effective maximum size.

#### Step 2 — Inspect the Delivered Policy Registry Value

Run:

```powershell
Get-ItemProperty `
    -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\EventLog\Security" `
    -Name MaxSize `
    -ErrorAction SilentlyContinue
```

This command allows us to inspect the corresponding policy registry value without modifying it.

Our original investigation produced:

| Configuration source | Reported value |
|---|---|
| Delivered policy registry value | `196608` KB |
| Intended maximum | 192 MiB |
| Effective Security Event Log maximum | `20971520` bytes |
| Current effective maximum | 20 MiB |

![Policy value and effective Event Log size differed]({{ '/assets/images/active-directory/wf-baseline-eventlog-policy-vs-effective.png' | relative_url }})

The intended registry policy value was present.

However, the effective Event Log maximum had not yet changed.

The difference was not simply a result of comparing different measurement units:

```text
196608 KB × 1024 = 201326592 bytes

201326592 bytes ÷ 1024 ÷ 1024 = 192 MiB
```

The existing effective maximum was:

```text
20971520 bytes ÷ 1024 ÷ 1024 = 20 MiB
```

Windows genuinely continued using its earlier effective configuration.

#### Step 3 — Investigate Whether a Restart Is Required

During our investigation, we established that the virtual machine had not been restarted since deploying the baseline.

There was no need to edit the registry manually or force the Event Log maximum through a local configuration command.

The VM was restarted, and we repeated the validation.

Our original implementation record does not establish whether the restart was initiated locally or remotely.

In a production environment, any necessary restart should be coordinated through an approved maintenance process to avoid unnecessary employee disruption.

#### Step 4 — Recheck the Effective Event Log Maximum

After the virtual machine restarted, run:

```powershell
Get-WinEvent -ListLog Security |
    Select-Object LogName, MaximumSizeInBytes |
    Format-List
```

Our original endpoint returned:

```text
LogName            : Security
MaximumSizeInBytes : 201326592
```

![Security Event Log maximum after restart]({{ '/assets/images/active-directory/wf-baseline-eventlog-after-restart.png' | relative_url }})

The effective Security Event Log maximum now matched our intended 192 MiB configuration.

| Configuration state | Effective maximum |
|---|---|
| Before baseline deployment | 20 MiB |
| After policy delivery, before restart | 20 MiB |
| After restart | **192 MiB** |

This establishes that the intended policy value had been delivered before the effective Windows configuration reflected it.

Following the restart, the effective maximum matched our intended configuration.

It does not establish that every Windows Event Log policy requires a restart.

The important lesson is that successful policy delivery and effective operating system configuration are not always reflected at the same moment.

We must validate the resulting endpoint state rather than assume that a successful Intune report provides complete assurance.

---

### 15. Verify That Our Existing Security Policies Remain Healthy

Our Windows security baseline was never intended to replace the individual security policies established during our earlier lessons.

After deployment, return to Intune and review the reported status of those policies.

Our original implementation showed:

| Existing security policy | Observed Intune result |
|---|---|
| `WF-SEC-WIN-ANTIVIRUS` | Succeeded |
| `WF-SEC-WIN-FIREWALL` | Succeeded |
| `WF-SEC-WIN-ASR` | Succeeded |
| `WF-SEC-WIN-EDR-ONBOARDING` | Succeeded |

Our post-deployment Windows inspection also confirmed that BitLocker remained FullyEncrypted with Protection On.

These results provide evidence that our earlier security policies continued reporting successfully following baseline deployment.

However, successful policy reports do not independently prove that every previously validated security behaviour remains unchanged.

Where stronger assurance is required, repeat the relevant endpoint-side validation procedures from our earlier lessons.

For example:

```powershell
Get-MpComputerStatus

Get-MpPreference

Get-NetFirewallProfile -PolicyStore ActiveStore

Get-Service -Name Sense
```

These are recommended additional regression-validation checks.

A complete repeated functional test of every Antivirus, Firewall, ASR and EDR capability was not captured during our original baseline implementation.

### 16. Understand the Device and User Check-In Count

During our review of the existing security policies, one Intune report displayed:

```text
2 Succeeded
```

This initially appeared unusual because our Windows pilot contained only one managed virtual workstation.

Had another device somehow received our policy?

To investigate, we opened:

**Device and user check-in status → View report**

The report contained:

| Device | Reporting identity | Result |
|---|---|---|
| `DESKTOP-QDSCPUK` | System account | Success |
| `DESKTOP-QDSCPUK` | Olivia's signed-in account | Success |

![Device and user context records for one pilot]({{ '/assets/images/active-directory/wf-baseline-dual-checkin-system-user.png' | relative_url }})

The user identifier is masked in our publication screenshot.

Both records were associated with the same Windows endpoint.

The count therefore represented two reporting contexts rather than two separate managed devices.

```text
DESKTOP-QDSCPUK
        │
        ├── System reporting context
        │          └── Success
        │
        └── User reporting context
                   └── Success

Total reporting records: 2
Total distinct devices: 1
```

We did not need to remove the device, modify the assignment or recreate the working policy.

The detailed report explained the apparent discrepancy.

When reviewing Intune dashboards, we must understand what the displayed count represents rather than automatically interpret every successful check-in record as a separate device.

### 17. Our Windows Security Baseline Validation Checkpoint

We have now configured, deployed and validated selected aspects of our Windows security baseline.

| Validation activity | Recorded Wire Finance result |
|---|---|
| Policy name | `WF-SEC-WIN-BASELINE` |
| Baseline version | 26H2 |
| Initial assignment | None — reviewed before deployment |
| Final pilot assignment | `SG-DEVICES-WINDOWS-PILOT` |
| Target endpoint | `DESKTOP-QDSCPUK` |
| Remote Intune synchronisation | Completed |
| Synchronisation policy operations | 8 of 8 succeeded |
| Baseline device assignment | 1 Success |
| Reported assignment errors | 0 |
| Reported assignment conflicts | 0 |
| Selected per-setting results | Succeeded |
| Process Creation auditing | Success — verified |
| Credential Validation auditing | Success and Failure — verified |
| Group Membership auditing | Success — verified |
| File Share auditing | Success and Failure — verified |
| Security Event Log maximum | 20 MiB → 192 MiB after restart |
| BitLocker | FullyEncrypted; Protection On |
| Antivirus, Firewall, ASR and EDR | Still reporting Succeeded |
| Two successful device and user check-in records | Explained — one device, two reporting contexts |
| VBS, Credential Guard, HVCI and DMA protection | Intentionally not configured within this baseline |
| Standard-user UAC | Prompt for credentials on the secure desktop |
| Windows Hello for Business | Not configured within this baseline |
| Windows LAPS | Reserved for Lesson 7 |

The configuration record establishes our intended policy settings.

The original implementation evidence establishes successful deployment and the targeted Windows validation results.

However, several activities remain outstanding or were not independently evidenced:

- Complete historical per-setting deployment-report inspection.
- Functional validation of every configured auditing capability.
- Independent post-deployment verification of every Event Log maximum.
- Complete post-baseline Antivirus, Firewall, ASR and EDR regression testing.
- Broader application, printer, SMB and hardware compatibility assessment.
- Completed pre-deployment VM snapshot and fresh recovery-key access verification during the original implementation.
- Full recovery rehearsal.

Our result is therefore a verified baseline deployment on one VirtualBox pilot, not an enterprise-wide compatibility assessment.

### Where This Takes Us

Throughout our endpoint security implementation, we have established several complementary security capabilities.

| Security capability | Primary purpose |
|---|---|
| BitLocker | Protect organisational information stored on the endpoint |
| Microsoft Defender Antivirus | Detect and remediate malicious content and activity |
| Windows Defender Firewall | Control network communication |
| Attack Surface Reduction | Reduce exposure to commonly exploited application behaviours |
| Microsoft Defender for Endpoint | Provide centralised endpoint security visibility and investigation |
| Windows Security Baseline | Establish additional operating system hardening and auditing configurations |

Our workstation now has centrally managed security policies, additional Windows hardening and centralised endpoint security visibility.

However, protecting the operating system is different from protecting the administrative credentials that can control it.

A shared, unmanaged or repeatedly reused local administrator password can undermine many of the security controls we have established.

We therefore need to strengthen our local administrative-access model.

This introduces our next implementation stage: **Account Protection and Windows Local Administrator Password Solution (Windows LAPS).**

We will investigate the existing local administrator account, establish our intended password-management configuration, configure password backup through Microsoft Entra ID and validate the resulting behaviour on our Windows pilot.

As with our previous implementations, we will distinguish successful policy delivery from actual password management, authorised password retrieval and administrative credential usage.

**Next: Account Protection and Windows LAPS — Lesson 7.**

---

#### References

- [Microsoft Learn — Security baselines for Windows in Intune](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/overview)
- [Microsoft Learn — Configure security baseline profiles](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/configure-baselines)
- [Microsoft Learn — Monitor security baselines](https://learn.microsoft.com/en-gb/mem/intune/protect/security-baselines-monitor)
- [Microsoft Learn — Windows MDM security baseline settings (26H2)](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/ref-windows-mdm-settings?pivots=mdm-26h2)
- [Microsoft Learn — EventLogService Policy CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-eventlogservice)