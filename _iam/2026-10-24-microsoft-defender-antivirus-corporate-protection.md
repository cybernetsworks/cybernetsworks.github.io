---
layout: lesson
title: "Microsoft Defender Antivirus — Corporate Protection Policy"
series: wire-finance
parent: endpoint-security-and-compliance-implementation
order: 2
description: "Configure and verify the Wire Finance Microsoft Defender Antivirus baseline in Intune, including cloud protection, daily scans, managed exclusions, a harmless EICAR test and quarantine evidence."
---

In our previous lesson, we successfully configured BitLocker and verified that the information stored on our corporate workstation is protected through active drive encryption.

However, encryption alone cannot protect Olivia's workstation against malicious files, suspicious downloads, harmful scripts, or potentially unwanted applications while Windows is running.

We now need to introduce our next endpoint security control: Microsoft Defender Antivirus.

Windows 11 already includes Microsoft Defender Antivirus. Our objective is not to install a new antivirus product, but to establish centrally managed malware-protection settings through Microsoft Intune.

We will configure our intended protection settings, verify their effective state on the endpoint, perform an antivirus scan, and test detection and remediation using a harmless test file.

### 1. Confirm Our Pilot Deployment Scope

We will continue using the same controlled device population established during our BitLocker implementation.


| Reference | Wire Finance configuration |
|---|---|
| Corporate asset / VM name | WF-LT-001 |
| Windows hostname | DESKTOP-QDSCPUK |
| Assigned employee | Olivia Carter-Finance Analyst |
| Antivirus policy | WF-SEC-WIN-ANTIVIRUS |
| Security-policy target | SG-DEVICES-WINDOWS-PILOT |
| Scope tag | Default |

Our Windows pilot device group already contains the explicitly assigned device from our BitLocker implementation.

Before proceeding, confirm that the intended membership remains in place and that our endpoint has a healthy Intune management connection.

We will not assign this policy to all managed devices or to our corporate Autopilot provisioning group.

Our objective remains to configure, verify, and document each security control before considering wider deployment.

The pilot group uses **assigned membership**, and Olivia's enrolled device was added explicitly during the BitLocker implementation. Do not target `SG-DEVICES-AUTOPILOT-CORPORATE` or all Windows devices for this initial test.

### 2. Examine the Existing Antivirus Configuration

Before creating our antivirus policy, we need to understand the device's current protection state.

Microsoft Defender Antivirus may already be operational through the default Windows configuration.

We should establish that starting point before introducing our organisational settings.

On Olivia's workstation, open **Windows PowerShell as Administrator** using an appropriately authorised administrative identity.

Run:

```powershell
Get-MpComputerStatus |
    Select-Object AMRunningMode,
                  AMServiceEnabled,
                  AntivirusEnabled,
                  RealTimeProtectionEnabled,
                  BehaviorMonitorEnabled,
                  OnAccessProtectionEnabled,
                  AntivirusSignatureLastUpdated
```

The Get-MpComputerStatus command provides information about the operational state of Microsoft Defender Antivirus.

Our initial endpoint inspection produced the following results:

| Property | Observed value |
|---|---|
| AMRunningMode | Normal |
| AMServiceEnabled | True |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | True |
| BehaviorMonitorEnabled | True |
| OnAccessProtectionEnabled | True |
| AntivirusSignatureLastUpdated | 25 October 2026, 06:56 (displayed device time) |

![Defender Antivirus healthy on Olivia's VM before policy deployment]({{ '/assets/images/active-directory/wf-defender-before-policy-health.png' | relative_url }})

**Understanding the Existing Protection State**

| Property | What it establishes |
|---|---|
| AMRunningMode | Whether Defender Antivirus is operating in its normal active mode or another supported mode |
| AMServiceEnabled | Whether the antimalware service is enabled |
| AntivirusEnabled | Whether antivirus protection is enabled |
| RealTimeProtectionEnabled | Whether real-time protection is active |
| BehaviorMonitorEnabled | Whether behavioural monitoring is active |
| OnAccessProtectionEnabled | Whether on-access protection is active |
| AntivirusSignatureLastUpdated | When antivirus security intelligence was last updated |

An enabled antivirus product provides an important starting point, but it does not establish that our intended organisational settings have been configured.

That is the work we will introduce through Microsoft Intune.

**Microsoft Defender Antivirus vs Microsoft Defender for Endpoint**

Although these capabilities are related, they are not interchangeable.

| Capability | Primary responsibility |
|---|---|
| Microsoft Defender Antivirus | Malware prevention, scanning, detection, and remediation on the Windows endpoint |
| Microsoft Defender for Endpoint | Broader endpoint security capabilities, including endpoint detection and response, investigation, security telemetry, and device-risk assessment |

We are configuring Microsoft Defender Antivirus in this lesson.

Our dedicated Microsoft Defender for Endpoint onboarding will take place later in this chapter.

### 3. Create Our Microsoft Defender Antivirus Policy

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```
Endpoint security
       ↓
Antivirus
       ↓
Create Policy
```

Configure the following:

| Field | Selection |
|---|---|
| Platform | Windows |
| Profile | Microsoft Defender Antivirus |

Select **Create**.

Under **Basics**, enter:

| Field | Value  |
|---|---|
| Name | WF-SEC-WIN-ANTIVIRUS |
| Description | Wire Finance corporate Microsoft Defender Antivirus protection — pilot deployment |

Select **Next** to proceed to Configuration settings.

We will configure our antivirus policy across four main areas:

- Core antivirus protection.
- Cloud-delivered protection and sample handling.
- Scanning, security intelligence updates, and performance.
- Threat remediation and centralised configuration governance.

### 4. Configure Core Antivirus Protection

Under **Configuration settings**, configure the following values.

Notice that Intune uses **Allowed** rather than **Enabled** for several Microsoft Defender Antivirus settings.

| Setting | Wire Finance Configuration |
|---|---|
| Allow Behavior Monitoring | Allowed |
| Allow Realtime Monitoring | Allowed |
| Allow On Access Protection | Allowed |
| Allow Cloud Protection | Allowed |
| Allow Archive Scanning | Allowed |
| Allow Email Scanning | Allowed |
| Allow Full Scan Removable Drive Scanning | Allowed |
| Allow scanning of all downloaded files and attachments | Allowed |
| Allow Scanning Network Files | Allowed |
| Allow Script Scanning | Allowed |
| Allow User UI Access | Allowed |
| Real Time Scan Direction | Monitor all files (bi-directional) |
| PUA Protection | PUA Protection on — Block |

**Real-Time and Behavioural Protection**

Traditional antivirus detection can identify known malicious files using security intelligence and other detection mechanisms.

However, malicious activity is not always identifiable solely through a previously known file signature.

By enabling real-time protection, behaviour monitoring, and on-access protection, we want Microsoft Defender Antivirus to continuously inspect relevant endpoint activity.

Behaviour monitoring helps identify suspicious activity exhibited by applications and processes, including activity that may not initially be recognised through conventional signatures.

Real-time protection remains active between scheduled antivirus scans.

**File, Download, and Script Inspection**

Our configuration allows Defender Antivirus to inspect supported content across several areas, including:

- Downloaded files and attachments.
- Supported archives.
- Scripts.
- Network files.
- Removable drives during full scans.
- Supported email formats.

These settings extend our intended inspection coverage across common sources of malicious content.

However, enabling email scanning on the endpoint does not replace dedicated Microsoft 365 email-security capabilities.

Similarly, allowing removable-drive scanning during full scans does not establish a complete removable-storage control policy.

Those are separate security considerations.

**Potentially Unwanted Application Protection**

We have configured:

**PUA Protection on — Block**

Potentially unwanted applications are not necessarily classified as conventional malware, but they may introduce undesirable behaviour.

Examples include unwanted advertising, software bundling, and applications that negatively affect the employee's working environment.

Microsoft Defender Antivirus can identify and block applications classified as potentially unwanted.

For Wire Finance, we want to prevent these applications from becoming an unnecessary source of endpoint risk.

We will later verify that the effective PUA protection preference reflects our intended Block configuration.

**Allow User UI Access**

We will retain employee access to the supported Windows Security interface.

This allows Olivia to view relevant protection notifications and interact with permitted security activities.

Allowing access to the interface does not grant Olivia local administrative privileges or unrestricted authority to change centrally managed security configurations.

### 5. Configure Cloud-Delivered Protection and Sample Handling

Configure the following settings:

| Setting | Wire Finance Configuration |
|---|---|
| Cloud Block Level | High |
| Cloud Extended Timeout | 50 (up to 50 additional seconds) |
| Submit Samples Consent | Send safe samples automatically |

**Why Cloud-Delivered Protection?**

Cloud-delivered protection allows Microsoft Defender Antivirus to use Microsoft's cloud-based security intelligence and analysis capabilities when evaluating potentially suspicious files.

This complements the protection available through the endpoint's locally maintained security intelligence.

It can help improve detection of unfamiliar or emerging threats.

**Cloud Block Level — High**

We are selecting High as our initial enterprise antivirus candidate.

This provides a more aggressive cloud-based blocking configuration than the standard protection level.

However, stronger blocking settings can introduce operational considerations.

For example, unfamiliar but legitimate applications may encounter additional scrutiny, delays, or false-positive detections.

Before expanding this configuration across Wire Finance, we will need to evaluate its impact on normal employee workflows and approved business applications.

Our pilot deployment gives us an opportunity to investigate those effects within a controlled population.

**Cloud Extended Timeout — 50 Seconds**

When Defender Antivirus requires additional cloud analysis of a suspicious file, it can temporarily prevent that file from running while awaiting a determination.

The Cloud Extended Timeout setting specifies additional time that Defender can use for this evaluation.

Our selection of 50 seconds extends the normal cloud-check timeout by up to 50 additional seconds, where the feature applies.

This is not a requirement for every file or application to wait 50 seconds before opening.

It is part of our intended cloud-based protection behaviour for files requiring additional analysis.

**Sample Submission — Send Safe Samples Automatically**

Cloud-delivered protection may use file samples to support malware analysis and detection.

For Wire Finance, we have selected Send safe samples automatically rather than automatically submitting every sample.

As a financial organisation, we need to consider the potential sensitivity of the information processed on our corporate endpoints.

This selection supports cloud-based analysis while introducing a more controlled sample-submission approach.

However, it does not guarantee that every automatically submitted sample contains no sensitive information.

A production deployment would require appropriate organisational review of sample submission, data handling, and privacy requirements.
### 6. Configure Scanning, Updates, and Performance

Configure the following values:

| Setting | Wire Finance Configuration |
|---|---|
| Scan Parameter | Quick scan |
| Schedule Scan Day | Every day |
| Schedule Scan Time | 720 — 12:00 noon |
| Check For Signatures Before Running Scan | Enabled |
| Signature Update Interval | 4 hours |
| Enable Low CPU Priority | Enabled |
| Days To Retain Cleaned Malware | 60 days |

**Why Are We Scheduling a Daily Quick Scan?**

Microsoft Defender Antivirus provides several scanning options.

| Scan type | Purpose |
|---|---|
| Quick scan | Inspects common locations and areas associated with malware activity |
| Full scan | Performs a broader inspection of files and applicable storage locations |
| Custom scan | Inspects selected files, folders, or locations |

For our initial Wire Finance deployment, we will configure a daily Quick Scan.

Real-time protection will continue operating throughout the day, while the scheduled scan provides an additional inspection activity.

A Quick Scan is not a complete inspection of every file stored on the device.

Where a security incident or investigation requires broader inspection, a Full Scan or another appropriate scanning activity may be necessary.

**Understanding the Scan Schedule**

The configured scan time is expressed as the number of minutes after midnight.

```
720 minutes ÷ 60 = 12 hours

Scheduled scan time: 12:00 noon
```

The schedule is based on the endpoint's local time.

We selected noon because our VirtualBox test workstation may not be running overnight.

For a production workforce, we would evaluate employee working hours, device availability, scan scheduling behaviour, and the potential impact on application performance.

The configured schedule does not guarantee that a scan will execute at exactly noon under every device condition.

We will also avoid establishing a second independent Quick Scan schedule through **Schedule Quick Scan Time**, because our existing Scan Parameter and Schedule Scan Time configuration already defines our intended daily scan.

**Security Intelligence Updates**

We will configure Defender Antivirus to check for security intelligence updates at four-hour intervals and check for updates before running a scan.

This helps reduce the likelihood of performing scans using outdated security intelligence.

However, a configured update interval does not independently prove that the device has successfully downloaded the latest updates.

We can investigate the actual security intelligence version and update timestamp through the endpoint's operational status.

**Low CPU Priority**

Enabling Low CPU Priority helps reduce the impact of applicable scheduled scans on normal employee activity.

Our objective is to establish protection without unnecessarily disrupting Olivia's productivity environment.

We will evaluate the practical resource impact of the configuration during our pilot.

**Cleaned Malware Retention**

We have selected a 60-day retention period for cleaned malware.

This establishes the intended retention configuration for items handled by the applicable Defender Antivirus cleanup mechanism.

It does not establish a 60-day retention period for every Defender security event, alert, or investigation record.

Centralised security telemetry and investigation retention will be addressed separately during our security operations implementation.

### 7. Configure Threat Remediation and Central Governance

Continue with the following settings:

| Setting | Wire Finance Configuration |
|---|---|
| Remediation action for Low severity threats | Quarantine |
| Remediation action for Moderate severity threats | Quarantine |
| Remediation action for High severity threats | Quarantine |
| Remediation action for Severe threats | Quarantine |
| Disable Local Admin Merge | Disable Local Admin Merge |
| Enable Network Protection | Enabled (Audit mode) |
| Excluded Paths | No custom entries |
| Excluded Extensions | No custom entries |
| Excluded Processes | No custom entries |

**Why Quarantine?**

Microsoft Defender Antivirus supports different remediation actions depending on the detection and applicable configuration.

Quarantine isolates detected content so that it cannot continue operating normally while the detection is investigated.

For Wire Finance, we have selected Quarantine across all four threat severity categories.

This provides a consistent initial remediation configuration while preserving the possibility of authorised investigation.

However, configuring Quarantine does not independently establish that every detection will be remediated automatically without user interaction.

We will test the actual detection and remediation behaviour later in this lesson.

**Disable Local Admin Merge**

An important aspect of centrally managed endpoint security is controlling how local configuration changes interact with organisational policies.

Antivirus exclusions can reduce inspection coverage.

Although legitimate exclusions may be necessary for certain approved applications, unnecessarily broad exclusions can create significant gaps in malware protection.

By disabling local administrator merge, we intend to prevent locally configured items in applicable Defender configuration lists from being merged with the centrally managed lists.

This helps us maintain central governance over settings such as antivirus exclusions.

If an approved business application requires an exclusion, that requirement should be investigated and authorised centrally.

We do not want administrators or employees creating unrestricted local exceptions simply to avoid investigating an application compatibility issue.

This setting is not the same as Tamper Protection, and it does not independently prevent every possible local modification to Defender Antivirus.

**Network Protection — Audit Mode**

Network Protection helps protect endpoints against connections to potentially malicious or otherwise unsafe network destinations.

For our initial antivirus deployment, we will configure:

**Enable Network Protection = Enabled (Audit mode)**

Audit mode allows us to collect information about activity that Network Protection would potentially block without introducing the corresponding blocking enforcement.

| Mode | Intended behaviour |
| Disabled | Network Protection is not active |
| Audit | Records supported activity that would potentially be blocked |
| Block | Enforces Network Protection blocking decisions |

Our selection is deliberate.

We want to evaluate the potential impact of Network Protection before introducing blocking across the corporate environment.

We will revisit this capability during our Attack Surface Reduction lesson.

However, because this antivirus policy currently owns the Network Protection setting, we should not create another conflicting configuration for the same setting without reviewing its existing ownership.

**Antivirus Exclusions**

We are not introducing custom exclusions for paths, file extensions, or processes during this implementation.

Our objective is to establish a protective baseline without unnecessarily reducing its inspection coverage.

Where exclusions become necessary, we will investigate the application requirement and introduce the narrowest approved exception.

No custom exclusions in this policy does not necessarily mean that the endpoint has no built-in or other effective exclusions.

Those require separate inspection where necessary.
![Initial configuration review showing core antivirus selections and quick scan]({{ '/assets/images/active-directory/wf-defender-configuration-review.png' | relative_url }})

Leave the remaining settings as **Not configured** unless we have a documented requirement.

We have not introduced:

- Broad antivirus exclusions.
- Internal security intelligence file shares.
- Deprecated intrusion-prevention configurations.
- Specialised server-only traffic-parsing settings.
- Custom Microsoft Defender update channels.

A stronger endpoint security baseline does not necessarily mean enabling every available configuration option.

### 8. Assign the Antivirus Policy to Our Pilot

Continue to **Scope tags** and retain:

**Default**

Under Assignments, configure:

| Assignment Setting | Wire Finance Configuration |
|---|---|
| Included groups | SG-DEVICES-WINDOWS-PILOT |
| Excluded groups | None |
| First intended device | DESKTOP-QDSCPUK |
| Scope tag | Default |

Select **Review + create**.

Review the intended security settings, scope tag, and device assignment before selecting **Create**.

We have now established our centrally managed antivirus configuration.

The device will receive the applicable settings through its Intune management connection.

During our pilot, we can initiate a manual synchronisation to encourage the device to check for management updates.

Navigate to:

```
Devices
   ↓
All devices
   ↓
DESKTOP-QDSCPUK
   ↓
Sync
```

A manual synchronisation is useful during controlled testing, but it is not a requirement for every future employee deployment.

Enrolled Windows devices also check in with Intune automatically.

### 9. Verify Antivirus Policy Delivery in Intune

Return to:

```
Endpoint security
       ↓
Antivirus
       ↓
WF-SEC-WIN-ANTIVIRUS
```

Open **Device and user check-in status → View report**. 

Locate DESKTOP-QDSCPUK and review its reported status.

Our original deployment produced the following results:

| Deployment Result | Observed Value |
|---|---|
| Device | DESKTOP-QDSCPUK |
| Successful check-ins | 1 |
| Error | 0 |
| Conflict | 0 |
| In progress | 0 |

![Successful antivirus policy check in for DESKTOP-QDSCPUK]({{ '/assets/images/active-directory/wf-defender-policy-checkin-success.png' | relative_url }})

If Device assignment status initially appears empty, select **Generate report** and review the resulting device information.

An empty report or a temporary Pending state does not necessarily indicate a failed deployment.

**Verify Individual Configuration Settings**

A successful device-level policy report provides useful administrative evidence.

However, we can also investigate how Intune processed individual configuration settings.

Open:

**Per setting status**

Review the configured settings and their reported results.

In particular, locate **Disable Local Admin Merge**.

![Intune per-setting report showing Disable Local Admin Merge and other configured settings succeeded]({{ '/assets/images/active-directory/wf-defender-per-setting-validation.png' | relative_url }})

Our original setting-level report confirmed:

| Setting-level Result | Observed Value |
|---|---|
| Setting | Disable Local Admin Merge |
| Successful devices | 1 |
| Errors | 0 |
| Conflicts | 0 |

The other visible settings also reported successful processing.

This establishes that Intune reported successful processing of the individual configuration.

It does not constitute a functional test demonstrating that every possible locally configured exclusion is prevented from affecting the effective antivirus configuration.

As with BitLocker, we must now inspect the actual endpoint state.

### 10. Verify the Effective Antivirus Settings on Windows

Return to Olivia's workstation.

Open an elevated Windows PowerShell session and run:

```powershell
Get-MpPreference |
    Select-Object PUAProtection,
                  CloudBlockLevel,
                  CloudExtendedTimeout,
                  SubmitSamplesConsent,
                  SignatureUpdateInterval,
                  DisableLocalAdminMerge,
                  ScanParameters,
                  ScanScheduleDay,
                  ScanScheduleTime,
                  EnableNetworkProtection
```

Unlike Get-MpComputerStatus, which provides information about the operational state of Defender Antivirus, Get-MpPreference allows us to inspect its reported configuration preferences.

These commands answer different questions.

| Command | Purpose |
|---|---|
| Get-MpComputerStatus | Is Microsoft Defender Antivirus operational, and what is its current protection state? |
| Get-MpPreference | Which antivirus configuration preferences are currently reported? |

After our Intune policy had been processed, the endpoint reported the following:

| Preference | Observed | Meaning |
|---|---|---|
| PUAProtection | 1 | Block |
| CloudBlockLevel | 2 | High |
| CloudExtendedTimeout | 50 | 50-second extension |
| SubmitSamplesConsent | 1 | Send safe samples automatically |
| SignatureUpdateInterval | 4 | Four-hour checks |
| ScanParameters | 1 | Quick scan |
| ScanScheduleDay | 0 | Every day |
| ScanScheduleTime | 12:00:00 | Noon |
| EnableNetworkProtection | 2 | Audit |
| DisableLocalAdminMerge | Blank in this view | Use Intune per-setting report above; avoid calling the blank result a failure or a separately verified effective value |

![PowerShell confirming High cloud protection, PUA block, daily quick scan and Network Protection audit mode]({{ '/assets/images/active-directory/wf-defender-effective-settings.png' | relative_url }})

The reported configuration preferences align with our intended antivirus settings across PUA protection, cloud blocking, sample submission, security intelligence updates, scanning, and Network Protection.

**Why Is DisableLocalAdminMerge Blank?**

Notice that the DisableLocalAdminMerge property did not display a value in our PowerShell output.

This requires careful interpretation.

A blank value does not independently prove that the configuration has failed.

Equally, we should not describe the blank output as direct confirmation that the intended effective setting is active.

Our Intune per-setting report shows that the policy setting was successfully processed.

Where stronger assurance is required, we can inspect the applicable effective policy configuration and exclusion behaviour using an authorised, controlled validation procedure.

For this implementation, we will record the distinction accurately:

Successful setting-level processing in Intune — verified.

Explicit effective value through this PowerShell output — not established.

Functional exclusion-governance testing — not yet performed.

**Recheck Antivirus Operational Health**

As an additional validation activity, rerun our original operational-status command:

```powershell
Get-MpComputerStatus |
    Select-Object AMRunningMode,
                  AMServiceEnabled,
                  AntivirusEnabled,
                  RealTimeProtectionEnabled,
                  BehaviorMonitorEnabled,
                  OnAccessProtectionEnabled,
                  AntivirusSignatureLastUpdated
```

Confirm that Defender Antivirus remains operational following the policy deployment.

Compare the security intelligence update timestamp with the current device time.

We captured these operational flags before deploying our policy. A corresponding post-policy result would provide additional evidence that the expected protection remains operational.

### 11. Perform and Verify a Quick Scan

We have now reviewed the antivirus configuration, but configuration validation alone does not establish that the scanning capability is functioning as intended.

We will perform a manual Quick Scan.

From elevated Windows PowerShell, run:

```powershell
Start-MpScan -ScanType QuickScan
```

Allow the scan to complete.

Then run:

```powershell
Get-MpComputerStatus |
    Select-Object QuickScanStartTime,
                  QuickScanEndTime,
                  QuickScanAge
```

This allows us to inspect the recorded scan activity.

Our original Quick Scan produced the following results on 26 October 2026:

| Scan Property | Observed Result |
|---|---|
| Quick Scan start time | 08:41:32 |
| Quick Scan end time | 08:43:26 |
| Scan duration | 1 minute 54 seconds |
| QuickScanAge | 0 — recent scan |

![PowerShell verifying completed Defender quick scan]({{ '/assets/images/active-directory/wf-defender-quick-scan-completed.png' | relative_url }})

The recorded start and end times confirm that a Quick Scan completed during our validation exercise.

However, this does not establish that the scan detected malware.

It also does not prove that the configured daily noon schedule has executed successfully.

We initiated this scan manually.

Scheduled scan execution remains a separate behaviour to observe during the ongoing pilot.

### 12. Test Antivirus Detection and Remediation Using EICAR

Our antivirus configuration has been delivered, the expected preferences are visible, and a Quick Scan has successfully completed.

But we still need to answer another important question:

**Can our endpoint detect and remediate content that Microsoft Defender Antivirus identifies as malicious?**

We do not need to introduce real malware to perform this initial validation.

Instead, we will use the standard **EICAR antivirus test file.**

EICAR is a harmless test signature recognised by antivirus products as malicious for testing purposes.

It allows us to investigate antivirus detection and remediation without deliberately introducing genuine malware into our corporate environment.

**Prepare the Detection Test**

Follow the Windows antivirus testing procedure documented by Microsoft:

[Microsoft Defender Antivirus detection test using EICAR](https://learn.microsoft.com/en-us/defender-endpoint/validate-antimalware).

Perform the test only on our authorised Wire Finance lab endpoint.

Do not disable real-time protection, create an antivirus exclusion, or weaken the security configuration to make the test file easier to create.

If Defender detects the test content during creation or download, that is itself a relevant protection outcome.

Our objective is to observe the antivirus product's normal behaviour.

Observe the Initial Detection

Open Windows Security and navigate to:

```
Windows Security
       ↓
Virus & threat protection
```

During our original implementation, Defender Antivirus identified the test content as:

| Detection property | Observed result |
|---|---|
| Threat name | Virus:DOS/EICAR_Test_File |
| Severity | Severe |
| Status | Active |
| Remediation state | Action required |

![Windows Security showing the initial EICAR detection as active]({{ '/assets/images/active-directory/wf-defender-eicar-detected.png' | relative_url }})

This confirms that Microsoft Defender Antivirus successfully recognised the EICAR test signature.

However, the threat was still displayed as Active.

We have verified detection, but not yet successful remediation.

**Complete the Remediation**

During our original test, Windows Security presented the Start actions option.

Select Start actions and choose Quarantine where the remediation interface requires a selection.

Allow Windows Security to complete the displayed remediation activity.

Navigate to:

```
Windows Security
       ↓
Virus & threat protection
       ↓
Protection history
```

Review the resulting detection record.

![Windows Security Protection history confirming EICAR was quarantined]({{ '/assets/images/active-directory/wf-defender-eicar-quarantined.png' | relative_url }})

Our original test produced the following sequence:

| Activity | Observed result |
|---|---|
| Initial detection | 09:22 AM |
| Threat status | Active |
| Remediation initiated | Start actions |
| Remediation result | Threat quarantined |
| Recorded remediation time | 09:23 AM |

The user-profile path is obscured in our publication screenshot.

This establishes that Microsoft Defender Antivirus detected the EICAR test signature and successfully quarantined the detected content following the remediation action.

**What Have We Actually Proven?**

It is important to interpret this evidence accurately.

| Validation activity | Result |
|---|---|
| Recognition of the EICAR test signature | Verified |
| Initial threat detection | Verified |
| Successful quarantine | Verified |
| User-initiated remediation | Verified |
| Fully automatic quarantine without interaction | Not established |
| Detection effectiveness against real-world malware | Not established by this test |
| Microsoft Defender for Endpoint onboarding | Not yet performed |

Although we configured Quarantine as the intended remediation action across all threat severity categories, this particular test required interaction through Start actions.

We should therefore not claim that our policy has been proven to quarantine every threat automatically.

An EICAR test demonstrates a specific detection and remediation path. It is not a comprehensive malware-protection effectiveness assessment.

We will introduce broader endpoint detection, security telemetry, and investigation capabilities during our Microsoft Defender for Endpoint implementation.

**Troubleshooting — Antivirus Policy Delivery and Effective Settings**

During our original antivirus implementation, the endpoint did not immediately display our intended configuration preferences.

As with our BitLocker deployment, this provided an opportunity to investigate the difference between policy assignment, policy processing, administrative reporting, and the actual endpoint state.

**Problem 1 — Antivirus Assignment Remains Pending**

When we initially assigned the antivirus policy, Intune temporarily reported that the configuration was Pending.

During this period, running Get-MpPreference continued to display earlier settings.

These included:

| Preference | Earlier observed state | Intended Wire Finance state |
|---|---|---|
| PUA Protection | Audit mode | Block |
| Cloud Block Level | Standard | High |
| Scheduled scan time | 02:00 AM | 12:00 noon |
| Network Protection | Off | Audit |

The initial values did not indicate that our new policy configuration had necessarily failed.

The policy had not yet finished processing and reporting its resulting state.

Before making configuration changes:

- Confirm the device's membership in SG-DEVICES-WINDOWS-PILOT.
- Verify that the device has outbound internet connectivity.
- Inspect its last Intune check-in.
- Review the antivirus policy's device assignment and per-setting reports.
- Initiate a manual synchronisation where appropriate.
- Recheck the effective preferences after policy processing.

Do not use Set-MpPreference to manually force the intended values onto the endpoint simply to make the PowerShell output match our Intune configuration.

That would interfere with our objective of validating centrally managed policy delivery.

**Problem 2 — The Sync Monitor Shows No Policy Updates**

During the early processing stage, the Intune synchronisation monitoring pane displayed that no policy updates were available.

![Intune sync-monitoring pane during early antivirus policy processing]({{ '/assets/images/active-directory/wf-defender-intune-sync-monitor.png' | relative_url }})

This monitoring view is not the final authority on whether our named antivirus policy has successfully reached the device.

Policy assignment, device processing, and reporting can update at different times.

Closing the synchronisation monitoring pane does not cancel the device's ongoing Intune management relationship or prevent automatic policy processing.

We should return to the specific policy and investigate its reported assignment and configuration status.

Once our antivirus policy had finished processing, the intended configuration preferences appeared on the endpoint.

**Additional Troubleshooting Reference**

| Symptom | Investigation |
|---|---|
| Device assignment report is empty | Generate the report, review filters, and refresh the resulting information. |
| Earlier antivirus preferences remain visible | Review the device's check-in and named policy status before rechecking the endpoint. |
| DisableLocalAdminMerge returns a blank value | Review Intune per-setting status and investigate effective policy and exclusion behaviour where required. |
| EICAR detection remains Active | Complete the displayed remediation action and verify the resulting Protection history. |
| High cloud blocking disrupts an approved application | Investigate the detection, assess the application, and review narrowly scoped approved exceptions. |
| Security intelligence appears outdated | Investigate connectivity, update configuration, update errors, and actual signature timestamps. |
| Antivirus policies report conflicts | Identify overlapping settings across existing security policies before modifying configurations. |

Our troubleshooting approach remains consistent with the methodology established during BitLocker implementation.

We investigate the available evidence, identify the affected configuration layer, make controlled corrections, and validate the resulting endpoint state.

**Our Antivirus Security Validation Checkpoint**

We have now implemented our initial centrally managed Microsoft Defender Antivirus configuration.

| Validation activity | Recorded Wire Finance result |
|---|---|
| Policy name | WF-SEC-WIN-ANTIVIRUS |
| Pilot device group | SG-DEVICES-WINDOWS-PILOT |
| Target endpoint | DESKTOP-QDSCPUK |
| Intune device policy report | 1 Success, 0 Errors, 0 Conflicts |
| Defender Antivirus operational state before policy | Normal — key protection flags True |
| Cloud Block Level | High — verified preference |
| Cloud Extended Timeout | 50 — verified preference |
| PUA Protection | Block — verified preference |
| Sample submission | Send safe samples automatically — verified preference |
| Security intelligence update interval | Four hours — verified preference |
| Scheduled scan configuration | Daily Quick Scan at noon — verified preferences |
| Network Protection | Audit — verified preference |
| Disable Local Admin Merge | Successful Intune per-setting report |
| Effective local-admin-merge behaviour | Requires additional validation |
| Manual Quick Scan | Completed on 26 October 2026 |
| Quick Scan duration | 1 minute 54 seconds |
| EICAR detection | Verified — Severe |
| EICAR remediation | Quarantined following Start actions |
| Fully automatic remediation | Not independently verified |
| Scheduled scan execution | Requires ongoing observation | 
| Microsoft 365 application compatibility | Continue pilot observation |
| Microsoft Defender for Endpoint onboarding | Not yet implemented |
| Wider corporate deployment | Not yet authorised |

Our initial antivirus policy has been implemented, and we have verified its reported configuration preferences, manual scanning, test-file detection, and user-initiated remediation on Olivia's workstation.

However, this does not establish that every configured antivirus setting has undergone independent functional testing.

We will continue observing the device's operational behaviour, application compatibility, scheduled scanning, and security intelligence updates before considering wider deployment.

**Where This Takes Us**

We have now established two complementary endpoint security controls.

| Security control | Primary purpose |
|---|---|
| BitLocker | Protect information stored on the device |
| Microsoft Defender Antivirus | Protect the running endpoint against malicious content and activity |

But Olivia's workstation also communicates with other devices, applications, and services across different networks.

We need to control that network communication and reduce unnecessary exposure to unsolicited connections.

This introduces our next endpoint security configuration: **Windows Defender Firewall**.

As with BitLocker and Microsoft Defender Antivirus, we will establish a separate security policy, target our controlled pilot population, and verify its actual behaviour on Windows.

**Next: Windows Defender Firewall — establishing our corporate endpoint network-protection configuration.**

---

**Microsoft references:** 
- [Manage antivirus settings with endpoint security policies in Intune](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/antivirus)
- [Windows Antivirus policy settings for Microsoft Defender Antivirus](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/ref-antivirus-defender-settings-windows)
- [Configure Microsoft Defender Antivirus using Microsoft Intune](https://learn.microsoft.com/en-us/defender-endpoint/use-intune-config-manager-microsoft-defender-antivirus)
- [Configure cloud-delivered protection](https://learn.microsoft.com/en-us/defender-endpoint/enable-cloud-protection-microsoft-defender-antivirus)
- [Configure the cloud block timeout period](https://learn.microsoft.com/en-us/defender-endpoint/configure-cloud-block-timeout-period-microsoft-defender-antivirus)
- [Configure local administrator policy merge settings](https://learn.microsoft.com/en-us/defender-endpoint/configure-local-policy-overrides-microsoft-defender-antivirus)
- [Defender Configuration Service Provider (CSP)](https://learn.microsoft.com/en-us/windows/client-management/mdm/defender-csp)
- [Configure remediation for Microsoft Defender Antivirus detections](https://learn.microsoft.com/en-us/defender-endpoint/configure-remediation-microsoft-defender-antivirus)
- [Antivirus detection test using EICAR](https://learn.microsoft.com/en-us/defender-endpoint/validate-antimalware)