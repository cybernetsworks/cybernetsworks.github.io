---
layout: lesson
title: "Microsoft Defender for Endpoint Onboarding"
series: wire-finance
parent: endpoint-security-and-compliance-implementation
order: 5
description: "Onboard the Wire Finance Windows pilot to Microsoft Defender for Endpoint through Intune, verify sensor health and Advanced Hunting telemetry, and investigate and resolve an authorised antivirus test alert."
---

Throughout our endpoint security implementation, we have introduced BitLocker, Microsoft Defender Antivirus, Windows Defender Firewall, and Attack Surface Reduction.

We have configured these controls centrally through Microsoft Intune, inspected their effective settings on Windows, and performed controlled security tests.

However, consider what would happen if Olivia's workstation were operating remotely and encountered suspicious activity.

Would our security operations team need to access her workstation directly to understand what happened?

Could we investigate the processes involved, identify the affected device, and determine whether the activity was malicious from a central security platform?

This introduces our next endpoint security capability: **Microsoft Defender for Endpoint (MDE)**.

Our objective is to onboard our existing Windows pilot endpoint, establish centralised security visibility, retrieve actual endpoint telemetry through Advanced Hunting, and investigate our first controlled security alert.

### 1. Understand the Role of Microsoft Defender for Endpoint

During our earlier implementation, we configured Microsoft Defender Antivirus to provide centrally managed malware protection.

Microsoft Defender for Endpoint extends our endpoint security capabilities beyond local antivirus protection.

| Capability | Primary responsibility |
| ---------- | ---------------------- |
| Microsoft Defender Antivirus | Malware prevention, scanning, detection and remediation |
| Windows Defender Firewall | Network traffic protection |
| Attack Surface Reduction | Restricting commonly exploited application and operating system behaviours |
| Microsoft Defender for Endpoint | Centralised endpoint detection, security telemetry, investigation, response and device-risk assessment |
| Microsoft Intune | Device management and security policy configuration |

These capabilities complement one another.

Onboarding our workstation to Microsoft Defender for Endpoint does not replace the Antivirus, Firewall or ASR policies we have already established.

Instead, it introduces additional security visibility and investigation capabilities.

Our intended architecture is:

```text
Microsoft Intune
       │
       ├── BitLocker policy
       ├── Antivirus policy
       ├── Firewall policy
       ├── ASR policy
       └── EDR onboarding policy
                    │
                    ↓
          Managed Windows endpoint
                    │
                    ↓
          Defender endpoint sensor
                    │
             Security telemetry
                    │
                    ↓
          Microsoft Defender portal
                    │
          ┌─────────┼──────────┐
          ↓         ↓          ↓
        Alerts   Hunting   Investigation
                    │
                    ↓
          Security operations team
```

This establishes a foundation for our later security operations implementation.

### 2. Confirm Our Pilot Deployment Scope

We will continue using Olivia's existing Windows workstation.

| Reference                 | Wire Finance configuration       |
| ------------------------- | -------------------------------- |
| Corporate asset / VM name | WF-LT-001                      |
| Windows hostname          | DESKTOP-QDSCPUK                |
| Assigned employee         | Olivia Carter — Finance Analyst  |
| EDR onboarding policy     | WF-SEC-WIN-EDR-ONBOARDING       |
| Security-policy target    | SG-DEVICES-WINDOWS-PILOT        |
| Group membership type     | Assigned                         |
| Scope tag                 | Default                          |
| Excluded groups           | None                             |
| Onboarding package        | Auto from connector              |

Before proceeding, confirm that:

- Our intended Microsoft Entra device object remains a member of SG-DEVICES-WINDOWS-PILOT.
- The endpoint has an active Intune management connection.
- Microsoft Defender Antivirus remains operational.
- Our Microsoft 365 E5 licensing provides the required Defender for Endpoint capabilities.
- The administrative identity has the permissions required to configure the service integration and deploy the onboarding policy.
- The virtual machine has the outbound connectivity required to communicate with Microsoft Defender services.

Our VirtualBox workstation continues to use our standard NAT-only networking configuration.

Defender onboarding does not require us to introduce unsolicited inbound connectivity or configure VirtualBox port forwarding.

However, the endpoint must be able to reach the applicable Microsoft Defender service destinations.

Although our onboarding policy is intended to support a wider corporate deployment, we will initially assign it only to our Windows pilot device group.

We will not use a quick-deployment option that automatically targets all applicable Windows endpoints before completing our pilot validation.

### 3. Establish the Microsoft Defender–Intune Connection

Before creating our EDR onboarding policy, we need to establish the service-to-service connection between Microsoft Intune and Microsoft Defender for Endpoint.

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```text
Endpoint security
       ↓
Microsoft Defender for Endpoint
```

Review the existing connection status.

During our original implementation, the connection reported:

| Connection property | Initial state |
| ------------------- | ------------- |
| Connection status   | Unavailable   |
| Successful synchronisation | Not reported |

This established that we had not yet completed the required service integration.

**Enable the Microsoft Intune Connection**

Open the [Microsoft Defender portal](https://security.microsoft.com/).

During our original implementation, the relevant navigation was:

```text
Setup & configuration
          ↓
Settings
          ↓
Endpoints
          ↓
Optional features
          ↓
Microsoft Intune connection
```

Depending on the portal version, Microsoft documentation may refer to this section as **Advanced features** rather than **Optional features**.

**Navigation Issue — Endpoints Settings Not Visible**

During our initial investigation, the Endpoints settings were not immediately visible from the Settings landing page.

Rather than assume that Defender for Endpoint was unavailable, we accessed the integration settings directly:

[Microsoft Defender for Endpoint integration settings](https://security.microsoft.com/securitysettings/endpoints/integration)

The direct link successfully opened the relevant configuration page in our tenant.

If the page remains inaccessible, investigate the applicable Defender licensing, tenant configuration and administrative permissions before attempting alternative configuration methods.

Locate:

**Microsoft Intune connection**

Configure:

```text
Microsoft Intune connection = On
```

Select **Save preferences**.

This establishes the intended integration between Microsoft Defender for Endpoint and Microsoft Intune.

**Verify the Connection in Intune**

Return to the Microsoft Intune admin center:

```text
Endpoint security
       ↓
Microsoft Defender for Endpoint
```

Refresh the page and review the connection information.

Our original implementation subsequently reported:

| Connection property | Observed result |
| ------------------- | --------------- |
| Connection status   | Available       |
| Synchronisation     | Successful synchronisation timestamp displayed |

![Intune reports that the Defender for Endpoint connection is Available]({{ '/assets/images/active-directory/wf-edr-intune-connection-available.png' | relative_url }})

We have now established the service connection required for Intune to obtain the Defender onboarding configuration package.

However, connecting the two services does not automatically establish that our Windows workstation has been onboarded.

That requires a separate device onboarding configuration.

**Leave Additional Integration Controls Disabled**

During this implementation, we deliberately retained the following additional integration controls in their Off state.

| Integration capability | Wire Finance configuration |
| ---------------------- | -------------------------- |
| Defender security settings enforcement | Off |
| Windows compliance integration | Off |
| Mobile integration | Off |

These capabilities address different administrative and security requirements.

Defender security settings management can support managing applicable endpoint security configurations through Defender for Endpoint, including supported devices that are not enrolled in Intune.

Our current Windows endpoint is already managed through Intune, so we are not introducing that additional management architecture during this lesson.

Similarly, Windows compliance integration supports using Defender device-risk information as part of our Intune compliance evaluation.

We will configure and validate that capability during our dedicated Windows Compliance Policy and Device Risk lesson.

Our immediate objective is endpoint onboarding and security visibility, not device-risk-based compliance enforcement.

### 4. Capture the Endpoint's Pre-Onboarding State

Before deploying our EDR onboarding policy, we need to establish the existing state of the Defender for Endpoint sensor.

On Olivia's workstation, open **Windows PowerShell as Administrator** using an appropriately authorised administrative identity.

Run:

```powershell
Get-Service -Name Sense |
    Select-Object Name, DisplayName, Status, StartType
```

The `Sense` service is associated with the Microsoft Defender for Endpoint sensor on Windows.

Our original inspection returned:

| Service property | Observed value |
| ---------------- | -------------- |
| Service name     | `Sense`        |
| Status           | Stopped        |
| Startup type     | Manual         |

Although Microsoft Defender Antivirus was already operational, the Defender for Endpoint sensor was not running at the time of our inspection.

This reinforces the distinction between antivirus protection and Defender for Endpoint onboarding.

**Check the Local Onboarding State**

Run:

```powershell
Get-ItemProperty `
    -Path "HKLM:\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status" `
    -Name OnboardingState `
    -ErrorAction SilentlyContinue |
    Select-Object OnboardingState
```

During our original inspection, the command returned no value.

![PowerShell baseline before Microsoft Defender for Endpoint onboarding]({{ '/assets/images/active-directory/wf-edr-pre-onboarding-baseline.png' | relative_url }})

Our starting state was therefore:

| Validation check | Before onboarding |
| ---------------- | ----------------- |
| Microsoft Defender Antivirus | Already operational |
| `Sense` service | Stopped |
| `Sense` startup type | Manual |
| `OnboardingState` | No value returned |

The absence of an onboarding-state value is consistent with an endpoint that has not yet been onboarded.

However, an absent value alone is not a complete diagnostic result, particularly because our command suppresses retrieval errors.

If necessary, verify that the registry path is accessible and investigate any underlying errors.

We will not manually start the service, change its startup type, or create onboarding registry values.

Our objective is to establish the supported onboarding configuration through Microsoft Intune and observe the resulting endpoint state.

### 5. Create Our Endpoint Detection and Response Policy

Return to the Microsoft Intune admin center and navigate to:

```text
Endpoint security
       ↓
Endpoint detection and response
       ↓
Create policy
```

Configure the following:

| Field    | Selection                       |
| -------- | ------------------------------- |
| Platform | Windows                         |
| Profile  | Endpoint detection and response |

Select **Create**.

Under **Basics**, enter the policy name:

```text
WF-SEC-WIN-EDR-ONBOARDING
```

This policy will onboard our selected Windows endpoints to Microsoft Defender for Endpoint.

We are keeping the onboarding configuration separate from our Antivirus, Firewall and Attack Surface Reduction policies.

This maintains our modular approach to endpoint security management.

Select **Next** to proceed to Configuration settings.

#### Configure the EDR Onboarding Settings

Apply the following values:

| Setting | Wire Finance configuration |
| ------- | -------------------------- |
| MDE client configuration package type | **Auto from connector** |
| Sample Sharing | Not configured |
| Deprecated Telemetry Reporting Frequency | Not configured |

![Intune EDR onboarding policy set to Auto from connector]({{ '/assets/images/active-directory/wf-edr-policy-auto-from-connector.png' | relative_url }})

#### Why Are We Using Auto from Connector?

During our previous configuration, we established the service connection between Microsoft Intune and Microsoft Defender for Endpoint.

This allows Intune to obtain the appropriate onboarding configuration package directly through the connector.

Selecting **Auto from connector** automatically populated the:

**Onboarding blob from Connector**

This package provides the configuration required to associate the targeted endpoint with our organisation's Defender for Endpoint environment.

We do not need to manually download and distribute a separate onboarding script for each workstation.

We did not modify, export or publish the contents of the onboarding blob.

Organisational onboarding configuration should be handled through the approved administrative platform rather than copied unnecessarily into public documentation.

#### Why Is Sample Sharing Not Configured?

During our Microsoft Defender Antivirus implementation, we configured:

**Submit Samples Consent = Send safe samples automatically**

That setting belongs to our existing antivirus configuration.

We are not introducing a separate explicit Sample Sharing preference through this EDR onboarding policy.

Leaving Sample Sharing unconfigured does not establish that sample submission is disabled.

It means that this particular policy is not explicitly configuring that setting.

We will review Defender-related data handling and sample-sharing requirements separately rather than assume that every similarly named configuration controls the same behaviour.

#### Deprecated Telemetry Reporting Frequency

We will leave this setting as Not configured.

Our objective is to establish supported Defender onboarding and validate actual telemetry delivery.

We do not need to introduce a deprecated telemetry configuration simply because it remains visible within the policy interface.

### 6. Assign the EDR Onboarding Policy

Continue to **Scope tags** and retain:

**Default**

Under **Assignments**, configure:

| Assignment setting | Wire Finance configuration |
| ------------------ | -------------------------- |
| Included groups    | `SG-DEVICES-WINDOWS-PILOT`  |
| Excluded groups    | None                       |
| Intended endpoint  | `DESKTOP-QDSCPUK`           |
| Scope tag          | Default                    |

Confirm that our intended Windows device remains a member of the assigned pilot group.

Select **Review + create**.

Verify that:

- The correct Defender onboarding package has been selected.
- The package type is Auto from connector.
- No unnecessary sample-sharing or deprecated telemetry settings have been introduced.
- The policy targets only our intended Windows pilot device group.

Select **Create**.

We have now established the centrally managed onboarding configuration.

The targeted workstation will receive the applicable onboarding package through its Intune management connection.

### 7. Verify EDR Policy Delivery in Microsoft Intune

During our controlled pilot, we can initiate a manual device synchronisation.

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

Our original device synchronisation completed successfully.

However, as established during our previous endpoint security implementations, a successful overall device synchronisation does not independently prove that a particular security policy has been successfully processed.

Return to:

```text
Endpoint security
       ↓
Endpoint detection and response
       ↓
WF-SEC-WIN-EDR-ONBOARDING
```

Review the **Device and user check-in status**.

Our original policy report returned:

| Policy check-in status | Count |
| ---------------------- | ----- |
| Succeeded              | **1** |
| Error                  | 0     |
| Conflict               | 0     |
| Not applicable         | 0     |
| In progress            | 0     |

![Intune EDR policy deployment status with one success and zero failures]({{ '/assets/images/active-directory/wf-edr-intune-policy-success.png' | relative_url }})

This provides administrative evidence that our EDR onboarding policy was successfully processed by the targeted device.

**Verify the EDR Onboarding Status Report**

Within the Endpoint detection and response area, open:

**EDR Onboarding Status**

This report provides additional information about the onboarding state of applicable managed devices.

Our original implementation reported:

| Report property | Observed result |
| --------------- | --------------- |
| Windows devices onboarded | 1 of 1 |
| Device | `DESKTOP-QDSCPUK` |
| Managed by | Intune |
| Defender sensor state | Yes |

![Intune EDR Onboarding Status reports the pilot device as onboarded]({{ '/assets/images/active-directory/wf-edr-intune-onboarding-status.png' | relative_url }})

Both Intune reporting views now indicate successful onboarding of our pilot workstation.

However, we will also verify the actual Windows sensor state and corresponding cloud device record.

### 8. Verify Defender Onboarding Directly on Windows

Return to Olivia's workstation and open elevated Windows PowerShell.

Repeat our original service inspection:

```powershell
Get-Service -Name Sense |
    Select-Object Name, DisplayName, Status, StartType
```

Next, repeat the registry onboarding-state check:

```powershell
Get-ItemProperty `
    -Path "HKLM:\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status" `
    -Name OnboardingState `
    -ErrorAction SilentlyContinue |
    Select-Object OnboardingState
```

Our original post-onboarding results were:

| Local validation check | Before onboarding | After onboarding |
| ---------------------- | ----------------- | ---------------- |
| `Sense` service status | Stopped           | **Running**      |
| `Sense` startup type   | Manual            | **Automatic**    |
| `OnboardingState`      | No value returned | **1**            |

![PowerShell showing the Sense service running and onboarding state equal to one]({{ '/assets/images/active-directory/wf-edr-local-sensor-onboarded.png' | relative_url }})

The Defender for Endpoint sensor is now running, and Windows reports an onboarding state of `1`.

These results provide direct endpoint-side evidence that our onboarding configuration has taken effect.

However, a running sensor and local onboarding flag do not independently establish that current security telemetry is successfully reaching the Defender cloud service.

We must also investigate the corresponding Defender device record.

### 9. Verify the Device in Microsoft Defender

Open the [Microsoft Defender portal](https://security.microsoft.com/) and navigate to:

```text
Assets
   ↓
Devices
```

Search for our Windows hostname:

```text
DESKTOP-QDSCPUK
```

Open the corresponding device record.

Our original Defender device inspection reported:

| Device property   | Observed result    |
| ----------------- | ------------------ |
| Device name       | `desktop-qdscpuk`  |
| Onboarding status | Onboarded          |
| Health state      | Active             |
| Managed by        | Intune             |
| Operating system  | Windows 11 64-bit  |
| Security operations | Full             |

![Redacted Defender device details showing Active health and Onboarded status]({{ '/assets/images/active-directory/wf-edr-defender-cloud-health-redacted.png' | relative_url }})

The device record provides centralised information associated with our onboarded Windows workstation.

We can also inspect its **Last seen** timestamp to understand when Defender most recently observed activity from the endpoint.

**Understanding Our Device Records**

We now have another administrative and security record associated with our original corporate workstation.

| Platform | Purpose |
| -------- | ------- |
| Windows Autopilot | Hardware registration and provisioning |
| Microsoft Entra ID | Organisational device identity |
| Microsoft Intune | Device management and configuration |
| Microsoft Defender for Endpoint | Endpoint security visibility and investigation |

These records represent different aspects of the same corporate endpoint.

During future investigations, we must correlate the correct device identity rather than assume that matching computer names alone always identify the same device.

Where available, compare the associated device identifiers and reporting timestamps.

Our onboarding verification now includes three complementary sources:

```text
Microsoft Intune
Policy and onboarding report successful
                │
                ↓
Windows endpoint
Sense running and OnboardingState = 1
                │
                ↓
Microsoft Defender portal
Device onboarded and Active
```

These results establish successful onboarding of our pilot workstation.

However, we still need to demonstrate that actual endpoint activity can be retrieved centrally.

### 10. Verify Endpoint Telemetry Through Advanced Hunting

One of the important capabilities introduced through Microsoft Defender for Endpoint is access to endpoint security telemetry through Advanced Hunting.

Advanced Hunting allows authorised security personnel to query available security data using **Kusto Query Language (KQL)**.

This enables us to investigate endpoint activity without requiring direct access to the employee's workstation.

For our initial validation, we will generate a harmless process event and attempt to retrieve it through the Defender portal.

**Generate a Controlled Process Event**

On Olivia's workstation, open PowerShell and run:

```powershell
cmd.exe /c "echo WF_EDR_TELEMETRY_CHECK"
```

This command starts a Command Prompt process and displays a harmless text message.

The unique text value gives us a recognisable marker that we can search for within our endpoint telemetry.

We are not introducing malicious software or performing an attack simulation.

Our objective is simply to verify that a known process-creation activity can be retrieved centrally.

**Search for the Process Event**

Open the Microsoft Defender portal and navigate to:

```text
Investigation & response
          ↓
Hunting
          ↓
Advanced hunting
```

Enter the following KQL query:

```kql
DeviceProcessEvents
| where Timestamp > ago(7d)
| where DeviceName contains "QDSCPUK"
| where ProcessCommandLine contains "WF_EDR_TELEMETRY_CHECK"
| project Timestamp, DeviceName, FileName,
          ProcessCommandLine, InitiatingProcessFileName
| order by Timestamp desc
```

Select **Run query**.

**Understand Our First KQL Query**

Before examining the result, we should understand what the query is doing.

| Query component | Purpose |
| --------------- | ------- |
| `DeviceProcessEvents` | Selects the table containing process-creation and related endpoint activity |
| `where Timestamp > ago(7d)` | Restricts results to the previous seven days |
| `where DeviceName contains "QDSCPUK"` | Filters results associated with our pilot workstation's hostname |
| `where ProcessCommandLine contains "WF_EDR_TELEMETRY_CHECK"` | Searches for our unique test marker |
| `project` | Selects the fields relevant to our investigation |
| `order by Timestamp desc` | Displays the newest matching results first |

The query does not execute commands on Olivia's workstation.

It searches the security telemetry already available within our Defender environment.

We will use this capability extensively during our later security operations implementation.

**Initial Issue — No Matching Telemetry Returned**

During our original implementation, the first Advanced Hunting queries returned no matching results.

This was an important observation.

Our endpoint was already listed as onboarded, the Defender sensor was running, and the Intune policy reported Success.

However, our newly generated process event was not immediately available through Advanced Hunting.

Rather than recreate the onboarding policy or modify the sensor configuration, we investigated the available telemetry and reporting time range.

Broader queries initially returned older device events.

This indicated that we needed to investigate the freshness of the available data before concluding that onboarding had failed.

As an additional diagnostic query, we can inspect recent process activity from the device without filtering for our unique marker:

```kql
DeviceProcessEvents
| where Timestamp > ago(7d)
| where DeviceName contains "QDSCPUK"
| project Timestamp, DeviceName, FileName,
          ProcessCommandLine, InitiatingProcessFileName
| order by Timestamp desc
| take 20
```

This helps us distinguish between two different situations:

- The device has available process telemetry, but our specific test event has not appeared.
- No relevant process telemetry is available for the device.

Also confirm that the Advanced Hunting account has access to the intended device data and that the selected time range includes the test activity.

Allow for telemetry processing and reporting delays before repeating the query.

We should not assume that all endpoint telemetry becomes available immediately after onboarding.

**Confirm the Test Event**

When we repeated the investigation, our test event appeared within Advanced Hunting.

Our original result contained:

| Event field | Recorded value |
| ----------- | -------------- |
| Device | `desktop-qdscpuk` |
| Process | `cmd.exe` |
| Initiating process | `powershell.exe` |
| Process command line | `"cmd.exe" /c "echo WF_EDR_TELEMETRY_CHECK"` |
| Event timestamp shown | 3 November 2026, 12:59:33 AM |

![Advanced Hunting result showing the harmless test command and parent process]({{ '/assets/images/active-directory/wf-edr-advanced-hunting-process-telemetry.png' | relative_url }})

The returned event matched the unique command that we executed on our pilot workstation.

We also confirmed that newer device activity had started appearing.

This establishes a working endpoint telemetry path:

```text
PowerShell on Olivia's workstation
                 ↓
cmd.exe process created
                 ↓
Endpoint process telemetry
                 ↓
Microsoft Defender for Endpoint
                 ↓
Advanced Hunting
                 ↓
Matching process event retrieved
```

We have now demonstrated that actual activity originating from our corporate endpoint can be investigated centrally.

**What Have We Proven?**

| Validation activity | Result |
| ------------------- | ------ |
| Endpoint onboarding | Verified |
| Defender sensor operation | Verified |
| Device visibility in Defender | Verified |
| Process telemetry available | Verified |
| Specific test command retrieved | Verified |
| Initiating process identified | Verified |
| Dedicated behavioural attack detection | Not tested |

The successful process-event query establishes telemetry visibility.

It does not mean that the harmless command generated a security alert or that Defender identified it as malicious.

Telemetry and security alerts are related, but they are different types of evidence.

### 11. Generate Our First Controlled Security Alert

We have successfully retrieved endpoint process telemetry through Advanced Hunting.

Now we want to determine whether a security detection occurring on our onboarded workstation can also be investigated centrally through the Defender portal.

During our Microsoft Defender Antivirus implementation, we used the harmless EICAR antivirus test signature to validate local detection and remediation.

We will repeat the approved EICAR test now that Microsoft Defender for Endpoint onboarding is complete.

This provides an opportunity to observe the difference between local antivirus detection and centralised security alert reporting.

**Perform the Approved Antivirus Test**

Follow Microsoft's supported antivirus validation procedure:

[Validate Microsoft Defender Antivirus using EICAR](https://learn.microsoft.com/en-us/defender-endpoint/validate-antimalware)

Perform the test only on our authorised Wire Finance pilot endpoint.

Do not disable antivirus protection, introduce unnecessary exclusions, or use genuine malware.

During our original test, Microsoft Defender Antivirus detected the EICAR signature and prevented the test file.

We will now investigate the corresponding cloud security alert.

**Locate the Alert in Microsoft Defender**

Open the Microsoft Defender portal and navigate to:

```text
Investigation & response
          ↓
Incidents & alerts
          ↓
Alerts
```

Locate the alert associated with our pilot workstation and controlled EICAR test.

Our original implementation produced the following alert:

| Alert property | Observed result |
| -------------- | --------------- |
| Alert title | `'EICAR_Test_File' malware was prevented` |
| Detection source | Antivirus |
| Category | Malware |
| Severity | Informational |
| Affected device | `desktop-qdscpuk` |
| Result | Prevented |
| Date | 4 November 2026 |

This establishes that a detection originating from our onboarded endpoint was reported centrally within Microsoft Defender.

**Understand the Alert Severity**

During our earlier antivirus implementation, Windows Security classified the EICAR detection as Severe.

In our subsequent Defender cloud alert, the reported severity was Informational.

These values belong to different reporting contexts.

The local antivirus threat severity and the Defender XDR alert severity should not automatically be treated as interchangeable classifications.

We should examine the detection source, alert details, affected entities and surrounding activity rather than assume that a difference in displayed severity indicates a configuration failure.

### 12. Investigate the Alert Story

Open the EICAR alert and review the available investigation information.

Microsoft Defender provides contextual information that can help security analysts understand how an alert originated and which processes or files were involved.

Our original alert story included the following sequence:

```text
userinit.exe
      ↓
explorer.exe
      ↓
Notepad.exe
      ↓
EICAR.txt
```

![Redacted Defender EICAR antivirus alert process tree]({{ '/assets/images/active-directory/wf-edr-eicar-alert-story-redacted.png' | relative_url }})

This investigation context allows us to examine the activity associated with the detection rather than simply view the alert title.

The displayed sequence relates to the user session, application activity and detected test file.

The final `EICAR.txt` entity represents a file, not an executable child process.

**Understanding the Investigation Context**

| Entity | Relevant context |
| ------ | ---------------- |
| `userinit.exe` | Associated with Windows user-session initialisation |
| `explorer.exe` | Windows shell process |
| `Notepad.exe` | Text-editing application involved in the test |
| `EICAR.txt` | Harmless antivirus test file associated with the detection |

The presence of these processes in an alert story does not mean that every process involved was malicious.

Legitimate Windows processes and applications can appear in security investigations because they participated in, or were associated with, the relevant activity.

A security analyst must investigate the relationships between those entities and determine what actually occurred.

For this test, we already know the business context: we deliberately generated the EICAR signature to validate our endpoint security reporting.

In a real investigation, that context may not be immediately available.

The analyst would need to examine additional evidence before reaching a conclusion.

**Antivirus Detection vs Behavioural EDR Detection**

This distinction is particularly important.

Our EICAR alert lists its detection source as:

**Antivirus**

Therefore, this test verifies:

- Microsoft Defender Antivirus recognised the test signature.
- The endpoint reported the prevention activity centrally.
- Microsoft Defender presented a corresponding security alert.
- The alert included useful investigation context.

It does not establish that a dedicated behavioural Endpoint Detection and Response attack simulation was performed.

Our earlier Advanced Hunting exercise separately verified process telemetry.

Together, these tests establish two complementary capabilities.

| Validation exercise | Capability demonstrated |
| ------------------- | ----------------------- |
| Harmless process-creation command | Endpoint process telemetry |
| EICAR antivirus test | Antivirus prevention and centralised alert reporting |
| Dedicated behavioural EDR attack simulation | Not performed |

We will introduce more advanced detection and incident investigation exercises during our security operations implementation.

### 13. Classify and Resolve Our First Test Alert

Once a security alert has been investigated, the analyst must determine how it should be classified and whether it can be resolved.

Our EICAR alert was deliberately generated during an authorised security validation exercise.

Microsoft Defender correctly recognised the test signature.

We therefore should not classify the alert as a False positive simply because the activity was harmless.

A False positive would indicate that the detection incorrectly identified the activity as suspicious or malicious.

In our case, the detection behaved as intended.

**Classify the Alert**

Within the alert's management view, configure:

| Alert management property | Wire Finance selection |
| ------------------------- | ---------------------- |
| Classification | **Informational, expected activity** |
| Status | **Resolved** |

Where the portal requests additional classification details, select the available activity type that accurately represents the authorised test.

An investigation comment can also be recorded to explain the context.

For example:

```text
Authorised Wire Finance endpoint security validation.

EICAR antivirus test performed on pilot endpoint
DESKTOP-QDSCPUK to verify antivirus prevention,
Defender cloud alert reporting and investigation visibility.

Expected test activity. No genuine malware was introduced.
```

This is an example investigation comment that can be used to improve the audit trail. It is not a claim that this exact comment was entered during our original test.

Our original alert was classified as Informational, expected activity and marked Resolved.

![Defender alert showing the resolved and expected-activity disposition]({{ '/assets/images/endpoint-security/wf-edr-eicar-alert-resolved-redacted.png' | relative_url }})

**Why Does Classification Matter?**

Security alert classification helps establish the outcome of an investigation.

| Classification | Purpose |
| -------------- | ------- |
| True positive | The investigation establishes that the detected activity represents a genuine threat |
| Informational, expected activity | The activity was correctly detected but was authorised or expected |
| False positive | The detection incorrectly identified the activity |

These classifications support more accurate security reporting and help distinguish genuine threats from legitimate or incorrectly detected activity.

Resolving an alert records its investigation status.

It does not independently establish that every associated threat has been remediated, nor does it necessarily resolve an associated incident.

In our controlled test, we had already established that the test file was prevented and that the activity was authorised.

We could therefore resolve the alert with the appropriate classification.

For the first time in our Wire Finance deployment journey, we have followed an endpoint security activity through a complete introductory investigation workflow.

```text
Controlled endpoint activity
             ↓
Antivirus detection and prevention
             ↓
Centralised Defender alert
             ↓
Investigation
             ↓
Classification
             ↓
Resolution
```

This introduces the security operations workflow that we will develop further in later chapters.

---

### Troubleshooting — Defender for Endpoint Onboarding and Telemetry

Our Defender for Endpoint implementation introduced several service integration, onboarding, reporting and investigation dependencies.

If a validation step fails, we need to establish which part of the configuration requires investigation before making changes.

**Problem 1 — Defender Connection Reports Unavailable**

If the Microsoft Defender for Endpoint connection within Intune reports Unavailable:

1. Confirm that the required Defender for Endpoint licensing and tenant configuration are available.
2. Verify the administrative identity's permissions.
3. Open the Defender endpoint integration settings.
4. Confirm that Microsoft Intune connection is On.
5. Confirm that the configuration was saved.
6. Return to Intune and refresh the connection status.

Where the portal navigation does not expose the intended integration settings, use the supported direct link:

[Defender for Endpoint integration settings](https://security.microsoft.com/securitysettings/endpoints/integration)

Do not create unnecessary onboarding policies while the required service integration remains unavailable.

**Problem 2 — Auto from Connector Is Not Available**

If the EDR policy does not offer Auto from connector, or the onboarding blob is not populated, investigate the service connection.

Confirm that:

- The Microsoft Intune connection is enabled in Defender.
- Intune reports the connection as Available.
- The required administrative permissions are present.
- The appropriate Windows onboarding profile has been selected.

Do not manually construct or modify an onboarding blob.

We want the onboarding package to originate from the correct organisational Defender environment.

**Problem 3 — EDR Policy Remains Pending**

If the onboarding policy does not report successful processing:

- Confirm membership in `SG-DEVICES-WINDOWS-PILOT`.
- Verify the correct device object is targeted.
- Inspect the endpoint's Intune check-in information.
- Review the named EDR policy's deployment status.
- Inspect the EDR Onboarding Status report.
- Initiate a manual device synchronisation where appropriate.
- Investigate errors or conflicting onboarding configurations.

Do not recreate the policy simply because its reporting state has not yet updated.

**Problem 4 — Sense Service Is Not Running**

If Intune reports successful policy processing but the Defender sensor remains stopped, repeat:

```powershell
Get-Service -Name Sense |
    Select-Object Name, DisplayName, Status, StartType
```

Also inspect the onboarding state:

```powershell
Get-ItemProperty `
    -Path "HKLM:\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status" `
    -Name OnboardingState `
    -ErrorAction SilentlyContinue |
    Select-Object OnboardingState
```

Where further investigation is required, open Event Viewer and inspect:

```text
Applications and Services Logs
              ↓
Microsoft
              ↓
Windows
              ↓
SENSE
              ↓
Operational
```

Review relevant onboarding, sensor and connectivity errors.

The SENSE event-log inspection is an additional recommended troubleshooting activity. Our original implementation did not require us to resolve a sensor-startup failure.

Do not manually force the service startup configuration or create registry values simply to make the expected validation results appear.

Investigate the supported onboarding mechanism and its reported errors.

**Problem 5 — Device Does Not Appear in the Defender Portal**

If the local endpoint reports a successful onboarding state but the device is not visible within Defender, investigate:

| Investigation area | What to establish |
| ------------------ | ----------------- |
| Device identity | Whether the correct hostname and corresponding device record are being searched |
| Tenant | Whether the endpoint was onboarded to the intended Defender environment |
| Portal permissions | Whether the administrative account can view the relevant device |
| Sensor health | Whether the Defender sensor is operational |
| Network connectivity | Whether the device can communicate with required Defender service destinations |
| Reporting delay | Whether the onboarding information has reached the cloud service |
| Existing device records | Whether an older or duplicate record is affecting the investigation |

Our NAT-only VirtualBox configuration should provide the required outbound connectivity, provided the host network and applicable security controls permit access to the required Microsoft services.

Successful connectivity to Microsoft Entra or Intune endpoints does not independently establish connectivity to every Defender for Endpoint service destination.

Use Microsoft's documented Defender connectivity requirements and diagnostic procedures when investigating sensor communication problems.

**Problem 6 — Advanced Hunting Returns No Recent Events**

This was an issue we encountered during our original implementation.

The Defender portal recognised our device as onboarded, but the newly generated process event was not immediately visible.

Before assuming that onboarding has failed:

1. Confirm that the endpoint's Defender sensor is operational.
2. Review the device's health and Last seen information.
3. Confirm that Advanced Hunting is using the appropriate time range.
4. Verify that the account has access to the intended endpoint telemetry.
5. Remove restrictive query filters temporarily.
6. Inspect the newest available device events.
7. Allow for data processing and reporting delays.
8. Repeat the controlled process test where necessary.

Avoid modifying the onboarding policy or weakening endpoint security settings simply because an individual hunting query returns no results.

During our original implementation, the expected process telemetry subsequently became available without requiring us to redesign the EDR onboarding configuration.

**Problem 7 — EICAR Is Detected Locally but No Cloud Alert Appears**

If Windows Security reports the EICAR detection but no corresponding alert appears in Defender:

- Confirm that the test occurred after successful onboarding.
- Verify the affected device's current sensor health.
- Review the alert queue's filters, time range and severity selections.
- Check whether the alert has already been grouped into an incident.
- Confirm that the administrative identity can access the relevant security alerts.
- Allow for security alert processing and reporting delays.

Do not disable antivirus protection or introduce genuine malware to generate a more visible result.

Our objective is to validate the supported security reporting path safely.

**Problem 8 — Confusing Telemetry with Security Alerts**

A process event appearing within Advanced Hunting does not automatically mean that Defender classified the activity as malicious.

Similarly, a successful antivirus detection does not independently establish that every EDR capability has been tested.

We must identify which security capability generated the evidence and interpret it accordingly.

### Our Defender for Endpoint Validation Checkpoint

We have now implemented our initial Defender for Endpoint onboarding configuration and verified centralised security visibility for our Windows pilot workstation.

| Validation activity | Recorded Wire Finance result |
| ------------------- | ---------------------------- |
| Defender–Intune service connection | Available |
| Connector synchronisation | Successful |
| Policy name | `WF-SEC-WIN-EDR-ONBOARDING` |
| Onboarding package | Auto from connector |
| Target group | `SG-DEVICES-WINDOWS-PILOT` |
| Target device | `DESKTOP-QDSCPUK` |
| Intune policy status | 1 Succeeded |
| Reported errors | 0 |
| Reported conflicts | 0 |
| EDR Onboarding Status | 1 of 1 Windows devices onboarded |
| `Sense` service | Running |
| `Sense` startup type | Automatic |
| Local onboarding state | `1` |
| Defender onboarding status | Onboarded |
| Defender health state | Active |
| Defender management information | Intune |
| Defender security operations | Full |
| Advanced Hunting process telemetry | Verified |
| Controlled process command | Retrieved successfully |
| Initiating process information | Verified |
| EICAR antivirus prevention | Verified |
| Centralised security alert | Verified |
| Alert investigation context | Verified |
| Alert classification | Informational, expected activity |
| Alert status | Resolved |
| Dedicated behavioural EDR attack simulation | Not performed |
| Defender security settings enforcement integration | Off |
| Windows device-risk compliance integration | Off |
| Automated investigation configuration | Not independently configured or validated |
| Microsoft Sentinel integration | Not yet implemented |
| Wider corporate deployment | Not yet authorised |

Our pilot workstation is now onboarded to Microsoft Defender for Endpoint.

We have established a working path from endpoint activity to centralised process telemetry, security alert investigation, classification and resolution.

However, we have not yet independently tested every Defender detection or response capability.

We have also not introduced our planned device-risk compliance requirements or centralised Microsoft Sentinel monitoring architecture.

Those activities remain part of our subsequent implementation stages.

### Where This Takes Us

Throughout our endpoint security implementation, we have established several complementary security capabilities.

| Security control | Primary purpose |
| ---------------- | --------------- |
| BitLocker | Protect organisational information stored on the endpoint |
| Microsoft Defender Antivirus | Detect and remediate malicious content and activity |
| Windows Defender Firewall | Control network communication and reduce unnecessary exposure |
| Attack Surface Reduction | Reduce exposure to commonly exploited application behaviours |
| Microsoft Defender for Endpoint | Centralised endpoint security visibility, detection, investigation and response |

We now have both locally enforced security controls and centralised endpoint investigation capabilities.

However, our Windows workstation also contains many operating system security settings that extend beyond the individual policies we have implemented.

We need to evaluate those settings and establish a consistent hardening configuration.

This introduces our next implementation stage: **Windows Security Baseline and Hardening**.

Rather than blindly apply every setting within a Microsoft security baseline, we will review its recommendations against our existing BitLocker, Antivirus, Firewall and ASR configurations.

We will identify potential policy conflicts, assess the capabilities and limitations of our VirtualBox endpoint, and establish appropriate configuration ownership.

We will then apply the approved hardening settings to our Windows pilot device group and verify their resulting state.

**Next: Windows Security Baseline and Hardening — strengthening the underlying Windows security configuration without introducing conflicting endpoint policies.**

---

**Microsoft references:**

- [Configure Microsoft Defender for Endpoint with Intune and onboard devices](https://learn.microsoft.com/en-us/intune/device-security/microsoft-defender/configure-integration)
- [Deploy endpoint detection and response policies with Intune](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/deploy-edr)
- [Endpoint detection and response policy settings](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/ref-edr-settings)
- [Onboard Windows devices using Microsoft Intune](https://learn.microsoft.com/en-us/defender-endpoint/configure-endpoints-mdm)
- [Troubleshoot Microsoft Defender for Endpoint onboarding issues](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-onboarding)
- [Configure device connectivity to Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/configure-environment)
- [Advanced Hunting overview](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-overview)
- [DeviceProcessEvents table reference](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceprocessevents-table)
- [Validate Microsoft Defender Antivirus](https://learn.microsoft.com/en-us/defender-endpoint/validate-antimalware)
- [Investigate alerts in Microsoft Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/investigate-alerts)