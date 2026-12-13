---
layout: lesson
title: "Attack Surface Reduction — Company-Wide Rules and Pilot Validation"
series: wire-finance
parent: endpoint-security-and-compliance-implementation
order: 4
description: "Deploy and verify the Wire Finance Attack Surface Reduction standard in Intune, with three enforced rules, 15 audit rules, Controlled Folder Access evaluation and a safe WMI audit test."
---

Throughout our endpoint security implementation, we have introduced three complementary security controls.

BitLocker protects organisational information stored on our workstation, Microsoft Defender Antivirus helps detect and remediate malicious content, and Windows Defender Firewall controls network communication.

However, attackers can also exploit the capabilities of legitimate applications.

For example, a Microsoft Office application may be manipulated into launching an unexpected process, executing a harmful script, or creating executable content.

The application itself may be legitimate, but the behaviour it performs could introduce a security risk.

This introduces our next endpoint security control: **Attack Surface Reduction (ASR)**.

Rather than relying exclusively on detecting malicious files, ASR helps reduce the opportunities for attackers to exploit common application and operating system behaviours.

Our objective is to establish a corporate Windows ASR standard that can eventually protect the wider Wire Finance workforce without unnecessarily disrupting legitimate business activities.

### 1. Establish Our ASR Deployment Strategy

Unlike some of our previous security configurations, Attack Surface Reduction can directly affect how legitimate applications, scripts, and administrative tools operate.

Immediately placing every available ASR rule into Block mode could introduce unnecessary disruption.

For Wire Finance, we will use a combination of enforcement and evaluation.

| ASR mode | Behaviour |
| -------- | --------- |
| Block | Prevents activity that matches the applicable rule |
| Audit | Records matching activity without enforcing the corresponding block |
| Warn | Warns the user and may permit a temporary bypass, where supported |
| Disabled | Explicitly disables the rule |
| Not configured | The policy does not establish a configuration for that rule |

Our initial approach will be to enforce a small set of standard-protection rules while placing the remaining applicable rules into Audit mode.

```text
Configure ASR rules
         ↓
Standard protection rules → Block
Additional applicable rules → Audit
         ↓
Deploy to Windows pilot
         ↓
Verify effective rule settings
         ↓
Investigate audit events
         ↓
Evaluate application compatibility
         ↓
Introduce controlled enforcement
         ↓
Approve wider deployment
```

Audit mode does not prevent the activity it records.

It provides evidence that helps us understand the potential impact of enabling enforcement.

Although Olivia Carter is our initial pilot employee, we are designing a corporate Windows security policy rather than a Finance-specific configuration.

Any department-specific exceptions will be investigated, justified, and tested separately.

### 2. Confirm Our Pilot Deployment Scope

We will continue using the same Windows pilot device group established during our previous security implementations.

| Reference                 | Wire Finance configuration      |
| ------------------------- | ------------------------------- |
| Corporate asset / VM name | `WF-LT-001`                     |
| Windows hostname          | `DESKTOP-QDSCPUK`               |
| Assigned employee         | Olivia Carter — Finance Analyst |
| ASR policy                | `WF-SEC-WIN-ASR`                |
| Security-policy target    | `SG-DEVICES-WINDOWS-PILOT`      |
| Group membership type     | Assigned                        |
| Scope tag                 | Default                         |
| Later deployment scope    | `SG-DEVICES-WINDOWS-CORPORATE`  |

Before proceeding, confirm that our intended workstation remains a member of the Windows pilot device group and has a healthy Intune management connection.

Our virtual machine continues to use our standard NAT-only networking configuration.

We should also confirm that Microsoft Defender Antivirus remains operational in its normal active mode, with real-time protection enabled and current security intelligence.

Several ASR capabilities depend on Microsoft Defender Antivirus and its supporting protection services.

Where necessary, rerun the antivirus health checks established during our previous lesson.

We have already introduced BitLocker, centrally managed antivirus protection, and Windows Firewall.

We will now introduce ASR as a separate modular security configuration.

### 3. Examine the Existing ASR Configuration

Before introducing our ASR policy, we need to establish whether the endpoint already has explicitly configured ASR rules.

On Olivia's workstation, open **Windows PowerShell as Administrator** using an appropriately authorised administrative identity.

Run:

```powershell
$p = Get-MpPreference

$ids = @($p.AttackSurfaceReductionRules_Ids | Where-Object { $_ })
$actions = @($p.AttackSurfaceReductionRules_Actions | Where-Object { $null -ne $_ })

if ($ids.Count -eq 0) {
    'No explicitly configured ASR rules found.'
} else {
    for ($i = 0; $i -lt [Math]::Min($ids.Count, $actions.Count); $i++) {
        [PSCustomObject]@{
            RuleId = $ids[$i]
            Action = $actions[$i]
        }
    }
}
```

This command retrieves the currently reported ASR rule identifiers and their associated configuration actions.

Our original endpoint inspection returned:

```text
No explicitly configured ASR rules found.
```

![Defender returned no explicitly configured ASR rules before deployment]({{ '/assets/images/active-directory/wf-asr-before-policy-no-rules.png' | relative_url }})

This established that the Defender preferences did not contain an explicitly configured ASR rule list at the time of our inspection.

It does not mean that Microsoft Defender Antivirus, Windows Firewall, or other Windows security capabilities were disabled.

Our objective is to introduce an explicit, centrally managed ASR configuration through Microsoft Intune.

### 4. Create Our Attack Surface Reduction Policy

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```text
Endpoint security
       ↓
Attack surface reduction
       ↓
Create Policy
```

Configure the following:

| Field    | Selection                      |
| -------- | ------------------------------ |
| Platform | Windows                        |
| Profile  | Attack Surface Reduction Rules |

Select **Create**.

Under **Basics**, enter:

| Field       | Value                                                                   |
| ----------- | ----------------------------------------------------------------------- |
| Name        | `WF-SEC-WIN-ASR`                                                         |
| Description | Wire Finance corporate attack surface reduction controls — pilot evaluation |

Select **Next** to proceed to Configuration settings.

### 5. Configure the Attack Surface Reduction Rules

Intune allows us to configure individual ASR rules independently.

This is important because different rules address different attack techniques and may introduce different application compatibility considerations.

Configure the following values:

| #  | Attack Surface Reduction rule                                                                     | Wire Finance mode  |
| -- | ------------------------------------------------------------------------------------------------- | ------------------ |
| 1  | Block abuse of exploited vulnerable signed drivers (Device)                                       | **Block**          |
| 2  | Block Adobe Reader from creating child processes                                                   | Audit              |
| 3  | Block all Office applications from creating child processes                                        | Audit              |
| 4  | Block credential stealing from the Windows local security authority subsystem                      | **Block**          |
| 5  | Block executable content from email client and webmail                                             | Audit              |
| 6  | Block executable files from running unless they meet a prevalence, age, or trusted list criterion  | Audit              |
| 7  | Block execution of potentially obfuscated scripts                                                  | Audit              |
| 8  | Block JavaScript or VBScript from launching downloaded executable content                          | Audit              |
| 9  | Block Office applications from creating executable content                                         | Audit              |
| 10 | Block Office applications from injecting code into other processes                                 | Audit              |
| 11 | Block Office communication application from creating child processes                               | Audit              |
| 12 | Block persistence through WMI event subscription                                                    | **Block**          |
| 13 | Block process creations originating from PsExec and WMI commands                                   | Audit              |
| 14 | Block untrusted and unsigned processes that run from USB                                           | Audit              |
| 15 | Block Win32 API calls from Office macros                                                            | Audit              |
| 16 | Use advanced protection against ransomware                                                        | Audit              |
| 17 | Block Webshell creation for Servers                                                                | **Not configured** |
| 18 | Block use of copied or impersonated system tools                                                   | Audit              |
| 19 | Block rebooting machine in Safe Mode                                                               | Audit              |

Our initial configuration therefore consists of:

| Rule configuration | Number of rules |
| ------------------ | --------------- |
| Block              | 3               |
| Audit              | 15              |
| Not configured     | 1               |
| Total              | 19              |

![Rule-by-rule Intune configuration review showing Block and Audit selections]({{ '/assets/images/active-directory/wf-asr-intune-rule-configuration.png' | relative_url }})

The three enforced rules align with Microsoft's standard-protection ASR rule category.

The other applicable rules will initially remain in Audit mode while we evaluate their impact.

The server-specific webshell protection rule remains unconfigured because our current policy targets Windows client endpoints.

#### Why Are We Enforcing Three Rules Immediately?

Our initial Block rules address three important areas of endpoint security.

**Block abuse of exploited vulnerable signed drivers**

Attackers may abuse legitimately signed but vulnerable drivers to perform unauthorised privileged activities.

This ASR rule helps prevent applications from writing vulnerable signed drivers to the device.

However, it does not independently prevent an already-present vulnerable driver from loading.

The Microsoft vulnerable driver blocklist and other Windows platform protections address related aspects of driver security.

**Block credential stealing from the Windows local security authority subsystem**

The Local Security Authority Subsystem Service, commonly associated with `lsass.exe`, performs important Windows authentication and security functions.

Malicious processes may attempt to access sensitive credential material associated with this service.

This rule helps prevent unauthorised processes from accessing LSASS memory.

It complements other credential-protection capabilities, including LSA protection and Credential Guard.

We will evaluate those additional platform protections during our later Windows Security Baseline and Hardening lesson.

**Block persistence through WMI event subscription**

Windows Management Instrumentation (WMI) supports legitimate operating system management and automation.

However, attackers may also abuse permanent WMI event subscriptions to establish persistence on a compromised device.

This rule helps prevent the creation of malicious persistence mechanisms through WMI event subscriptions.

It does not disable WMI as a whole.

If Wire Finance later introduces Microsoft Configuration Manager or another management solution that depends heavily on WMI, we must reassess compatibility with this rule before expanding enforcement.

#### Why Are We Auditing Office-Related Rules?

Wire Finance employees use Microsoft Word, Excel, Outlook, and other productivity applications as part of their normal working activities.

Some legitimate business workflows may involve:

- Office macros.
- Document automation.
- Application integrations.
- Child-process creation.
- Scripts and administrative utilities.

These capabilities can also be abused by attackers.

Immediately blocking all such behaviours without understanding our business requirements could disrupt legitimate employee activities.

Our initial Audit configuration allows us to investigate matching activity before deciding whether the affected rules should move into Block mode.

For example, Olivia may use an approved Excel automation workflow that performs an activity monitored by an ASR rule.

An audit event would allow us to investigate that behaviour before introducing enforcement.

However, the absence of audit events does not automatically establish that every business workflow is compatible.

We must exercise representative workloads during our evaluation.

#### Understanding the Two WMI-Related Rules

Notice that we have configured two different WMI-related ASR rules.

| Rule                                                                | Mode  |
| ------------------------------------------------------------------- | ----- |
| Block persistence through WMI event subscription                     | Block |
| Block process creations originating from PsExec and WMI commands     | Audit |

These rules address different behaviours.

The first targets persistence through WMI event subscriptions.

The second evaluates process creation originating from WMI or PsExec.

This distinction will become particularly important during our functional testing later in this lesson.

#### Does Our USB Rule Disable Removable Storage?

We have configured:

**Block untrusted and unsigned processes that run from USB = Audit**

This rule addresses suspicious executable content associated with removable USB storage.

It does not disable USB ports, prevent ordinary file copying, or establish comprehensive removable-storage access restrictions.

Even when moved into Block mode, its purpose remains different from a general removable-storage control policy.

If Wire Finance requires restrictions on reading from or writing to removable storage, we will need a separate Device Control design.

### 6. Configure Controlled Folder Access

In addition to our ASR rules, we will introduce Controlled Folder Access for evaluation.

Controlled Folder Access helps protect designated folders against unauthorised changes by untrusted applications.

This capability can help reduce the impact of malicious activity such as ransomware attempting to modify or encrypt important files.

Configure the following settings:

| Setting                                      | Wire Finance configuration |
| -------------------------------------------- | -------------------------- |
| Enable Controlled Folder Access              | **Audit Mode**             |
| Controlled Folder Access Protected Folders   | No custom entries          |
| Controlled Folder Access Allowed Applications | No custom entries         |
| Attack Surface Reduction Only Exclusions     | No entries                 |

Windows maintains a built-in set of protected folders for Controlled Folder Access.

Leaving the custom protected-folder list empty does not mean that no folders are covered by the feature.

Similarly, leaving the allowed-application list empty does not mean that every legitimate application will be treated as untrusted.

We are simply not introducing additional custom folders, application exceptions, or ASR exclusions during this initial evaluation.

#### Why Controlled Folder Access Audit Mode?

We want to understand which applications attempt to modify protected locations before introducing blocking.

For example, a legitimate financial application may need to write reports or export files into a protected folder.

We should investigate such activities before deciding whether the application requires an approved exception.

| Controlled Folder Access mode | Behaviour                                         |
| ----------------------------- | ------------------------------------------------- |
| Disabled                      | Controlled Folder Access protection is inactive   |
| Audit                         | Records qualifying activity without blocking it   |
| Enabled                       | Blocks applicable unauthorised file modifications |

Our current configuration is Audit mode.

We have not established Controlled Folder Access blocking across Wire Finance.

#### Controlled Folder Access vs Advanced Ransomware Protection

Our ASR rule list also contains:

**Use advanced protection against ransomware = Audit**

Although these capabilities complement each other, they are not the same security control.

| Capability                            | Primary purpose                                                        |
| ------------------------------------- | ---------------------------------------------------------------------- |
| Advanced protection against ransomware | Evaluates potentially ransomware-related executable behaviour          |
| Controlled Folder Access               | Evaluates attempts by untrusted applications to modify protected files |

Both are configured for evaluation during our initial pilot.

Neither is being presented as an enforced ransomware-blocking configuration in this lesson.

### 7. Maintain Clear Security Policy Ownership

During our Microsoft Defender Antivirus implementation, we configured Network Protection in Audit mode.

That setting already belongs to:

`WF-SEC-WIN-ANTIVIRUS`

We must avoid unnecessarily configuring it again through our ASR policy.

Our current configuration ownership is:

| Security capability            | Policy owner            | Current configuration |
| ------------------------------ | ----------------------- | --------------------- |
| Microsoft Defender Antivirus   | `WF-SEC-WIN-ANTIVIRUS`  | Centrally managed     |
| Network Protection             | `WF-SEC-WIN-ANTIVIRUS`  | Audit                 |
| Attack Surface Reduction rules | `WF-SEC-WIN-ASR`        | Block and Audit       |
| Controlled Folder Access       | `WF-SEC-WIN-ASR`        | Audit                 |
| Windows Firewall               | `WF-SEC-WIN-FIREWALL`   | Enabled               |

Our ASR policy should leave Network Protection unconfigured rather than introduce another policy that attempts to manage the same setting.

This is one of the reasons we established a modular security architecture.

Each important security setting should have a clearly understood configuration owner.

We should also avoid introducing broad ASR exclusions covering entire Windows directories, Microsoft Office installations, or user profiles.

Exclusions can reduce the effectiveness of our security configuration.

Where a compatibility problem is identified, investigate the specific rule, affected application, and supported exclusion options.

Introduce the narrowest approved exception only when justified.

### 8. Assign Our ASR Policy to the Pilot

Continue to **Scope tags** and retain:

**Default**

Under **Assignments**, configure:

| Assignment setting | Wire Finance configuration |
| ------------------ | -------------------------- |
| Included groups    | `SG-DEVICES-WINDOWS-PILOT`  |
| Excluded groups    | None                       |
| Intended endpoint  | `DESKTOP-QDSCPUK`           |
| Scope tag          | Default                    |

Confirm that our intended Windows device remains a member of the assigned pilot device group.

Select **Review + create**.

Before creating the policy, verify that:

- Three standard-protection rules are configured as Block.
- Fifteen additional rules are configured as Audit.
- The server-specific webshell rule remains unconfigured.
- Controlled Folder Access is configured as Audit.
- No unnecessary ASR exclusions have been introduced.
- Network Protection retains its existing antivirus policy ownership.
- The policy targets only our intended Windows pilot device population.

Select **Create**.

Although our policy is intended to become a corporate Windows ASR standard, we are deliberately limiting its initial assignment to our pilot workstation.

#### Policy Naming Correction

During our original implementation, the ASR policy was initially created using the name:

`WIN-SEC-WIN-ASR`

This did not align with our established Wire Finance security-policy naming convention.

The approved policy name is:

`WF-SEC-WIN-ASR`

We will use this naming convention throughout our implementation documentation.

If an existing policy was created using the incorrect name, navigate to its **Properties**, edit **Basics**, and correct the name.

There is no need to recreate a working security policy simply to correct its display name.

Some of our original Intune reporting screenshots retain the earlier policy name.

We will preserve those screenshots as historical evidence rather than modify them to suggest that the naming mistake never occurred.

The naming correction was confirmed during our final validation checklist.

### 9. Verify the Effective ASR Rule Configuration

Allow the managed workstation to receive the policy through its Intune management connection.

During our controlled pilot, a manual device synchronisation may help initiate policy processing.

However, enrolled Windows devices normally check in automatically. Administrators do not need to manually synchronise every workstation during a wider deployment.

On Olivia's workstation, open elevated Windows PowerShell.

Run:

```powershell
$p = Get-MpPreference

for ($i = 0; $i -lt $p.AttackSurfaceReductionRules_Ids.Count; $i++) {
    [PSCustomObject]@{
        RuleId = $p.AttackSurfaceReductionRules_Ids[$i]
        Action = $p.AttackSurfaceReductionRules_Actions[$i]
    }
}

$p.EnableControlledFolderAccess
```

This command retrieves the reported ASR rule identifiers and their associated action values.

Unlike the descriptive rule names presented in Intune, Windows identifies individual ASR rules using globally unique identifiers (GUIDs).

Each configured rule also has an associated action value.

| ASR action value | Meaning        |
| ---------------- | -------------- |
| `0`              | Disabled       |
| `1`              | Block          |
| `2`              | Audit          |
| `5`              | Not configured |
| `6`              | Warn           |

These values allow us to interpret the numeric configuration returned by Windows.

A rule that is not configured may be absent from the returned rule list rather than explicitly reporting a value of `5`.

Our original endpoint inspection returned 18 configured ASR rule GUIDs.

| Reported action | Number of configured rules |
| --------------- | -------------------------- |
| `1` — Block     | 3                          |
| `2` — Audit     | 15                         |
| Total           | 18                         |

The final Controlled Folder Access value was:

```text
2
```

This corresponds to Audit mode.

![ASR rule IDs showing three Block and fifteen Audit values, with CFA audit mode]({{ '/assets/images/active-directory/wf-asr-rule-modes-confirmed.png' | relative_url }})

The returned rule distribution matches our intended policy configuration.

However, confirming the number of configured rules in each mode is not quite the same as verifying every individual rule assignment.

#### Verify Individual Rule Identities

For additional configuration assurance, compare the returned rule GUIDs against Microsoft's [Attack Surface Reduction rules reference](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference).

For our three standard-protection rules, the expected identifiers are:

| ASR rule                                          | Rule GUID                              | Expected action |
| ------------------------------------------------- | -------------------------------------- | --------------- |
| Block abuse of exploited vulnerable signed drivers | `56A863A9-875E-4185-98A7-B882C64B5CE5` | `1`             |
| Block credential stealing from LSASS               | `9E6C4E1F-7D60-472F-BA1A-A39EF669E4B2` | `1`             |
| Block persistence through WMI event subscription   | `E6DB77E5-3DF2-4CF1-B95A-636979351E5B` | `1`             |

We can also summarise the rule distribution using:

```powershell
(Get-MpPreference).AttackSurfaceReductionRules_Actions |
    Group-Object |
    Select-Object Name, Count |
    Format-Table -AutoSize
```

This provides a concise count of the configured action values.

The GUID comparison and grouped output are additional validation activities that can help confirm the intended configuration without relying solely on the total number of rules.

Neither configuration inspection nor matching rule counts independently proves that each rule has undergone functional enforcement testing.

### 10. Investigate Defender Configuration Events

Microsoft Defender records configuration changes and relevant security activity within the Windows event logs.

To inspect these events, open **Event Viewer** and navigate to:

```text
Applications and Services Logs
              ↓
Microsoft
              ↓
Windows
              ↓
Windows Defender
              ↓
Operational
```

During our implementation, we identified:

```text
Event ID: 5007
```

Event ID 5007 records changes to Microsoft Defender configuration.

Our captured event evidence included changes associated with Controlled Folder Access and an ASR rule configured in Audit mode.

![Defender Event ID 5007 confirms ASR and CFA configuration changes]({{ '/assets/images/active-directory/wf-asr-event-5007-configuration-change.png' | relative_url }})

This provides additional endpoint-side evidence that Defender processed configuration changes.

However, Event ID 5007 is not itself a threat detection.

It does not establish that an attacker attempted to exploit the endpoint or that an ASR rule blocked malicious activity.

#### Understanding Relevant Defender Event IDs

| Event ID | Meaning                                  |
| -------- | ---------------------------------------- |
| 5007     | Microsoft Defender configuration changed |
| 1121     | ASR rule blocked matching activity        |
| 1122     | ASR rule audited matching activity        |
| 1123     | Controlled Folder Access blocked activity |
| 1124     | Controlled Folder Access audited activity |

These event identifiers will help us distinguish configuration changes from security-control activity.

We will revisit this type of endpoint evidence when introducing Microsoft Defender for Endpoint and our later security operations environment.

### 11. Perform a Controlled ASR Audit Test

Our endpoint now reports the intended ASR rule distribution.

However, as with our previous security implementations, verifying the configured settings is not the same as demonstrating their behaviour.

We will perform a harmless functional test against the following Audit-mode rule:

**Block process creations originating from PsExec and WMI commands**

This provides an opportunity to observe the difference between Audit and Block without introducing malware or changing our centrally managed security settings.

#### Understand Our Test

Windows Management Instrumentation provides legitimate administrative and operating system management capabilities.

One supported capability is process creation through WMI.

Our test will request the creation of a simple Command Prompt process that displays a harmless text message.

We are not attempting credential theft, establishing persistence, or executing malicious content.

The test must be performed only on our authorised Wire Finance lab endpoint.

#### Execute the WMI Test

On Olivia's workstation, open elevated Windows PowerShell using an appropriately authorised administrative identity.

Run:

```powershell
Invoke-CimMethod -ClassName Win32_Process `
    -MethodName Create `
    -Arguments @{ CommandLine = 'cmd.exe /c echo WireFinanceASRTest' }
```

This command requests the creation of a local Windows process using the `Win32_Process` WMI class.

Our original test returned:

```text
ReturnValue : 0
ProcessId   : 1700
```

![Harmless WMI process creation test succeeded]({{ '/assets/images/active-directory/wf-asr-wmi-test-command.png' | relative_url }})

The `ReturnValue` of `0` indicates that Windows successfully processed the WMI process-creation request.

The reported `ProcessId` identifies the process created during that particular test.

A different execution may produce a different process identifier.

Because the relevant ASR rule is configured in Audit mode, its intended behaviour is to evaluate and record matching activity without enforcing the corresponding block.

However, the successful process-creation result alone does not establish that ASR recognised the behaviour.

We now need to inspect the Defender event logs.

#### Retrieve the ASR Audit Event

Run:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Windows Defender/Operational'
    Id = 1122
    StartTime = (Get-Date).AddMinutes(-10)
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, Message |
    Format-List
```

This command searches the Defender Operational event log for ASR Audit events recorded within the previous ten minutes.

Our original test produced:

```text
Event ID: 1122
```

The event included the following ASR rule identifier:

```text
D1E49AAC-8F56-4280-B9BA-993A6D77406C
```

This GUID corresponds to:

**Block process creations originating from PsExec and WMI commands**

![Defender audit Event ID 1122 for the WMI process creation test, with administrator identity redacted]({{ '/assets/images/active-directory/wf-asr-event-1122-audit-confirmed.png' | relative_url }})

The event information identified `WmiPrvSE.exe` and our harmless test command.

The administrator's identity has been redacted from the publication screenshot.

Two related Event ID 1122 records appeared in our captured output.

We should not automatically interpret multiple related events as separate attacks.

A single activity can generate more than one security event.

#### Understand the Result

Our test established the following sequence:

```text
Harmless WMI process-creation request
                  ↓
Microsoft Defender evaluates the activity
                  ↓
Matching ASR rule identified
                  ↓
Rule configured in Audit mode
                  ↓
Process creation permitted
                  ↓
Event ID 1122 recorded
```

We have now demonstrated that the configured Audit rule recognised the relevant process-creation behaviour, recorded it, and did not enforce a block.

This is functional evidence of the tested ASR rule's audit behaviour.

#### What Have We Actually Proven?

| Validation activity                             | Result                   |
| ----------------------------------------------- | ------------------------ |
| WMI process-creation request                    | Successful               |
| Relevant ASR rule identified                    | Confirmed                |
| Audit event generated                           | Confirmed                |
| Event ID                                        | 1122                     |
| Matching rule GUID                              | Confirmed                |
| Audit-mode behaviour                            | Functionally verified    |
| WMI process-creation Block mode                 | Not tested               |
| All other Audit rules                           | Not individually tested  |
| Three standard-protection Block rules           | Configured, not functionally challenged |
| Controlled Folder Access audit behaviour        | Not independently tested |
| Real attack prevention                          | Not established by this test |

Our test validates one specific ASR Audit rule.

It does not demonstrate that every configured ASR rule has been exercised, that all three enforced rules have successfully blocked matching activity, or that Controlled Folder Access has prevented unauthorised file modifications.

We will maintain this distinction when evaluating our overall security posture.

### 12. Verify ASR Policy Delivery in Microsoft Intune

Return to the Microsoft Intune admin center and navigate to:

```text
Endpoint security
       ↓
Attack surface reduction
       ↓
WF-SEC-WIN-ASR
```

Open:

**Device and user check-in status → View report**

Locate `DESKTOP-QDSCPUK` and review its reported policy status.

We should also inspect **Device assignment status**.

If the assignment report initially appears empty, select **Generate report**.

During our original implementation, the device assignment initially reported Pending.

After the device completed policy processing, the reporting state updated to Success.

Our final results were:

| Intune verification     | Observed result |
| ----------------------- | --------------- |
| Device check-in         | 1 Succeeded     |
| Device assignment       | 1 Success       |
| Errors                  | 0               |
| Conflicts               | 0               |
| Pending                 | 0               |

![ASR policy check-in report showing one successful device]({{ '/assets/images/active-directory/wf-asr-intune-policy-checkin-success.png' | relative_url }})

![ASR device assignment report with one successful pilot device and identifying IDs redacted]({{ '/assets/images/active-directory/wf-asr-intune-device-assignment-success.png' | relative_url }})

These reports confirm successful Intune policy processing for our pilot workstation.

The screenshots retain the original `WIN-SEC-WIN-ASR` policy name captured before our naming correction.

As with our previous security policies, administrative reporting should be correlated with the effective endpoint configuration and observed security-control behaviour.

Where a specific ASR rule requires investigation, review the policy's **Per setting status** rather than relying exclusively on the overall device-level result.

### 13. Validate Normal Employee Application Behaviour

Our ASR configuration should reduce security exposure without unnecessarily disrupting legitimate employee activities.

We therefore need to perform an initial compatibility assessment.

On Olivia's workstation, open the following applications:

| Application       | Validation activity                    |
| ----------------- | -------------------------------------- |
| Microsoft Word    | Open and edit a normal document        |
| Microsoft Excel   | Open and edit a normal spreadsheet     |
| Microsoft Outlook | Confirm the application opens normally |
| Microsoft Teams   | Confirm the application opens normally |

During our original pilot, these basic application checks were reported as successful.

This provides an initial indication that our current ASR configuration has not disrupted the tested productivity workflows.

However, these checks represent a basic application smoke test.

They do not establish complete compatibility with:

- Complex Excel macros.
- Office automation workflows.
- Third-party Finance applications.
- Application add-ins.
- Script-based administrative tools.
- Automated deployment and management processes.

This distinction is especially important because fifteen of our configured ASR rules remain in Audit mode.

An application working normally during the audit phase does not necessarily mean it will continue working normally when the corresponding rule moves into Block mode.

Before increasing enforcement, we must investigate audit activity generated during representative business workloads.

---

### Troubleshooting — Attack Surface Reduction Configuration and Events

Our ASR implementation introduced several important troubleshooting considerations.

We need to distinguish policy delivery problems, configuration evidence, functional rule activity, and application compatibility.

#### Problem 1 — ASR Policy Remains Pending

During our original implementation, the Intune device assignment temporarily reported Pending.

Before modifying the policy:

1. Confirm that the intended device is a member of `SG-DEVICES-WINDOWS-PILOT`.
2. Verify outbound internet connectivity through our NAT-connected virtual network adapter.
3. Inspect the device's latest Intune check-in.
4. Review the named ASR policy's device assignment report.
5. Generate the report where necessary.
6. Inspect the policy's Per setting status.
7. Recheck the effective ASR configuration using `Get-MpPreference`.

An initially pending assignment does not necessarily indicate that the policy has failed.

Do not immediately recreate the policy or manually overwrite centrally managed ASR settings simply to make the expected values appear.

Our objective is to verify Intune-managed policy delivery.

#### Problem 2 — No ASR Events Appear

During our initial event-log investigation, no ASR detection events were returned.

This was not necessarily a configuration problem.

ASR events require activity that matches the behaviour monitored by a relevant rule.

Creating an ASR policy does not automatically generate an ASR detection event.

For concise evidence collection, run:

```powershell
$events = @(Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Windows Defender/Operational'
    Id = 1121,1122,1123,1124
    StartTime = (Get-Date).AddDays(-2)
} -ErrorAction SilentlyContinue)

if ($events.Count -eq 0) {
    'No ASR or Controlled Folder Access detections recorded.'
} else {
    $events |
        Group-Object Id |
        Select-Object Name, Count |
        Format-Table -AutoSize
}
```

This query summarises selected ASR and Controlled Folder Access events recorded within the previous two days.

It does not include every possible Defender event or every specialised Controlled Folder Access event type.

Our initial query returned:

```text
No ASR or Controlled Folder Access detections recorded.
```

Following our controlled WMI process-creation test, Event ID 1122 records appeared.

This demonstrates why we need meaningful test activity when validating a security control.

A quiet event log does not independently establish that a rule is functioning correctly, nor does it establish that the rule has failed.

If the log query returns no records unexpectedly, also confirm that the event log is accessible and that the query did not suppress an access or retrieval error.

#### Problem 3 — Confusing Configuration Changes with Security Events

During ASR investigations, we may encounter different Defender event types.

| Event ID | Appropriate interpretation                                |
| -------- | --------------------------------------------------------- |
| 5007     | A configuration change occurred                           |
| 1121     | An ASR rule blocked matching activity                     |
| 1122     | An ASR rule evaluated and audited matching activity       |
| 1123     | Controlled Folder Access blocked matching activity        |
| 1124     | Controlled Folder Access evaluated and audited activity   |

Event ID 5007 alone does not establish malicious behaviour.

Similarly, an ASR audit event does not automatically indicate an attack.

Legitimate business applications can trigger security rules.

We must investigate the associated application, process chain, command line, user context, and surrounding activity before determining whether an event represents a security concern.

#### Problem 4 — An Approved Business Application Triggers ASR

If a legitimate Wire Finance application triggers an ASR rule, investigate the actual behaviour before introducing an exception.

Consider the following:

| Investigation area | What to establish                                  |
| ------------------ | -------------------------------------------------- |
| Rule identity      | Which ASR rule evaluated or blocked the activity    |
| Application        | Which approved application was involved             |
| Process chain      | Which processes participated in the activity        |
| Business purpose   | Whether the behaviour is operationally necessary    |
| Rule mode          | Whether the activity was audited or blocked         |
| Exception options  | Whether a narrowly scoped supported exception exists |

Not every rule supports the same exclusion mechanisms.

Where supported, prefer narrowly scoped and centrally approved exceptions over broad exclusions that affect multiple rules or entire application directories.

Do not disable an entire ASR policy simply because one business workflow requires investigation.

#### Problem 5 — Controlled Folder Access Generates Audit Events

If Controlled Folder Access generates audit events, investigate the application and protected location involved.

Determine whether the application has a legitimate requirement to modify those files.

We should not automatically permit every application that appears in an audit event.

An audit event is an opportunity to evaluate whether the behaviour should be permitted once enforcement is introduced.

Where an application exception becomes necessary, review and approve the requirement before modifying the Controlled Folder Access configuration.

#### Problem 6 — The Policy Name Does Not Match Our Naming Convention

Our original policy initially used:

```text
WIN-SEC-WIN-ASR
```

The approved Wire Finance name is:

```text
WF-SEC-WIN-ASR
```

To correct an existing policy, open its Properties, edit Basics, and update the name.

Record the correction in our implementation documentation.

Do not recreate a successfully deployed security policy merely to correct its display name.

#### Problem 7 — ASR Settings Conflict with Other Security Policies

As our endpoint security environment develops, additional policies may expose settings that we have already configured.

Before applying another ASR-related policy, verify the existing configuration ownership.

For example:

| Security setting         | Existing configuration owner |
| ------------------------ | ---------------------------- |
| Network Protection       | `WF-SEC-WIN-ANTIVIRUS`       |
| ASR rule configuration   | `WF-SEC-WIN-ASR`             |
| Controlled Folder Access | `WF-SEC-WIN-ASR`             |

When we introduce Windows security baselines, we must review their settings against our existing modular policies.

We should not assume that creating another policy automatically overrides an existing configuration in a predictable manner.

Where conflicting settings appear, identify the intended policy owner and resolve the overlap through a controlled configuration change.

### Our ASR Security Validation Checkpoint

We have now implemented our initial Wire Finance Attack Surface Reduction configuration and collected evidence from both Intune and the Windows endpoint.

| Validation activity                           | Recorded Wire Finance result                          |
| --------------------------------------------- | ----------------------------------------------------- |
| Policy name                                   | `WF-SEC-WIN-ASR`                                      |
| Target group                                  | `SG-DEVICES-WINDOWS-PILOT`                            |
| Target endpoint                               | `DESKTOP-QDSCPUK`                                     |
| Standard-protection rules configured in Block | 3                                                     |
| Additional rules configured in Audit          | 15                                                    |
| Server-specific webshell rule                 | Not configured                                        |
| Effective ASR rule distribution               | Verified — 18 configured rule GUIDs                   |
| Controlled Folder Access                      | Audit — verified preference                           |
| Custom protected folders                      | None configured                                       |
| Custom allowed applications                   | None configured                                       |
| ASR-only exclusions                           | None configured                                       |
| Network Protection                            | Audit — retained under antivirus policy ownership     |
| Defender configuration-change evidence        | Event ID 5007                                         |
| Harmless WMI process-creation test             | Successful                                            |
| ASR Audit event                               | Event ID 1122 confirmed                               |
| WMI process-creation rule GUID                | Matched the expected rule                             |
| Intune policy check-in                        | 1 Succeeded                                           |
| Intune device assignment                      | 1 Success                                             |
| Reported errors                               | 0                                                     |
| Reported conflicts                            | 0                                                     |
| Reported pending assignments                  | 0                                                     |
| Word, Excel, Outlook and Teams smoke tests     | Reported successful                                   |
| Policy naming correction                      | Confirmed                                             |
| Functional testing of all Block rules         | Not yet performed                                     |
| Functional testing of all Audit rules         | Not yet performed                                     |
| Controlled Folder Access functional test      | Not yet performed                                     |
| Complete business application compatibility   | Requires further evaluation                           |
| Microsoft Defender for Endpoint onboarding    | Not yet implemented                                   |
| Wider corporate deployment                    | Not yet authorised                                    |

Our initial ASR policy has been implemented and verified for the tested configuration and behaviours.

We have established three enforced standard-protection rules, fifteen additional rules in Audit mode, and Controlled Folder Access in Audit mode.

We have also demonstrated that one configured ASR Audit rule successfully recognised and recorded relevant activity.

However, this does not establish that every ASR rule has been functionally tested.

Our initial compatibility assessment also does not establish that all Wire Finance business applications will remain compatible as we increase enforcement.

### Prepare for Controlled Enforcement

Before expanding our ASR configuration across the corporate workforce, we will evaluate the evidence generated during normal pilot activity.

Our review will include:

- Office macros and document automation.
- Approved Finance applications.
- Application integrations and add-ins.
- Administrative scripts and management tools.
- Potential false-positive detections.
- Controlled Folder Access activity.
- Department-specific operational requirements.

Where the evidence supports stronger enforcement, we can move selected rules from Audit to Block through controlled policy changes.

We will document the reason for each change, verify its effect on the pilot device, and reassess legitimate application behaviour.

Where separate deployment policies become necessary, their assignments must be designed to avoid conflicting configurations of the same ASR rule.

Our objective is to develop a corporate security standard that provides meaningful protection while supporting legitimate business operations.

### Where This Takes Us

We have now introduced four complementary endpoint security controls.

| Security control             | Primary purpose                                               |
| ---------------------------- | ------------------------------------------------------------- |
| BitLocker                    | Protect organisational information stored on the endpoint     |
| Microsoft Defender Antivirus | Detect and remediate malicious content and activity            |
| Windows Defender Firewall    | Control network traffic and reduce unnecessary exposure        |
| Attack Surface Reduction     | Reduce exposure to commonly exploited application behaviours  |

These controls provide important prevention and protection capabilities on our Windows endpoint.

However, we also need centralised visibility into suspicious endpoint activity, security detections, alerts, investigations, and device-risk information.

Although we have already configured Microsoft Defender Antivirus and examined local Defender events, we have not yet onboarded our workstation to Microsoft Defender for Endpoint.

This introduces our next implementation stage.

We will establish the relationship between Microsoft Intune and Microsoft Defender for Endpoint, onboard our pilot workstation, verify its visibility within the Defender portal, and investigate the resulting endpoint security telemetry.

**Next: Microsoft Defender for Endpoint Onboarding — establishing centralised endpoint detection, investigation, and security visibility.**

---

**Microsoft references:**

- [Attack Surface Reduction rules overview](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction)
- [Attack Surface Reduction rules reference](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference)
- [Configure Attack Surface Reduction rules and exclusions](https://learn.microsoft.com/en-us/defender-endpoint/enable-attack-surface-reduction)
- [Attack Surface Reduction policy settings in Intune](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/ref-attack-surface-reduction-settings)
- [Attack Surface Reduction events in Windows Event Viewer](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-windows-events)
- [Troubleshoot Attack Surface Reduction rules](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-asr)
- [Configure Controlled Folder Access](https://learn.microsoft.com/en-us/defender-endpoint/enable-controlled-folders)
- [Monitor Controlled Folder Access activity](https://learn.microsoft.com/en-us/defender-endpoint/evaluate-controlled-folder-access)