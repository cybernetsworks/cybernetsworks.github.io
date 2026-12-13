---
layout: lesson
title: "Windows Security Baseline and Hardening — Pilot Deployment and Validation"
series: wire-finance
parent: endpoint-security-and-compliance-implementation
order: 6
description: "Customise the Windows 26H2 Intune security baseline around our existing endpoint policies, deploy it remotely to the pilot, and verify its effect on Windows auditing and event logging."
---

Our Windows pilot workstation is now onboarded to Microsoft Defender for Endpoint.

We have established centralised security visibility, retrieved endpoint process telemetry through Advanced Hunting, and investigated our first controlled security alert.

However, being able to investigate a device is different from having a consistent security configuration enforced on it.

Throughout our previous lessons, we have configured individual security controls covering BitLocker, Microsoft Defender Antivirus, Windows Firewall, Attack Surface Reduction, and EDR onboarding.

We now need to strengthen the underlying Windows operating system configuration without introducing settings that conflict with those existing policies.

This introduces our next implementation stage: **Windows Security Baseline and Hardening**.

Microsoft provides security baselines containing recommended security configurations. However, applying a baseline without reviewing its settings could introduce unnecessary restrictions, duplicate existing configurations, or disrupt legitimate business activities.

Our objective is to review Microsoft's recommendations, retain the settings appropriate for Wire Finance, and validate their actual effect on our pilot workstation.

### 1. Understand Our Security Baseline Strategy

A security baseline provides a collection of recommended configuration settings intended to strengthen the security posture of a device or application.

Rather than individually discovering every available Windows security setting, we can use Microsoft's recommendations as a starting point.

However, a security baseline is not automatically appropriate for every organisation or device.

Our existing endpoint security architecture already contains several dedicated configuration policies.

| Security capability | Existing policy |
| ------------------- | --------------- |
| BitLocker | `WF-SEC-WIN-BITLOCKER` |
| Microsoft Defender Antivirus | `WF-SEC-WIN-ANTIVIRUS` |
| Windows Firewall | `WF-SEC-WIN-FIREWALL` |
| Attack Surface Reduction | `WF-SEC-WIN-ASR` |
| Endpoint detection and response | `WF-SEC-WIN-EDR-ONBOARDING` |
| Windows operating system hardening | `WF-SEC-WIN-BASELINE` — upcoming |

Our new baseline should complement these configurations rather than compete with them.

We will therefore follow a controlled implementation approach.

```text
Review Microsoft baseline recommendations
                     ↓
Identify existing configuration ownership
                     ↓
Assess hardware and application compatibility
                     ↓
Retain appropriate hardening settings
                     ↓
Remove unnecessary configuration overlaps
                     ↓
Create the baseline without assignment
                     ↓
Capture the endpoint's existing state
                     ↓
Assign to the Windows pilot group
                     ↓
Validate the effective Windows configuration
```

One principle will guide our implementation:

**Each security setting should have one clear configuration owner wherever practicable.**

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
| --------- | -------------------------- |
| Profile name | `WF-SEC-WIN-BASELINE` |
| Platform | Windows |
| Baseline version | 26H2 |
| Scope tag | Default |
| Intended security-policy target | `SG-DEVICES-WINDOWS-PILOT` |
| Corporate asset / VM name | `WF-LT-001` |
| Windows hostname | `DESKTOP-QDSCPUK` |
| Assigned employee | Olivia Carter — Finance Analyst |
| Initial assignment | None — review before deployment |

Our Windows security baseline is intended to become part of the wider Wire Finance endpoint security standard.

However, we will initially validate it only on our existing pilot workstation.

#### Why Are We Not Assigning the Baseline Immediately?

Unlike an empty configuration profile, Microsoft's security baseline already contains preselected recommended settings.

Leaving a setting untouched does not necessarily mean that it is Not configured.

It may already contain a configuration value that Intune will attempt to enforce when the profile is assigned.

Before deploying our baseline, we must therefore understand which settings are selected and whether they align with our existing security architecture.

### 3. Examine Our Windows Platform and Hardware Readiness

Some Windows security baseline settings depend on hardware-backed security and virtualisation capabilities.

Our pilot workstation runs within Oracle VirtualBox, so we need to establish which protections are available and operational before configuring those settings.

During our original implementation, the managed endpoint reported:

| Windows property | Observed result |
| ---------------- | --------------- |
| Operating system edition | Windows 11 Enterprise |
| Operating system version | `10.0.26300` |
| Windows release | 26H2 |
| Virtualisation platform | Oracle VirtualBox |
| Network configuration | NAT only — our current lab standard |

During our earlier virtual machine build, we installed Windows 11 Pro.

The endpoint subsequently reported Windows 11 Enterprise.

Our Microsoft 365 E5 licensing includes Windows Enterprise subscription capabilities, which can support an edition upgrade from an appropriately licensed and activated Windows Pro installation.

However, we did not independently capture the subscription activation process during this implementation.

We will therefore retain Windows 11 Enterprise as the observed operating system edition without presenting the precise upgrade mechanism as separately verified.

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

These commands allow us to investigate the endpoint's virtualisation-based security configuration and Secure Boot state.

Our original results were:

| Validation property | Observed result |
| ------------------- | --------------- |
| Secure Boot | `True` |
| `VirtualizationBasedSecurityStatus` | `0` — VBS not enabled |
| `SecurityServicesConfigured` | `{0}` |
| `SecurityServicesRunning` | No services listed |
| `AvailableSecurityProperties` | `{2}` — Secure Boot reported |

![PowerShell Device Guard results before the baseline]({{ '/assets/images/active-directory/wf-baseline-vbs-predeployment.png' | relative_url }})

Secure Boot was enabled, but Virtualisation-Based Security was not active on our pilot endpoint.

#### Understanding Virtualisation-Based Security

Virtualisation-Based Security (VBS) uses hardware virtualisation and the Windows hypervisor to establish an isolated security environment.

Several Windows security capabilities can use this environment.

| Capability | Primary purpose |
| ---------- | --------------- |
| Virtualisation-Based Security | Establishes an isolated environment for supported security services |
| Credential Guard | Helps isolate and protect sensitive authentication material |
| Hypervisor-Protected Code Integrity (HVCI) | Helps protect kernel-mode code integrity |
| Secure Boot | Helps ensure that trusted boot components are used during startup |

HVCI is also commonly referred to as Memory Integrity.

These protections can provide significant security benefits on supported corporate endpoints.

However, our existing VM configuration has not yet demonstrated that the required VBS capabilities are available and operational.

This does not establish that VirtualBox can never support VBS.

It establishes that we have not validated the necessary configuration on this particular virtual machine.

#### Review the Baseline's Firmware-Locked Defaults

During our baseline review, the initial settings under Device Guard and Virtualization Based Technology included:

| Baseline area | Initial recommended configuration |
| ------------- | --------------------------------- |
| Credential Guard | Enabled with UEFI lock |
| HVCI | Enabled with UEFI lock |

![Initial UEFI-lock defaults under Device Guard]({{ '/assets/images/active-directory/wf-baseline-device-guard-uefi-defaults.png' | relative_url }})

UEFI lock can make supported security configurations more resistant to unauthorised modification.

However, firmware-locked configurations may also require additional recovery procedures when changes need to be reversed.

We do not want to introduce those dependencies before establishing that our virtual machine can support the intended security capabilities.

During our configuration review, we identified that the relevant setting supported a **Not configured** selection.

![Credential Guard dropdown with Not configured available]({{ '/assets/images/active-directory/wf-baseline-credential-guard-not-configured-option.png' | relative_url }})

This allows us to exclude that configuration from our current baseline without explicitly disabling the underlying security feature.

#### Not Configured Is Not the Same as Disabled

This distinction is particularly important when reviewing security baselines.

| Configuration | Meaning |
| ------------- | ------- |
| Enabled | The policy explicitly configures the capability to be enabled |
| Disabled | The policy explicitly configures the capability to be disabled |
| Not configured | The policy does not impose a configuration for that setting |

Selecting Not configured does not establish that a feature is disabled on Windows.

Its resulting state may depend on existing configurations, other policies, Windows defaults, licensing and hardware capabilities.

For our initial VirtualBox pilot, we will defer selected hardware-dependent protections until their requirements and recovery procedures have been validated.

This is a lab-specific implementation decision, not a recommendation to omit these protections from supported production devices.

### 4. Create and Review Our Windows Security Baseline

Return to the Intune security baseline template:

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

Select **Next** to proceed to Configuration settings.

Review the available configuration categories, including Administrative Templates, operating system security settings, auditing, authentication, firewall, and other endpoint-hardening controls.

Our objective is not to disable Microsoft's recommended configurations indiscriminately.

Instead, we will identify:

- Settings already managed by our dedicated endpoint security policies.
- Hardware-dependent settings that have not been validated on our VM.
- Settings reserved for a later implementation lesson.
- Additional hardening configurations that are appropriate for our current pilot.

### 5. Remove Unnecessary Configuration Overlaps

During our Microsoft Defender Antivirus implementation, we configured Network Protection in Audit mode.

During our ASR implementation, we established three rules in Block mode and fifteen rules in Audit mode.

Accepting different Defender settings within the Windows security baseline could introduce overlapping configurations that do not align with those decisions.

The same consideration applies to our existing Firewall and BitLocker policies.

Configure the following baseline areas as Not configured where indicated.

| Baseline configuration area | Wire Finance selection | Reason |
| --------------------------- | ---------------------- | ------ |
| Defender | Not configured | Retain existing Antivirus and ASR policy ownership |
| Firewall | Not configured | Retain `WF-SEC-WIN-FIREWALL` ownership |
| Device Guard | Not configured | Defer VBS, Credential Guard and related settings until supported hardware is validated |
| Virtualization Based Technology | Not configured | Avoid untested HVCI and UEFI-lock configurations |
| Data Protection / Dma Guard | Not configured | Defer untested hardware-backed DMA restrictions |
| Local Security Authority | Not configured | Defer the baseline's firmware-locked protection option |
| User Rights | Not configured | Avoid untested changes to sign-in and recovery rights |
| Windows Hello for Business | Not configured | Leave authentication configuration outside this baseline |
| LAPS | Not configured | Reserve local administrator password management for our next lesson |
| Printers — top-level category | Not configured | Defer the specific printer control in that category |
| Overlapping BitLocker / Defender Administrative Templates | Not configured | Retain existing dedicated policy ownership |

These selections reflect the configuration used during our original implementation.

They are not a complete export of every individual setting within the 26H2 baseline.

When reproducing this configuration, review each applicable setting rather than assume that every similarly named category has identical configuration requirements.

#### Be Careful With Settings in Multiple Categories

Some Windows security capabilities appear in more than one configuration area.

For example, we left the top-level Printers category unconfigured.

However, separate printer-related settings under:

```text
Administrative Templates
          ↓
Printers
```

remained configured, including print-driver and RPC restrictions.

Similarly, leaving the Local Security Authority category unconfigured did not remove every LSASS-related security setting from Administrative Templates.

We should therefore not conclude that an entire security capability has been excluded simply because one category is set to Not configured.

Review the individual settings and their intended configuration ownership.

#### Why Are We Deferring Windows LAPS?

Windows LAPS will provide a dedicated mechanism for managing and protecting local administrator passwords.

We intend to introduce that capability separately through our Account Protection and Windows LAPS implementation.

Keeping LAPS unconfigured within this baseline allows us to establish its configuration, recovery permissions and validation procedure independently.

### 6. Retain the Additional Windows Hardening Settings

After reviewing the configuration overlaps and hardware-dependent settings, we retained selected Microsoft hardening recommendations.

These settings introduce additional protections that are not already owned by our earlier dedicated policies.

#### Advanced Audit Policy

Retain the following audit configurations:

| Audit subcategory | Wire Finance configuration |
| ----------------- | -------------------------- |
| Process Creation | **Success** |
| Credential Validation | **Success and Failure** |
| Group Membership | **Success** |
| File Share | **Success and Failure** |

These settings establish additional Windows security auditing.

| Audit subcategory | Security visibility provided |
| ----------------- | ---------------------------- |
| Process Creation | Records successful process creation activity |
| Credential Validation | Records applicable successful and failed credential-validation activity |
| Group Membership | Records group membership information associated with applicable logon events |
| File Share | Records applicable access to network shares |

These audit configurations will support our later security operations investigations.

For example, Process Creation auditing can produce Windows Security Event ID 4688 when a new process is created.

However, enabling Process Creation auditing alone does not necessarily establish that full process command-line information will be included in every event.

That requires its own applicable configuration.

Similarly, Group Membership auditing should not be confused with Security Group Management auditing, which addresses changes to security group membership.

Our selected settings provide specific auditing capabilities rather than comprehensive logging of every identity and security activity.

#### Windows Event Log Configuration

Retain the following maximum Event Log sizes:

| Event Log | Configured maximum |
| --------- | ------------------ |
| Security | `196608` KB — 192 MiB |
| Application | `32768` KB — 32 MiB |
| System | `32768` KB — 32 MiB |

Increasing the Security Event Log maximum provides additional local capacity for security event records.

This becomes particularly relevant as we enable more auditing categories.

However, increasing an Event Log's maximum size does not establish a guaranteed retention period.

Actual retention depends on event volume, log configuration and collection behaviour.

These settings also do not automatically forward Windows events to Microsoft Sentinel.

Centralised log collection and retention will be introduced during our later security operations implementation.

#### PowerShell Script Block Logging

Retain:

**PowerShell Script Block Logging = Enabled**

Script Block Logging provides additional visibility into PowerShell script content processed by the applicable PowerShell engine.

This can support investigations involving administrative scripts, automation and potentially suspicious PowerShell activity.

For supported Windows PowerShell activity, Script Block Logging can generate Event ID 4104 within the PowerShell Operational event log.

However, recorded script content may include sensitive information.

Access to those logs must therefore be appropriately restricted.

We have retained this configuration but have not independently performed a Script Block Logging functional test during this lesson.

#### SMB Security Configuration

Retain the following SMB-related hardening settings:

| Security control | Wire Finance configuration |
| ---------------- | -------------------------- |
| SMBv1 | Disabled through the relevant settings |
| SMB signing | Required |

Server Message Block (SMB) supports network file sharing and related Windows communication.

SMBv1 is an older protocol that introduces unnecessary security exposure where modern SMB versions can be used.

Disabling SMBv1 reduces reliance on that legacy protocol.

Requiring SMB signing helps protect the integrity of SMB communication.

However, these settings do not establish that SMB communication is encrypted.

SMB signing and SMB encryption are separate security capabilities.

Our pilot will retain support for modern SMB versions while we evaluate the impact of the hardened configuration.

Compatibility with legacy file servers and other network devices will require separate assessment before wider deployment.

#### Local Security and Session Settings

Retain the following values:

| Security setting | Wire Finance configuration |
| ---------------- | -------------------------- |
| Interactive inactivity limit | `900` seconds |
| Minimum device password length | `14` characters |
| Password history | `24` passwords |

The inactivity limit corresponds to:

```text
900 seconds ÷ 60 = 15 minutes
```

This helps reduce the exposure associated with an unattended workstation by enforcing the applicable Windows session inactivity behaviour.

The device password settings establish local password-policy requirements.

Because our Wire Finance workforce uses Microsoft Entra identities, we must distinguish local Windows password policies from the cloud-managed password requirements governing organisational identities.

These settings do not replace Microsoft Entra authentication policies, password protection, multifactor authentication, or Conditional Access.

We will address those requirements within our identity security implementation.

#### Other Retained Hardening Settings

Our baseline also retained applicable Microsoft recommendations covering:

- Microsoft Defender SmartScreen.
- Additional SMB protocol restrictions.
- Remote-management safeguards.
- Administrative Templates printer protections.
- Additional Windows auditing configurations.

These settings formed part of our original baseline review.

However, we did not capture a complete setting-by-setting export of every retained default.

The values explicitly documented in this lesson represent our selected configuration decisions and targeted validation evidence.

Before approving the profile for production deployment, we would maintain a more comprehensive configuration register.

### 7. Adjust User Account Control for Standard Users

One of Microsoft's recommended baseline settings required an intentional adjustment for our pilot support model.

Within the configuration settings, navigate to:

```text
Local Policies Security Options
              ↓
User Account Control Behavior Of The
Elevation Prompt For Standard Users
```

The original baseline default was:

**Automatically deny elevation requests**

We changed this setting to:

**Prompt for credentials on the secure desktop**

| Configuration property | Value |
| ---------------------- | ----- |
| Microsoft baseline default | Automatically deny elevation requests |
| Wire Finance pilot configuration | Prompt for credentials on the secure desktop |

#### Why Are We Changing This Setting?

During our Windows Autopilot configuration, we selected Standard as Olivia's account type.

We do not want Olivia's normal workforce identity to possess routine administrative privileges.

However, our pilot support model still requires a supported method for an authorised administrator to perform tasks that require elevation.

Examples may include:

- Investigating endpoint configuration problems.
- Running authorised administrative diagnostics.
- Installing approved software that requires elevated privileges.
- Performing controlled recovery and maintenance activities.

By selecting Prompt for credentials on the secure desktop, Windows can request credentials belonging to an appropriately authorised administrative identity.

This does not grant Olivia administrative privileges.

The distinction is between the employee requesting an elevated action and the authorised administrator providing the credentials required to perform it.

```text
Olivia's standard Windows session
                 ↓
Action requires administrative privileges
                 ↓
User Account Control credential prompt
                 ↓
Authorised administrator credentials required
                 ↓
Approved administrative operation
```

The administrator's credentials should not be disclosed to Olivia or stored insecurely for future use.

In a production environment, a more restrictive support model might automatically deny elevation requests and use dedicated endpoint privilege-management or remote support capabilities.

Our selected configuration supports the controlled administrative activities required during this lab implementation.

We will strengthen our local administrator credential-management model during the Windows LAPS lesson.

### 8. Create the Baseline Without Assigning It

We have now reviewed our intended Windows security configuration.

However, finishing the configuration does not mean that we are ready to deploy it.

We will deliberately separate profile creation from policy assignment.

During our original implementation, the Windows pilot group had initially been selected within the profile wizard.

Before creating the profile, we removed that assignment.

Configure the following:

| Wizard section | Wire Finance selection |
| -------------- | ---------------------- |
| Profile name | `WF-SEC-WIN-BASELINE` |
| Scope tags | Default |
| Included groups | None |
| Excluded groups | None |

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

Our original profile reported:

| Profile property | Observed result |
| ---------------- | --------------- |
| Profile name | `WF-SEC-WIN-BASELINE` |
| Baseline version | 26H2 |
| Assigned | No |

![Created profile with Assigned No]({{ '/assets/images/active-directory/wf-baseline-profile-created-unassigned.png' | relative_url }})

We have successfully created our Windows security baseline without deploying it to any endpoint.

This provides a controlled checkpoint before introducing the configuration to Olivia's workstation.

### 9. Capture the Endpoint's Pre-Deployment Security State

Before assigning the baseline, we need to establish which security settings are already effective on Windows.

Otherwise, a successful deployment report would not tell us which configurations changed as a result of our implementation.

#### Verify Existing BitLocker Protection

On Olivia's workstation, open elevated Windows PowerShell.

Run:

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
| ------------------- | --------------- |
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

During our original inspection, the following selected audit subcategories reported:

| Audit subcategory | Before deployment |
| ----------------- | ----------------- |
| Process Creation | No Auditing |
| Credential Validation | No Auditing |
| Group Membership | No Auditing |
| File Share | No Auditing |

![Audit policy before the baseline]({{ '/assets/images/active-directory/wf-baseline-auditing-before-deployment.png' | relative_url }})

These four subcategories provide useful before-and-after validation targets.

Our intended baseline explicitly configures them, while the current endpoint state shows that they are not yet enabled.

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
| ------------ | --------------- |
| SMB server — SMBv1 | Disabled |
| SMB server — SMBv2/3 | Enabled |
| SMB server — signing required | True |
| SMB client — signing required | True |
| SMB client — insecure guest logons | Disabled |

These results show that several of our intended SMB security settings were already effective before deploying the new baseline.

We should therefore not present them as newly introduced protections simply because our baseline also contains corresponding settings.

Our baseline establishes the intended centrally managed configuration, while the endpoint inspection provides evidence of its existing state.

#### Inspect the Security Event Log Maximum

Run:

```powershell
Get-WinEvent -ListLog Security |
    Select-Object LogName, MaximumSizeInBytes
```

Our original endpoint reported:

```text
LogName            : Security
MaximumSizeInBytes : 20971520
```

This corresponds to 20 MiB.

![SMB client and Event Log checks before deployment]({{ '/assets/images/active-directory/wf-baseline-smb-client-eventlog-before.png' | relative_url }})

Our intended baseline configures a maximum of 192 MiB.

We will use this difference as another targeted post-deployment validation check.

#### Review Our Recovery Readiness

Operating system hardening can affect authentication, application behaviour, administrative access and device recovery.

Before introducing these changes, we should establish an appropriate recovery strategy.

For our VirtualBox pilot, we discussed creating a powered-off virtual machine snapshot as an additional recovery point.

However, the host computer had approximately 30 GB of available storage.

This introduced a storage-capacity consideration.

VirtualBox snapshots can consume additional disk space as the virtual machine continues operating. A snapshot should also not be treated as an independent backup of the entire virtual machine.

As established during our BitLocker implementation, a recoverable backup should account for the virtual disk, machine configuration, virtual TPM state and relevant EFI/NVRAM information.

Before deploying similar configurations in a production environment, verify:

- An appropriate and recoverable backup or rollback mechanism exists.
- The current BitLocker recovery password can be retrieved by an authorised administrator.
- Required recovery credentials and administrative access remain available.
- The effect of removing or changing the proposed policies is understood.
- Sufficient storage capacity exists for the selected recovery mechanism.

During our original implementation, we did not capture evidence confirming that the proposed snapshot was completed.

We also did not capture a fresh BitLocker recovery-key access check immediately before deploying this baseline.

These recovery-readiness activities therefore remain outstanding in our evidence register.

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
| ------------------ | -------------------------- |
| Included groups | `SG-DEVICES-WINDOWS-PILOT` |
| Excluded groups | None |
| Intended endpoint | `DESKTOP-QDSCPUK` |
| Scope tag | Default |

Confirm that the Windows pilot device group contains our intended Microsoft Entra device object.

Save the assignment.

We have now made the Windows security baseline applicable to our pilot workstation.

This is the point at which Intune can deliver the configured settings during the device's management check-in.

### 11. Initiate a Remote Device Synchronisation

Our Wire Finance employees may work remotely from different locations.

We should not require an administrator to be physically present beside every workstation simply to request a management check-in.

During our pilot, we will initiate synchronisation centrally through Intune.

Navigate to:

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

Select **Sync**.

Our original remote synchronisation produced the following results:

| Synchronisation stage | Observed result |
| --------------------- | --------------- |
| Notifying device | Completed |
| Policies | 8 of 8 succeeded |
| Application stage | Completed |
| Script stage | Completed |

![Completed remote sync from Intune]({{ '/assets/images/active-directory/wf-baseline-intune-remote-sync-completed.png' | relative_url }})

The synchronisation was requested and monitored through the Intune admin center.

We did not need Olivia to manually open the Windows Settings application to initiate the management check-in.

However, the overall synchronisation summary does not independently establish that every setting within our new baseline has become effective on Windows.

We still need to investigate the named profile's deployment status and the endpoint's actual configuration.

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

Where necessary, generate the report and locate `DESKTOP-QDSCPUK`.

Our original deployment produced:

| Assignment status | Count |
| ----------------- | ----- |
| Success | **1** |
| Pending | 0 |
| Not applicable | 0 |
| Error | 0 |
| Conflict | 0 |

![Baseline device assignment succeeded]({{ '/assets/images/active-directory/wf-baseline-device-assignment-success.png' | relative_url }})

Intune reported successful deployment of the Windows security baseline to our pilot endpoint.

#### Review Individual Configuration Results

Open:

**Per setting status**

During our original implementation, the configuration entries we inspected reported Succeeded.

These included settings associated with:

- Advanced audit policy.
- SMBv1 restrictions.
- User Account Control.
- Windows Event Log configuration.

However, we did not export and independently inspect every row of the complete per-setting report.

We will therefore retain the distinction between the selected settings we examined and a comprehensive setting-by-setting validation.

#### Understand What Succeeded Means

When reviewing an individual configuration result, pay attention to the actual selected value rather than only the setting's name.

For example, our report included:

```text
Allow Basic authentication — Succeeded
```

Our selected configuration for the applicable setting was:

```text
Disabled
```

Succeeded indicates that Intune reported successful processing of the selected configuration.

It does not mean that Basic authentication was enabled simply because the setting's name contains the word Allow.

This distinction applies throughout our endpoint security reporting.

### 13. Verify the Auditing Changes on Windows

Return to Olivia's workstation and open elevated Windows PowerShell.

We previously established that four selected audit subcategories reported No Auditing.

We will now repeat those targeted checks.

Run:

```powershell
auditpol /get /subcategory:"Process Creation"

auditpol /get /subcategory:"Credential Validation"

auditpol /get /subcategory:"Group Membership"

auditpol /get /subcategory:"File Share"
```

Our original post-deployment inspection returned:

| Audit subcategory | Before deployment | After deployment |
| ----------------- | ----------------- | ---------------- |
| Process Creation | No Auditing | **Success** |
| Credential Validation | No Auditing | **Success and Failure** |
| Group Membership | No Auditing | **Success** |
| File Share | No Auditing | **Success and Failure** |

![Auditing enabled after baseline deployment]({{ '/assets/images/active-directory/wf-baseline-auditing-after-deployment.png' | relative_url }})

The endpoint's effective audit configuration now matches our intended baseline settings for all four selected subcategories.

Our post-deployment evidence also confirmed that BitLocker remained FullyEncrypted with Protection On.

This demonstrates that the baseline introduced the intended auditing configuration while preserving the verified disk-protection state.

#### Local Validation vs Central Configuration

Notice that our PowerShell and `auditpol` commands were used to inspect the endpoint.

We did not use them to configure the audit settings locally.

Intune delivered the security configuration centrally.

The local commands provided additional evidence that the intended settings became effective on Windows.

These results verify the selected audit-policy configuration.

However, we have not yet generated and correlated representative security events for every configured audit subcategory.

That functional logging validation will become particularly relevant during our security operations implementation.

### 14. Verify the Security Event Log Configuration

Our baseline configured:

```text
Security Event Log maximum = 196608 KB
```

We expect the corresponding effective Windows Event Log maximum to be:

```text
201326592 bytes
```

To verify the configuration, run:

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

This raised an important troubleshooting question.

**Had Intune failed to deliver the configuration, or had Windows not yet applied it to the effective Event Log settings?**

---

### Troubleshooting — Security Event Log Size Does Not Initially Match the Policy

Our original Windows security baseline deployment reported Success.

The selected audit settings were also effective on the endpoint.

However, the Security Event Log maximum had not immediately changed from 20 MiB to our intended 192 MiB.

Rather than manually change the log configuration, we needed to investigate the difference between the delivered policy and the effective Windows setting.

#### Step 1 — Inspect the Effective Event Log Configuration

Run:

```powershell
wevtutil gl Security
```

This command displays configuration information associated with the Windows Security Event Log.

We can use it to inspect the effective maximum log size and other relevant log properties.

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
| -------------------- | -------------- |
| Delivered policy registry value | `196608` KB |
| Intended maximum | 192 MiB |
| Effective Security Event Log maximum | `20971520` bytes |
| Current effective maximum | 20 MiB |

![Policy value and effective Event Log size differed]({{ '/assets/images/active-directory/wf-baseline-eventlog-policy-vs-effective.png' | relative_url }})

The intended policy registry value was present.

However, the effective Event Log maximum had not yet changed.

#### Step 3 — Understand the Different Units

The registry policy value was expressed in kilobytes, while the Event Log inspection returned bytes.

Our intended configuration was:

```text
196608 KB × 1024 = 201326592 bytes

201326592 bytes ÷ 1024 ÷ 1024 = 192 MiB
```

The existing effective configuration was:

```text
20971520 bytes ÷ 1024 ÷ 1024 = 20 MiB
```

The difference was therefore not simply a result of comparing different measurement units.

Windows genuinely continued using the earlier effective maximum.

#### Step 4 — Investigate Whether a Restart Is Required

During our investigation, we established that the virtual machine had not been restarted since the baseline deployment.

Rather than modify the registry manually or use a local command to force the intended Event Log size, we restarted the endpoint and repeated the validation.

In a production environment, any required restart should be coordinated through an approved maintenance process to avoid unnecessary disruption to employee activity.

Our original documentation does not establish whether the restart was initiated locally or remotely.

We will therefore not claim that a remote restart was performed.

#### Step 5 — Recheck the Effective Event Log Maximum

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

The effective Security Event Log maximum now matched our intended configuration of 192 MiB.

| Configuration state | Effective maximum |
| ------------------- | ----------------- |
| Before baseline deployment | 20 MiB |
| After policy delivery, before restart | 20 MiB |
| Delivered policy value | 192 MiB |
| After restart | **192 MiB** |

#### What Did This Troubleshooting Experience Establish?

Our investigation demonstrated that the intended policy value had been delivered before the effective Windows configuration reflected it.

Following the restart, the effective Event Log maximum matched the intended policy.

```text
Intune reports policy success
               ↓
Registry policy value present
               ↓
Effective Event Log maximum unchanged
               ↓
Endpoint restart
               ↓
Effective maximum matches intended configuration
```

We should not interpret this result as proof that every Windows Event Log configuration requires a restart.

It establishes the behaviour observed during our particular pilot implementation.

The important lesson is that policy delivery and effective operating system configuration are not always reflected at the same moment.

We must validate the resulting endpoint state rather than assume that a successful administrative report provides complete assurance.

### 15. Verify That Our Existing Security Policies Remain Operational

Our Windows security baseline was never intended to replace the individual endpoint security policies established during our earlier lessons.

After deploying it, we need to investigate whether those existing configurations continue reporting successfully.

Return to the Intune admin center and review the following policies:

| Existing security policy | Observed Intune result |
| ------------------------ | ---------------------- |
| `WF-SEC-WIN-ANTIVIRUS` | Succeeded |
| `WF-SEC-WIN-FIREWALL` | Succeeded |
| `WF-SEC-WIN-ASR` | Succeeded |
| `WF-SEC-WIN-EDR-ONBOARDING` | Succeeded |

Our post-deployment Windows inspection also confirmed that BitLocker remained FullyEncrypted with Protection On.

These results provide useful evidence that our previously established security configurations continued reporting successfully following the baseline deployment.

However, successful policy reports do not independently prove that every previously validated security behaviour remains unchanged.

For stronger assurance, we should repeat the relevant endpoint-side checks where necessary.

For example:

```powershell
Get-MpComputerStatus

Get-MpPreference

Get-NetFirewallProfile -PolicyStore ActiveStore

Get-Service -Name Sense
```

These are additional regression-validation activities derived from our earlier lessons.

We did not capture a complete repeated functional test of every Antivirus, Firewall, ASR and EDR capability during this baseline implementation.

### 16. Understand the Device and User Check-In Count

During our review of the existing security policies, one Intune report displayed:

```text
2 Succeeded
```

This initially appeared unusual.

Our Windows pilot contains only one managed virtual workstation.

Had another device somehow received our security policy?

To investigate, we opened:

**Device and user check-in status → View report**

The report contained the following records:

| Device | Reporting identity | Result |
| ------ | ------------------ | ------ |
| `DESKTOP-QDSCPUK` | System account | Success |
| `DESKTOP-QDSCPUK` | Olivia's signed-in account | Success |

![Device and user context records for one pilot]({{ '/assets/images/active-directory/wf-baseline-dual-checkin-system-user.png' | relative_url }})

The user identifier is masked in our publication screenshot.

Both reporting records were associated with the same Windows endpoint.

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

We did not need to remove the device, modify the group assignment, or recreate the working policy.

The detailed report explained the apparent discrepancy.

When reviewing Intune dashboards, we must understand what the displayed count represents.

A device-and-user reporting count should not automatically be interpreted as the number of distinct managed devices.

### 17. Additional Troubleshooting Considerations

Our Windows security baseline introduces a broad collection of operating system configurations.

The following considerations will help us investigate potential issues during the pilot.

| Observation | Investigation and response |
| ----------- | -------------------------- |
| Baseline profile reports Assigned: No | Confirm whether the profile was intentionally created without assignment. Add the pilot device group only when ready. |
| Device assignment remains Pending | Verify the assigned group membership, device connectivity, management check-in and named profile status. |
| Existing security policies report conflicts | Identify overlapping settings and establish the intended configuration owner before modifying policies. |
| VBS or Credential Guard is not active | Investigate hardware capabilities, virtualisation support and security requirements before introducing the configuration. |
| A setting reports Succeeded but is not effective | Compare the delivered policy with the actual Windows configuration and investigate any processing or restart requirements. |
| Two successful check-in records appear for one device | Inspect the detailed report and distinguish user and system reporting contexts. |
| Standard-user elevation behaviour changes unexpectedly | Review the effective UAC configuration and available authorised administrative access. |
| An approved printer or file share stops working | Investigate the applicable printer, RPC or SMB security requirement before introducing an approved exception. |
| Security Event Log fills rapidly | Review audit volume, maximum log size, retention behaviour and future centralised collection requirements. |

Our objective is not to make every configuration succeed by disabling security protections whenever a problem appears.

We must investigate the actual requirement, determine the affected configuration, and make a controlled correction.

### Our Windows Security Baseline Validation Checkpoint

We have now created, deployed and validated selected aspects of our Windows security baseline.

| Validation activity | Recorded Wire Finance result |
| ------------------- | ---------------------------- |
| Policy name | `WF-SEC-WIN-BASELINE` |
| Baseline version | 26H2 |
| Operating system edition | Windows 11 Enterprise |
| Initial assignment | None — intentionally reviewed before deployment |
| Final pilot assignment | `SG-DEVICES-WINDOWS-PILOT` |
| Target endpoint | `DESKTOP-QDSCPUK` |
| Remote Intune synchronisation | Completed |
| Synchronisation policy operations | 8 of 8 succeeded |
| Baseline device assignment | 1 Success |
| Reported assignment errors | 0 |
| Reported assignment conflicts | 0 |
| Selected per-setting results | Succeeded |
| Complete per-setting report export | Not captured |
| Process Creation auditing | Success — verified |
| Credential Validation auditing | Success and Failure — verified |
| Group Membership auditing | Success — verified |
| File Share auditing | Success and Failure — verified |
| Security Event Log maximum before deployment | 20 MiB |
| Delivered Security Event Log policy | 192 MiB |
| Effective maximum after restart | 192 MiB — verified |
| Application and System Event Log maximum | 32 MiB each — configured, not independently revalidated |
| PowerShell Script Block Logging | Configured; functional logging test outstanding |
| SMB security settings | Existing secure state verified before deployment |
| BitLocker | FullyEncrypted; Protection On |
| Antivirus policy | Still reporting Succeeded |
| Firewall policy | Still reporting Succeeded |
| ASR policy | Still reporting Succeeded |
| EDR onboarding policy | Still reporting Succeeded |
| Complete post-baseline security regression testing | Not yet performed |
| Two device and user check-in records | Explained — one device, two reporting contexts |
| VBS, Credential Guard and HVCI | Intentionally not configured in this baseline |
| DMA protection configuration | Deferred pending hardware validation |
| Standard-user UAC configuration | Prompt for credentials on the secure desktop — configured |
| Windows Hello for Business | Not configured in this baseline |
| Windows LAPS | Reserved for our next lesson |
| Completed pre-deployment VM snapshot | Not evidenced |
| Fresh pre-deployment recovery-key access check | Not evidenced |
| Full recovery rehearsal | Not yet performed |
| Wider corporate deployment | Not yet authorised |

Our Windows security baseline has been successfully delivered to our pilot endpoint.

We have verified meaningful configuration changes through targeted Windows inspection, including the four advanced audit subcategories and the increased Security Event Log maximum.

We have also preserved our existing BitLocker protection state and confirmed that our earlier endpoint security policies continue reporting successfully.

However, this remains a controlled deployment on one VirtualBox workstation.

It does not establish that every security baseline setting has been functionally tested or that every application, printer, administrative workflow and hardware configuration across Wire Finance will be compatible.

### Where This Takes Us

Throughout our endpoint security implementation, we have introduced multiple complementary protection capabilities.

| Security capability | Primary purpose |
| ------------------- | --------------- |
| BitLocker | Protect organisational information stored on the endpoint |
| Microsoft Defender Antivirus | Detect and remediate malicious content and activity |
| Windows Defender Firewall | Control network communication |
| Attack Surface Reduction | Reduce exposure to commonly exploited application behaviours |
| Microsoft Defender for Endpoint | Provide centralised endpoint security visibility and investigation |
| Windows Security Baseline | Establish additional operating system hardening and auditing configurations |

Our workstation now has centrally managed security policies, additional Windows hardening configurations and centralised endpoint security visibility.

However, protecting the operating system is different from protecting the administrative credentials that can control it.

A shared, unmanaged or repeatedly reused local administrator password can undermine many of the security controls we have established.

We therefore need to strengthen our local administrative-access model.

This introduces our next implementation stage: **Account Protection and Windows Local Administrator Password Solution (Windows LAPS).**

We will investigate the existing local administrator account, establish our intended password-management configuration, configure organisational password backup through Microsoft Entra ID, and validate the resulting behaviour on our Windows pilot.

As with our previous implementations, we will distinguish between successful policy delivery, actual password management, authorised password retrieval, and administrative credential usage.

**Next: Account Protection and Windows LAPS — establishing secure local administrator password management.**

---

**Microsoft references:**

- [Security baselines for Windows in Intune](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/overview)
- [Configure security baseline profiles](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/configure-baselines)
- [Monitor security baselines](https://learn.microsoft.com/en-gb/mem/intune/protect/security-baselines-monitor)
- [Windows MDM security baseline settings — 26H2](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/ref-windows-mdm-settings?pivots=mdm-26h2)
- [Virtualisation-Based Security](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-vbs)
- [Configure Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure)
- [Windows security auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings)
- [EventLogService Policy CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-eventlogservice)
- [Windows subscription activation](https://learn.microsoft.com/en-us/windows/deployment/windows-subscription-activation)
- [User Account Control settings](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration)