---
layout: lesson
title: "BitLocker Encryption and Recovery-Key Protection"
series: wire-finance
parent: endpoint-security-and-compliance-implementation
order: 1
description: "Configure and verify Microsoft Intune BitLocker protection for the first Wire Finance Windows endpoint, including TPM startup, Entra recovery-key escrow, and the Event 853 virtual optical-drive troubleshooting case."
---

Our first Wire Finance workstation is now managed through Microsoft Intune.

But consider what could happen if Olivia's corporate laptop were lost or stolen.

Even if her Windows account were protected by a strong password and multifactor authentication, someone could potentially attempt to access the information stored on the device's drive outside the normal Windows sign-in process.

This introduces our first endpoint security control: **BitLocker drive encryption**.

BitLocker protects data at rest by encrypting the contents of a drive. When correctly configured, it helps prevent unauthorised access to stored information if the device or its storage is accessed outside the trusted operating environment.

For Wire Finance, we will configure BitLocker through Microsoft Intune, validate its actual protection state on our pilot workstation, and establish a recovery mechanism through Microsoft Entra ID.

### 1. Confirm Our Pilot Deployment Scope

During our earlier implementation, we established separate device groups for corporate provisioning and controlled endpoint security deployment.

For our BitLocker implementation, we will use the following:

| Reference | Wire Finance Configuration |
|---|---|
| Corporate asset / VM name | WF-LT-001 |
| Windows hostname | DESKTOP-QDSCPUK |
| Assigned employee | Olivia Carter — Finance Analyst |
| Security-policy target | SG-DEVICES-WINDOWS-PILOT |
| BitLocker policy | WF-SEC-WIN-BITLOCKER |

Unlike SG-DEVICES-AUTOPILOT-CORPORATE, our Windows pilot device group uses Assigned membership.

Before creating the encryption policy, open the Microsoft Entra admin center and navigate to:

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
Confirm that the correct Microsoft Entra device object for DESKTOP-QDSCPUK is present.

If the device has not already been added, follow the membership procedure established during our Post-Deployment Validation lesson.

Where necessary, compare the Microsoft Entra Device ID with the corresponding identifier in the Intune managed-device record.

We should also confirm that the device has a healthy Intune management connection and a current check-in.

By deliberately targeting our pilot group, we can introduce encryption without automatically affecting every corporate endpoint.

### 2. Check the Endpoint's Encryption Readiness

Before applying encryption settings, we need to understand the device's existing configuration.

We should not assume that Windows is unencrypted simply because we have not yet created a BitLocker policy.

Similarly, we should not assume that our virtual TPM and recovery environment are operational simply because they were configured during the virtual machine build.

On Olivia's workstation, open Windows PowerShell as Administrator using an appropriately authorised administrative identity.

Run:

```powershell
Get-Tpm
Confirm-SecureBootUEFI
Get-BitLockerVolume -MountPoint 'C:'
reagentc /info
```

These commands allow us to investigate four important areas.

| Command | Purpose |
|---|---|
| Get-Tpm | Inspects the Trusted Platform Module and its readiness |
| Confirm-SecureBootUEFI | Confirms whether Secure Boot is enabled |
| Get-BitLockerVolume | Examines the existing encryption and protection state |
| reagentc /info | Displays Windows Recovery Environment configuration |

**Verify TPM Readiness**

![PowerShell Get-Tpm showing the virtual TPM enabled and ready]({{ '/assets/images/active-directory/wf-bitlocker-tpm-ready.png' | relative_url }})

Our virtual machine reported that its TPM was present, enabled, activated, owned, and ready.

The **Trusted Platform Module (TPM)** provides cryptographic capabilities that BitLocker can use to protect access to the drive's encryption keys.

For our virtual machine, this functionality is provided through the virtual TPM configured in Oracle VirtualBox.

We will use TPM-backed startup protection without requiring Olivia to enter a separate BitLocker PIN every time Windows starts.

**Verify Secure Boot**

![Secure Boot returns True]({{ '/assets/images/active-directory/wf-bitlocker-secure-boot.png' | relative_url }})

The Confirm-SecureBootUEFI command returned:

```
True
```

Secure Boot helps protect the startup process against unauthorised boot components.

Together with our TPM and UEFI configuration, it supports the trusted startup environment required for our intended silent BitLocker deployment.

Verify Windows Recovery Environment

![Windows Recovery Environment status enabled]({{ '/assets/images/active-directory/wf-bitlocker-winre-enabled.png' | relative_url }})

The Windows Recovery Environment reported:

```
Windows RE status: Enabled
```

Windows Recovery Environment (WinRE) provides recovery and troubleshooting capabilities when Windows cannot start normally.

Its readiness is also an important prerequisite for our intended silent encryption configuration.

**Examine the Existing Encryption State**

```powershell
manage-bde -status C:
```

Our initial endpoint checks produced the following results:

| Check | Observed Result |
|---|---|
| TPM | Present, enabled, activated, owned and ready |
| Secure Boot | True |
| Windows Recovery Environment | Enabled |
| Operating system volume | C: — approximately 78.92 GB |
| Conversion status | Used Space Only Encrypted |
| Percentage encrypted | 100% |
| Encryption method | XTS-AES 128 |
| Protection status | Off | 
| Key protectors | None |

This introduces an important distinction.

Our operating system drive was already encrypted, but BitLocker protection was not active. In some cases protection status would already be **On**

Windows had prepared the encrypted volume without establishing the final TPM and recovery-password protectors.

An encrypted volume without active key protection does not provide the intended protection against unauthorised offline access.

| Encryption property | What it tells us |
|---|---|
| Percentage encrypted | How much of the applicable volume encryption process has completed |
| Encryption method | Which cryptographic algorithm protects the volume |
| Protection status | Whether BitLocker key protection is active |
| Key protectors | Which mechanisms protect access to the volume encryption key |

Our objective is therefore to establish active BitLocker protection and recovery-key management, rather than unnecessarily decrypting and re-encrypting the volume.

**A drive reporting 100% encrypted is not necessarily a drive with active BitLocker protection.**

**Prepare a Recovery Point Before Proceeding**

Disk encryption affects our ability to access the operating system and its stored data.

Before introducing the encryption policy, preserve a recoverable, powered-off copy of our VirtualBox machine.

The recovery copy should include:

- The virtual hard disk and any snapshot dependencies.
- The virtual machine configuration.
- EFI and NVRAM-related machine state.
- The virtual TPM state.

Copying only the VDI file may not preserve everything required to recover the original virtual machine faithfully.

Store the backup securely, particularly because our initial volume does not yet have active BitLocker protection.

Do not run an identity-duplicate copy alongside the original enrolled device.

We must also confirm that the endpoint does not have another unsupported disk-encryption product that could conflict with BitLocker.

This gives us a recovery strategy before making changes to the device's encryption configuration.

### 3. Create Our BitLocker Policy in Microsoft Intune

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```
Endpoint security
       ↓
Disk encryption
       ↓
Create Policy
```

Configure the folowing:

| Field | Selection |
|---|---|
| Platform | Windows |
| Profile | BitLocker |

Select **Create**

Under **Basics**, enter:

| Field | Value |
| Name | WF-SEC-WIN-BITLOCKER |
| Description | Wire Finance corporate BitLocker encryption and recovery protection — pilot deployment |

This policy will establish our initial operating system drive encryption configuration.

We are keeping disk encryption separate from our antivirus, firewall, attack-surface reduction, and other security policies so that each control can be configured and validated independently.

### 4. Configure the BitLocker Settings

Under Configuration settings, configure the following values.

General BitLocker Settings

| Setting | Wire Finance Configuration |
|---|---|
| Require Device Encryption | Enabled |
| Allow Warning For Other Disk Encryption | Disabled |
| Allow Standard User Encryption | Enabled |
| Configure Recovery Password Rotation | Refresh on for Entra ID-joined devices |
| Provide the unique identifiers for your organisation | Not configured |
| Choose drive encryption method and cipher strength | Not configured |

These settings establish the foundation of our intended silent encryption configuration.

**Require Device Encryption — Enabled**

We want encryption to be an organisational security requirement rather than an optional employee decision.

Intune will deliver the required encryption configuration to the targeted device.

We will subsequently verify whether Windows has successfully activated protection.

**Allow Warning For Other Disk Encryption — Disabled**

This setting suppresses the warning that would otherwise require user interaction concerning existing disk encryption.

It supports our intended silent deployment.

However, suppressing the warning does not remove the possibility of conflicts with third-party encryption products.

That is why we investigated the endpoint's existing encryption state before applying the policy.

In a wider production deployment, we would assess the existing encryption products across the targeted device population before using this setting.

**Allow Standard User Encryption — Enabled**

During our Windows Autopilot configuration, we deliberately selected Standard as Olivia's account type.

We do not want to grant her local administrator privileges simply to establish disk encryption.

Enabling this setting supports silent BitLocker activation for devices used by standard employees, provided the other deployment requirements are satisfied.

**Configure Recovery Password Rotation**

We will enable recovery-password rotation for Microsoft Entra joined devices.

A BitLocker recovery password may need to be retrieved when an authorised administrator assists with device recovery.

Automatic recovery-password rotation after use helps reduce the risk associated with continued use of a previously disclosed recovery password.

Configuring rotation does not mean that we have already tested a recovery event or verified that rotation has occurred.

Those would require separate validation activities.

**Encryption Method and Cipher Strength — Not Configured**

Our operating system volume already uses:

```
XTS-AES 128
```

We are deliberately leaving the encryption-method setting unconfigured rather than introducing a different encryption algorithm during this initial deployment.

XTS-AES is an encryption mode designed for storage protection, and AES-128 provides strong cryptographic protection.

Although an organisation may choose XTS-AES 256 according to its security and regulatory requirements, our immediate objective is to activate protection and establish recovery-key escrow using the existing encrypted volume.

Changing an existing BitLocker volume's encryption algorithm generally requires decrypting and re-encrypting the volume.

We are not introducing that additional activity during this pilot.

Leaving this setting unconfigured also means that we have not established an explicit organisation-wide cipher-strength requirement through this policy.

### 5. Configure Operating System Drive Protection

Expand the **Operating System Drives** configuration section.

Configure the following settings.

**Operating System Drive Encryption and Startup Authentication**


| Setting | Wire Finance Configuration |
|---|---|
| Enforce drive encryption type on operating system drives | Enabled |
| Select encryption type | Used Space Only encryption |
| Require additional authentication at startup | Enabled |
| Configure TPM startup | Require TPM |
| Allow BitLocker without a compatible TPM | False |
| Configure TPM startup PIN | Do not allow startup PIN with TPM |
| Configure TPM startup key | Do not allow startup key with TPM |
| Configure TPM startup key and PIN | Do not allow startup key and PIN with TPM |

**Why Used Space Only Encryption?**

BitLocker supports different approaches to encrypting a volume.

| Encryption type | Behaviour |
|---|---|
| Used Space Only | Encrypts existing allocated data and encrypts new data as it is written |
| Full encryption | Encrypts the entire volume, including currently unused space |

Used-space-only encryption is particularly suitable for newly prepared devices that have not previously stored sensitive organisational information.

Full-volume encryption may be more appropriate for previously used drives where deleted data could remain in unallocated space.

Our pilot is a freshly installed Windows virtual machine, and its existing encryption state already reports Used Space Only Encrypted.

We will retain this configuration.

However, Windows silent-encryption behaviour can also depend on the device's hardware capabilities and existing volume state. We should not assume that this policy selection will force every silent deployment to use the same encryption type.

The actual conversion status must be verified on each device.

**Why Are We Using TPM-Only Startup Protection?**

Our objective is to establish drive protection without introducing unnecessary interaction during normal Windows startup.

By requiring TPM startup authentication and disallowing startup PINs and startup keys, we are establishing our intended TPM-only startup configuration.

Under normal trusted startup conditions, the TPM allows Windows to access the protected operating system volume.

Olivia will still need to authenticate using her organisational Windows account.

These are two separate security activities:

```
Power on the device
         ↓
Trusted startup measurements
         ↓
TPM-backed BitLocker unlock
         ↓
Windows sign-in
         ↓
Olivia's organisational authentication
         ↓
Windows desktop
```

BitLocker protects access to the encrypted drive, while Windows sign-in establishes the identity of the employee using the workstation.

A TPM-only configuration provides a relatively seamless startup experience, although organisations with stronger physical-security requirements may consider additional pre-boot authentication.

For our initial Wire Finance pilot, TPM-only startup supports the silent deployment experience we intend to validate.

**Operating System Drive Recovery Settings**

Configure the following recovery options:

| Setting | Wire Finance Configuration |
| Choose how BitLocker-protected operating system drives can be recovered | Enabled |
| Configure user storage of BitLocker recovery information | Require 48-digit recovery password |
| Allow 256-bit recovery key (`OSRecoveryKeyUsageDropDown_Name`) | Do not allow |
| Allow data recovery agent | False |
| Configure storage of recovery information to AD DS | Store recovery passwords and key packages |
| Save recovery information to AD DS for OS drives | True |
| Do not enable BitLocker until recovery information is stored to AD DS for OS drives | True |
| Omit recovery options from the setup wizard | True |
| Configure pre-boot recovery message and URL | Not configured |

![Reviewed BitLocker OS drive and recovery settings in Intune]({{ '/assets/images/active-directory/wf-bitlocker-policy-settings.png' | relative_url }})

**Understanding Our Recovery Configuration**

BitLocker needs a recovery mechanism for situations where the normal startup protector cannot unlock the drive.

Examples may include changes to the firmware, TPM, boot configuration, or other components involved in trusted startup.

For Wire Finance, we will require a 48-digit numerical recovery password.

Our intended recovery model is:

```
BitLocker operating system drive
                 │
                 ├── TPM protector
                 │   Normal trusted startup
                 │
                 └── Recovery password protector
                     Authorised recovery when required
```

The recovery password provides an alternative means of unlocking the encrypted volume.

It must therefore be treated as highly sensitive information.

**Why Do Some Settings Refer to AD DS?**

Some BitLocker recovery settings retain terminology associated with Active Directory Domain Services (AD DS).

However, our Wire Finance environment is cloud-only.

We have not deployed an on-premises Active Directory domain or domain controllers.

For our Microsoft Entra joined device, we intend the recovery password to be backed up to Microsoft Entra ID through the supported BitLocker management process.

The presence of legacy AD DS-labelled settings does not mean that we have established an on-premises directory dependency.

It also does not establish that a BitLocker key package has been stored in Microsoft Entra ID.

We will separately verify the actual recovery-password record associated with our endpoint.

**Fixed and Removable Data Drives**

Leave the following configuration sections unconfigured:

| Drive category | Configuration |
|---|---|
| Fixed Data Drives | Not configured |
| Removable Data Drives | Not configured |

Our initial implementation focuses on the Windows operating system volume.

Additional fixed drives and removable storage devices can receive their own approved encryption requirements as our endpoint security environment develops.

We should not assume that our operating system drive policy also establishes comprehensive protection for every other storage device.

### 6. Assign the BitLocker Policy to Our Pilot

Continue to **Scope tags**.

Retain:

**Default**

This is consistent with the scope-tag configuration established during our Intune administrative-access implementation.

Move to **Assignments** and configure:

| Assignment setting | Wire Finance Configuration |
|---|---|
| Included group | SG-DEVICES-WINDOWS-PILOT |
| Excluded groups | None |
| Scope tag | Default |

![Default scope tag and the Windows pilot group selected as included assignment]({{ '/assets/images/active-directory/wf-bitlocker-pilot-targeting.png' | relative_url }})

Before creating the policy, confirm that the group contains only our intended pilot device population.

For this initial implementation, the target is Olivia's workstation.

We will not assign this policy to All devices or to SG-DEVICES-AUTOPILOT-CORPORATE.

Our provisioning group identifies corporate Autopilot devices. Our Windows pilot device group deliberately identifies the endpoints approved to receive our initial security configurations.

Select **Review + create**, review the settings and assignment, and select **Create**.

**Initiate a Remote Device Synchronisation**

We have now created our BitLocker policy and assigned it to our Windows pilot device group.

However, creating and assigning a policy does not mean that the endpoint has immediately received and processed its configuration.

Under normal enterprise operations, managed Windows endpoints automatically check in with Microsoft Intune at scheduled intervals.

Waiting for the next automatic check-in could introduce unnecessary delays during our practical implementation. Since we want to configure, test and validate each security control within a reasonable timeframe, we will initiate a manual device synchronisation.

From the Microsoft Intune admin center, navigate to:

```text
Devices
   ↓
All devices
   ↓
DESKTOP-QDSCPUK
   ↓
Sync
```

Select **Sync** and confirm the action if prompted.

Ensure that our virtual machine is running and has an active internet connection.

This action requests an immediate management check-in, rather than waiting for the next scheduled synchronisation. However, policy processing and reporting may still take some time.

By initiating synchronisation remotely through Intune, we also demonstrate how our IT administrators can manage corporate endpoints without requiring physical access to an employee's workstation.

In a production environment, administrators would not normally need to manually synchronise every device after creating a policy.

For our controlled lab, however, this approach helps accelerate policy delivery and reduces unnecessary waiting between implementation and validation.

Once the device has processed its applicable policies, we can proceed to verify the BitLocker policy deployment.

Remember that a successful device synchronisation does not independently prove that our BitLocker policy has been successfully applied or that encryption protection is active.

### 7. Verify Policy Deployment in Intune

Creating and assigning a policy establishes our intended configuration.

We now need to determine whether the targeted endpoint has received it.

Return to:

```
Endpoint security
       ↓
Disk encryption
       ↓
WF-SEC-WIN-BITLOCKER
```

Review the **Device and user check-in status.**

Where necessary, open **Device assignment status** and select **Generate report**.

An initially empty report does not necessarily mean that the assignment has failed. The report may not yet have been generated, or the device may not yet have reported its latest state.

Locate DESKTOP-QDSCPUK and examine the result.

Our original deployment produced the following report:

![BitLocker device assignment report showing one successful pilot device]({{ '/assets/images/active-directory/wf-bitlocker-intune-success.png' | relative_url }})

| Deployment result | Observed Value |
|---|---|
| Successful devices | 1 |
| Errors | 0 |
| Conflicts | 0 |
| Pending assignments | 0 |

Intune reported that the policy had been successfully applied to our pilot device.

However, that is only one part of our security validation.

**A successful policy assignment does not independently prove that BitLocker protection is active**.

We must now investigate the actual Windows encryption state.

### 8. Verify BitLocker Protection on the Endpoint

Return to Olivia's workstation and open an elevated Windows PowerShell session using an appropriately authorised administrative account.

Run:

```powershell
manage-bde -status C:
```

The manage-bde command allows us to inspect the BitLocker state of the operating system volume.

We are particularly interested in:

- Conversion status.
- Percentage encrypted.
- Encryption method.
- Protection status.
- Key protectors.

We can also inspect the protector types without displaying the numerical recovery password.

```powershell
# Show protector types without printing the secret recovery password.
(Get-BitLockerVolume -MountPoint 'C:').KeyProtector |
    Select-Object KeyProtectorType
```

For our intended configuration, we expect to see:

```
RecoveryPassword
Tpm
```
During our first implementation, the endpoint did not immediately reach this expected protection state, even though Intune reported Success.

We investigated and resolved that issue using the troubleshooting procedure documented later in this lesson.

Following that resolution, the operating system volume reported:

```text
Conversion Status:    Used Space Only Encrypted
Percentage Encrypted: 100.0%
Encryption Method:    XTS-AES 128
Protection Status:    Protection On
Key Protectors:      Numerical Password
                     TPM
```

![Final BitLocker status showing Protection On and TPM plus Numerical Password protectors]({{ '/assets/images/active-directory/wf-bitlocker-protection-on.png' | relative_url }})

We have now established three important facts about our operating system volume:

| Validation check | Confirmed Outcome |
|---|---|
| Volume encryption | 100% |
| Active BitLocker protection | On |
| Key protectors | TPM and Numerical Password |

However, creating a recovery-password protector is not enough.

We also need to verify that the corresponding recovery password has been backed up to our organisational environment.

### 9. Verify Recovery-Key Escrow in Microsoft Entra ID

Recovery-key escrow refers to securely backing up recovery information to an authorised location so that it can be retrieved when needed.

For Wire Finance, our intended recovery-password storage location is Microsoft Entra ID.

Intune provides an administrative interface through which authorised administrators can inspect the associated BitLocker recovery records.

Open the Intune admin center and navigate to:

```
Devices
   ↓
All devices
   ↓
DESKTOP-QDSCPUK
   ↓
BitLocker recovery keys
```

Confirm that a recovery-password record exists for our device.

However, we should not stop at confirming that the portal contains a recovery record.

We need to establish that the record corresponds to the recovery protector currently configured on our operating system volume.

**Retrieve the Local Recovery Protector Identifier**

On the endpoint, run the following PowerShell command:

   ```powershell
   Get-BitLockerVolume -MountPoint 'C:' |
       Select-Object -ExpandProperty KeyProtector |
       Where-Object KeyProtectorType -eq 'RecoveryPassword' |
       Select-Object KeyProtectorType, KeyProtectorId
   ```

This command displays the recovery-password protector type and its identifier without printing the actual recovery password.

Compare the returned KeyProtectorId with the corresponding recovery-key identifier shown in Intune.

Our original verification confirmed that the identifiers matched.

PowerShell displayed letters in uppercase, while the portal displayed them in lowercase. This difference in casing does not change the identity of the protector.

We have therefore verified that the recovery-password protector configured on the device has a corresponding organisational recovery record.

**Recovery Key ID vs Recovery Password**

These are different pieces of information.

| Recovery Information | Purpose |
|---|---|
| Recovery Key ID | Identifies the associated recovery-password record |
| 48-digit recovery password | Provides the recovery credential used to unlock the encrypted volume |

The identifier allows us to locate and correlate the appropriate recovery record.

The recovery password is the sensitive credential that can unlock the drive.

Do not publish recovery passwords, exported recovery records, or unnecessary device identifiers in screenshots or documentation.

Access to recovery passwords must be restricted to appropriately authorised identities and managed through an approved recovery process.

Our current verification establishes recovery-password escrow and successful identifier correlation.

We have not deliberately triggered BitLocker recovery or tested recovery-password rotation. Those remain separate recovery assurance activities.

**Troubleshooting — BitLocker Protection Remains Off**

During our original Wire Finance deployment, Intune reported that WF-SEC-WIN-BITLOCKER had been successfully applied.

However, Windows continued reporting:

```
Percentage Encrypted: 100.0%
Protection Status:    Protection Off
Key Protectors:       None Found
```

![BitLocker volume encrypted but protection off before resolving the issue]({{ '/assets/images/active-directory/wf-bitlocker-before-protection.png' | relative_url }})

This was an unexpected result.

We had already confirmed that:

- The TPM was ready.
- Secure Boot was enabled.
- Windows Recovery Environment was enabled.
- The operating system volume was encrypted.
- Intune reported successful policy deployment.

Yet the intended BitLocker protection was not active.

Rather than recreating the policy, clearing the TPM, or unnecessarily decrypting the volume, we needed to identify the actual cause.

**Step 1 — Investigate the BitLocker Event Logs**

On the Windows endpoint, open Event Viewer and navigate to:

```
Applications and Services Logs
              ↓
Microsoft
              ↓
Windows
              ↓
BitLocker-API
              ↓
Management
```

Review the relevant Error entries and examine their details under the General tab.

During our investigation, the endpoint repeatedly recorded:

```
Event ID: 853
```

The recorded event contained the following information:

```
Failed to enable Silent Encryption. TPM is not available.

Error: BitLocker Drive Encryption detected bootable media (CD or DVD).
```

![Event 853 showing that bootable optical media prevented silent BitLocker activation]({{ '/assets/images/active-directory/wf-bitlocker-event-853.png' | relative_url }})

At first glance, the reference to the TPM might suggest that our virtual TPM was incorrectly configured.

However, our earlier Get-Tpm results showed that the TPM was present and ready.

We therefore needed to examine the remaining event information.

The critical detail was the detection of bootable optical media.

**Step 2 — Identify the VirtualBox Configuration Issue**

During the virtual machine build, we attached the Windows 11 installation ISO to the virtual optical drive.

Although Windows installation and Autopilot provisioning had completed, that ISO remained attached to the virtual machine.

BitLocker detected the bootable installation media during its silent protection activation process.

Because removable bootable media can influence the startup configuration, BitLocker stopped the activation process rather than establish protection against a potentially changing boot environment.

Our investigation therefore established the following relationship:

```
Intune BitLocker policy
           ↓
Policy received successfully
           ↓
Windows attempts silent activation
           ↓
Bootable Windows installation ISO detected
           ↓
BitLocker-API Event 853
           ↓
Protection remains Off
```



The problem was not necessarily an incorrect Intune policy or unavailable TPM.

It was an environmental condition preventing BitLocker from completing its activation process.

**Step 3 — Remove the Bootable Installation Media**

Return to the running Oracle VirtualBox machine.

From the virtual machine menu, navigate to:

```
Devices
   ↓
Optical Drives
   ↓
Remove disk from virtual drive
```

Remove the mounted Windows installation ISO.

If necessary, verify through the VirtualBox storage settings that the installation media is no longer attached.

Before testing the next boot, ensure that we have an appropriate powered-off recovery copy of the virtual machine, preserving its virtual TPM, EFI-related configuration, disk state, and any snapshot dependencies.

Do not clear or replace the virtual TPM.

We want to remove the identified boot-media condition without introducing unnecessary changes to the device's hardware identity or trusted startup configuration.

Start Windows normally with the installation media detached.

**Step 4 — Revalidate BitLocker Protection**

Once Windows has restarted, open an elevated PowerShell session and run:

```powershell
manage-bde -status C:
```

Inspect the protection state and protector types.

```powershell
(Get-BitLockerVolume -MountPoint 'C:').KeyProtector |
    Select-Object KeyProtectorType
```

If protection remains Off, return to the BitLocker-API event logs and investigate newly recorded events.

Do not repeatedly reboot the device, clear the TPM, decrypt the drive, or recreate the policy without identifying a specific reason.

Our Observed Resolution

After removing the Windows installation ISO and starting Windows again, our endpoint reported:

```
Protection Status: Protection On

Key Protectors:
    Numerical Password
    TPM
```

The operating system volume remained encrypted using XTS-AES 128.

We then verified that the corresponding recovery-password identifier matched the organisational recovery record in Intune.

The BitLocker configuration was now functioning as intended.

Microsoft documents this specific Event ID 853 condition involving bootable optical media and recommends removing the media, restarting the device, and verifying the resulting encryption state.

**What This Troubleshooting Experience Teaches Us**

Our Intune policy reported Success before BitLocker protection was active.

The endpoint also reported that encryption was 100% complete.

Neither result, in isolation, established that our intended security protection was operational.

We needed to correlate evidence from several sources:

| Evidence Source | What it established |
|---|---|
| Intune policy report | Policy deployment and reporting state |
| Get-Tpm | TPM readiness |
| Confirm-SecureBootUEFI | Secure Boot configuration |
| reagentc /info | Windows Recovery Environment readiness |
| manage-bde -status | Actual encryption and protection state |
| BitLocker-API event logs | Cause of the silent activation failure |
| VirtualBox configuration | Presence of bootable installation media |
| Microsoft Entra recovery record | Recovery-password escrow |

This is the troubleshooting approach we will continue using throughout our endpoint security implementation.

Investigate the evidence, identify the cause, make a controlled correction, and validate the outcome.

**Our BitLocker Verification Checkpoint**

We have now implemented and validated our first endpoint security control.

| Verification | Recorded Wire Finance result |
|---|---|
| Pilot device group membership | Verified — explicitly assigned |
| Policy name | WF-SEC-WIN-BITLOCKER |
| Policy target | SG-DEVICES-WINDOWS-PILOT |
| Intune device assignment | Success — 1 device |
| TPM readiness | Ready |
| Secure Boot | True |
| Windows Recovery Environment | Enabled |
| Operating system volume | C: |
| Encryption status | 100% |
| Encryption method | XTS-AES 128 |
| Conversion status | Used Space Only Encrypted |
| BitLocker protection | On |
| TPM protector | Confirmed |
| Numerical recovery-password protector | Confirmed |
| Recovery-password escrow | Confirmed |
| Recovery protector identifier | Matched organisational record |
| Recovery-password rotation | Configured; not yet tested |
| Actual recovery exercise | Not yet performed |
| VirtualBox boot-media issue | Resolved |
| Wider corporate deployment | Not yet introduced |

This establishes our first endpoint security milestone:

```
WF-SEC-PILOT-BITLOCKER-001

BitLocker protection and recovery escrow verified
```

Our pilot workstation now has active operating system drive protection and a verified organisational recovery-password record.

However, BitLocker does not protect the device against every endpoint security threat.

It primarily addresses the protection of stored data. It does not replace malware protection, network filtering, threat detection, or other endpoint hardening controls.

**Where This Takes Us**

We have established our first protective security control and verified its actual operation on the endpoint.

Our next objective is to protect Olivia's workstation against malicious software.

Windows already includes Microsoft Defender Antivirus, but the presence of an antivirus product does not mean that our intended organisational protection settings have been established and validated.

We will therefore introduce our next modular endpoint security policy:

WF-SEC-WIN-ANTIVIRUS

As with BitLocker, we will target our Windows pilot device group, configure the intended settings, investigate the resulting endpoint state, and document the evidence before considering wider deployment.

**Next: Microsoft Defender Antivirus — establishing our corporate malware-protection configuration.**

---

**Microsoft references:** 

- [BitLocker overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/)
- [Encrypt Windows devices with BitLocker using Intune](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/encrypt-bitlocker-windows)
- [Configure BitLocker settings](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/configure)
- [BitLocker Configuration Service Provider (CSP)](https://learn.microsoft.com/en-us/windows/client-management/mdm/bitlocker-csp)
- [BitLocker enforcement issues with Intune (including Event 853)](https://learn.microsoft.com/en-us/troubleshoot/windows-client/windows-security/enforcing-bitlocker-policies-by-using-intune-known-issues)
- [BitLocker recovery process](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/recovery-process)