---
layout: lesson
title: "Windows Defender Firewall — Corporate Network Protection"
series: wire-finance
parent: endpoint-security-and-compliance-implementation
order: 3
description: "Configure and verify the Wire Finance Windows Defender Firewall in Intune, including all three network profiles, traffic logging, rule-merging decisions and cloud connectivity checks."
---

We have now established two important endpoint security controls within Wire Finance.

BitLocker protects the information stored on Olivia's workstation, while Microsoft Defender Antivirus helps protect the running device against malicious files, scripts, and potentially unwanted applications.

However, our workstation also communicates with other devices and services across different networks.

What happens when an unknown device attempts to establish a connection to Olivia's workstation?

Should every incoming connection be permitted?

How can we investigate network traffic that Windows has allowed or blocked?

This introduces our next endpoint security control: **Windows Defender Firewall**.

We will establish a centrally managed firewall configuration through Microsoft Intune, verify its effective settings on our pilot endpoint, and introduce local firewall logging to support future troubleshooting and security investigations.

### 1. Understand Our Firewall Protection Model

Windows Defender Firewall controls network traffic entering and leaving the endpoint according to its applicable configuration and firewall rules.

Our initial Wire Finance firewall standard will use the following approach:

| Traffic direction | Default action |
| ----------------- | -------------- |
| Inbound           | **Block**      |
| Outbound          | **Allow**      |

Inbound traffic represents connections entering the workstation, while outbound traffic represents connections originating from it.

```text
External device or service
            │
            ↓
    Incoming connection
            │
     Windows Firewall
            │
     Applicable rules
       ┌────┴────┐
       ↓         ↓
     Allow     Block
       │
       ↓
 Olivia's workstation
```

Default inbound Block does not mean that every incoming connection will be blocked.

An applicable firewall allow rule can still permit legitimate inbound communication, provided no overriding restriction applies.

Similarly, default outbound Allow does not guarantee that every outgoing connection will succeed. Explicit firewall restrictions, network connectivity, routing, DNS, and other security controls may still affect communication.

Windows Firewall also maintains connection state, allowing appropriate response traffic associated with permitted connections.

This allows Olivia's workstation to communicate with organisational services without unnecessarily exposing it to unsolicited inbound connections.

Our initial configuration is a controlled pilot standard rather than a complete enterprise application-specific network filtering policy.

### 2. Confirm Our Pilot Deployment Scope

We will continue using the same Windows pilot device population established during our BitLocker and antivirus implementations.

| Reference                 | Wire Finance configuration      |
| ------------------------- | ------------------------------- |
| Corporate asset / VM name | `WF-LT-001`                     |
| Windows hostname          | `DESKTOP-QDSCPUK`               |
| Assigned employee         | Olivia Carter — Finance Analyst |
| Firewall policy           | `WF-SEC-WIN-FIREWALL`           |
| Security-policy target    | `SG-DEVICES-WINDOWS-PILOT`      |
| Group membership type     | Assigned                        |
| Scope tag                 | Default                         |

Before proceeding, confirm that our intended device remains a member of `SG-DEVICES-WINDOWS-PILOT` and has a healthy Intune management connection.

We will not expand our firewall policy to the wider corporate population until its configuration and operational impact have been evaluated.

### 3. Examine the Existing Firewall State

As with Microsoft Defender Antivirus, Windows Firewall is already included in the operating system.

Before introducing our centrally managed configuration, we need to establish the device's existing firewall state.

On Olivia's workstation, open **Windows PowerShell as Administrator** using an appropriately authorised administrative identity.

Run:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name, Enabled, DefaultInboundAction,
                  DefaultOutboundAction, LogBlocked, LogAllowed,
                  LogMaxSizeKilobytes |
    Format-Table -AutoSize
```

Our initial endpoint inspection produced the following results:

| Firewall property           | Domain  | Private | Public  |
| --------------------------- | ------- | ------- | ------- |
| Enabled                     | True    | True    | True    |
| Default inbound action      | Block   | Block   | Block   |
| Default outbound action     | Allow   | Allow   | Allow   |
| Log blocked packets         | False   | False   | False   |
| Log allowed connections     | False   | False   | False   |
| Maximum log size            | 4096 KB | 4096 KB | 4096 KB |

![Before-policy Domain Private and Public firewall state]({{ '/assets/images/active-directory/wf-firewall-before-policy-profiles.png' | relative_url }})

Windows Firewall was already enabled across all three network profiles.

The default inbound and outbound actions also aligned with our intended configuration.

However, logging for both blocked packets and allowed connections was disabled.

Our objective is therefore to establish central management of the firewall settings, retain our intended protection behaviour, and improve visibility into network activity.

#### Understand the Windows Network Profiles

Windows Firewall supports three network profiles.

| Network profile | Purpose                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------- |
| Domain          | Applied when Windows identifies an authenticated domain or supported domain-network environment |
| Private         | Intended for networks classified as trusted or private                                    |
| Public          | Intended for networks where greater caution is appropriate                                |

Our Wire Finance endpoint is Microsoft Entra joined rather than joined to an on-premises Active Directory domain.

Microsoft Entra Join does not automatically mean that Windows will use the Domain firewall profile.

Our standard VirtualBox networking configuration uses a single network adapter configured for **Network Address Translation (NAT)**.

| VirtualBox network setting | Wire Finance configuration |
| -------------------------- | -------------------------- |
| Network Adapter 1          | Enabled                    |
| Attached to                | NAT                        |
| Adapter type               | Intel PRO/1000 MT Desktop  |
| Cable connected            | Yes                        |
| Network Adapter 2          | Disabled                   |
| Port forwarding            | Not required for this lab  |

NAT provides the outbound connectivity required for Microsoft Entra authentication, Intune management, Microsoft Defender services, and access to Microsoft 365 applications.

To inspect the current Windows network classification, run:

```powershell
Get-NetConnectionProfile |
    Select-Object Name, InterfaceAlias, NetworkCategory, IPv4Connectivity
```

Review the active network interface, its assigned network category, and its connectivity status.

During our original firewall validation, Windows classified the active network connections as Public.

However, NAT does not automatically determine the Windows network category. We should verify the current classification on our workstation rather than assume that it will always remain Public.

Although the Public profile is particularly relevant to our lab, we will configure all three firewall profiles to maintain a consistent protection standard regardless of the network environment in which our corporate devices operate.

We will not manually change the network category simply to make our firewall deployment succeed.

#### VirtualBox NAT vs Windows Firewall

It is important to understand that VirtualBox NAT and Windows Firewall operate at different layers.

```text
External network
        │
        ↓
VirtualBox NAT
        │
        ↓
Virtual network adapter
        │
        ↓
Windows Defender Firewall
        │
        ↓
Windows applications and services
```

VirtualBox NAT provides network connectivity to the guest operating system and generally prevents unsolicited external connections from directly reaching it unless additional networking arrangements, such as port forwarding, are configured.

Windows Firewall independently evaluates the network traffic that reaches or originates from the Windows endpoint.

Therefore, an unsuccessful connection from the host computer to our virtual machine does not automatically prove that Windows Firewall blocked the connection.

The VirtualBox networking configuration may have prevented the traffic from reaching Windows in the first place.

We will account for this distinction when performing future inbound firewall validation.

We do not need to introduce port forwarding or expose additional services simply to complete this lesson.

#### Verify the Windows Firewall Service

Run:

```powershell
Get-Service -Name MpsSvc
```

Our endpoint reported that the Windows Defender Firewall service was Running.

![Firewall service running before policy assignment]({{ '/assets/images/active-directory/wf-firewall-service-running.png' | relative_url }})

This establishes that the underlying firewall service was operational before we introduced our Intune policy.

A running service, however, does not independently establish that our intended organisational firewall configuration has been applied.

### 4. Create Our Windows Firewall Policy

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) and navigate to:

```text
Endpoint security
       ↓
Firewall
       ↓
Create Policy
```

Configure the following:

| Field    | Selection        |
| -------- | ---------------- |
| Platform | Windows          |
| Profile  | Windows Firewall |

Select **Create**.

Under **Basics**, enter:

| Field       | Value                                                                 |
| ----------- | --------------------------------------------------------------------- |
| Name        | `WF-SEC-WIN-FIREWALL`                                                 |
| Description | Wire Finance corporate Windows Firewall protection — pilot deployment |

Select **Next** to proceed to Configuration settings.

We will keep this policy separate from our BitLocker, Microsoft Defender Antivirus, and upcoming Attack Surface Reduction configurations.

This maintains our modular approach to endpoint security management.

### 5. Configure Our Firewall Protection Settings

Under **Configuration settings**, enable all three network firewall profiles.

| Setting                         | Wire Finance configuration |
| ------------------------------- | -------------------------- |
| Enable Domain Network Firewall  | **True**                   |
| Enable Private Network Firewall | **True**                   |
| Enable Public Network Firewall  | **True**                   |

Each enabled profile exposes additional configuration settings.

We will apply the same initial firewall standard across Domain, Private, and Public profiles.

#### Configure the Profile Protection Settings

Apply the following values under each of the three network profiles:

| Intune configuration setting                   | Wire Finance value                         |
| ---------------------------------------------- | ------------------------------------------ |
| Enable network firewall                        | **True**                                   |
| Default Inbound Action                         | **Block**                                  |
| Default Outbound Action                        | **Allow**                                  |
| Disable Stealth Mode                           | **False**                                  |
| Shielded                                       | **False**                                  |
| Disable Unicast Responses To Multicast Broadcast | **False**                                 |
| Disable Inbound Notifications                  | **False**                                  |
| Disable Stealth Mode IPsec Secured Packet Exemption | **True**                               |
| Enable Log Dropped Packets                     | **Enable Logging Of Dropped Packets**      |
| Enable Log Success Connections                 | **Enable Logging Of Successful Connections** |
| Enable Log Ignored Rules                       | **Disable Logging Of Ignored Rules**       |
| Log Max File Size                              | **20480 KB**                               |
| Auth Apps Allow User Pref Merge                | **True**                                   |
| Global Ports Allow User Pref Merge             | **True**                                   |
| Allow Local Policy Merge                       | **True**                                   |
| Allow Local IPsec Policy Merge                 | **True**                                   |

Some of these settings use negatively worded configuration labels.

It is important to understand the behaviour we are selecting rather than assume that every security-related setting should be configured as True.

#### Default Inbound Action — Block

We want unsolicited inbound connections to be blocked unless permitted by an applicable firewall rule.

This helps reduce unnecessary exposure to services and applications running on Olivia's workstation.

We are not introducing unrestricted inbound access simply because the device is part of our corporate environment.

Where an approved application requires inbound connectivity, we will investigate its requirements and establish an appropriately scoped firewall rule.

#### Default Outbound Action — Allow

Our corporate workstation needs to communicate with Microsoft cloud services, productivity applications, and other legitimate network destinations.

For our initial pilot, we will retain the default outbound Allow configuration.

This supports normal application connectivity while we establish our endpoint security baseline.

A more restrictive outbound firewall model would require a detailed understanding of approved application and service communication requirements.

We are not introducing an application-specific outbound allow-list in this lesson.

#### Disable Stealth Mode — False

Notice that the setting is named **Disable Stealth Mode**.

Selecting False means that stealth-mode behaviour remains enabled.

Stealth mode helps reduce the network information exposed by the endpoint in response to certain unsolicited network probes.

It does not make the workstation invisible to every form of network discovery.

#### Shielded — False

The Shielded setting can introduce a more restrictive inbound traffic posture by preventing applicable inbound allow rules from permitting traffic.

We will leave this setting False.

Our intention is to block unsolicited inbound connections by default while still allowing appropriately authorised firewall exceptions to operate.

#### Multicast and Broadcast Responses

We have configured:

**Disable Unicast Responses To Multicast Broadcast = False**

This means we are not introducing the restriction that disables applicable unicast responses to multicast or broadcast traffic.

Certain legitimate network-discovery and communication mechanisms can depend on these behaviours.

We will retain this compatibility-oriented configuration during our initial pilot.

#### Inbound Notifications

We have selected:

**Disable Inbound Notifications = False**

This allows supported firewall notifications to remain available rather than deliberately suppressing them.

Receiving a firewall notification does not grant Olivia administrative authority to change our centrally managed firewall configuration.

#### IPsec-Secured Packet Exemption

We have configured:

**Disable Stealth Mode IPsec Secured Packet Exemption = True**

This disables the applicable IPsec-secured packet exemption from stealth-mode behaviour.

However, this setting does not configure an IPsec authentication or encrypted network communication architecture by itself.

We are not introducing a dedicated IPsec connection-security design during this lesson.

### 6. Configure Firewall Rule Governance

Our firewall policy contains four settings relating to locally configured rules and policy merging.

| Setting                            | Wire Finance configuration |
| ---------------------------------- | -------------------------- |
| Auth Apps Allow User Pref Merge    | True                       |
| Global Ports Allow User Pref Merge | True                       |
| Allow Local Policy Merge           | True                       |
| Allow Local IPsec Policy Merge     | True                       |

These settings influence how applicable locally defined firewall and connection-security rules interact with centrally managed configurations.

For this initial pilot, we have deliberately retained local rule merging.

#### Why Are We Allowing Local Rule Merge?

Our workstation needs to support legitimate employee applications.

Some applications may depend on firewall rules created during installation or through approved local configuration.

Immediately restricting all applicable local rule merging without first identifying those dependencies could disrupt legitimate application functionality.

Our current approach prioritises establishing the central firewall configuration while evaluating application compatibility.

However, this introduces a governance consideration.

By allowing local policy merging, eligible locally configured firewall rules may remain part of the effective firewall configuration.

Our policy is therefore not yet an exclusively centrally governed firewall rule set.

Before a wider corporate deployment, we will need to:

- Inspect existing effective firewall rules.
- Identify legitimate application and service dependencies.
- Document required firewall exceptions.
- Establish centrally managed rules where appropriate.
- Evaluate whether local policy merging should be restricted.

As an additional inspection activity, we can examine enabled effective firewall rules using:

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore |
    Where-Object Enabled -eq 'True' |
    Select-Object DisplayName, Direction, Action,
                  Profile, PolicyStoreSourceType
```

This provides a starting point for investigating the effective rule population and its reported policy sources.

We have not yet completed a comprehensive firewall-rule audit as part of this implementation.

#### Firewall Rule Merge vs Antivirus Exclusion Merge

During our Microsoft Defender Antivirus implementation, we configured:

**Disable Local Admin Merge**

In our firewall policy, we are deliberately allowing local firewall rule merging.

These decisions are not contradictory.

| Configuration                        | Current Wire Finance decision                        |
| ------------------------------------ | ---------------------------------------------------- |
| Antivirus local administrator merge  | Disabled — centrally governed configuration lists    |
| Firewall local policy merge          | Allowed — initial application compatibility assessment |

They apply to different security capabilities and address different configuration requirements.

We will review these decisions during our wider endpoint hardening activities.

### 7. Configure Firewall Logging

Enabling Windows Firewall provides network traffic protection.

However, without appropriate logging, it becomes more difficult to investigate why a connection was permitted or blocked.

Our initial endpoint inspection showed that both dropped-packet logging and successful-connection logging were disabled.

We will introduce logging across all three network profiles.

Configure the following:

| Logging setting                | Wire Finance configuration                   |
| ------------------------------ | -------------------------------------------- |
| Enable Log Dropped Packets     | Enable Logging Of Dropped Packets            |
| Enable Log Success Connections | Enable Logging Of Successful Connections     |
| Enable Log Ignored Rules       | Disable Logging Of Ignored Rules             |
| Log Max File Size              | 20480 KB                                     |

#### Establish Separate Log Files

Configure the Log File Path independently for each network profile.

| Network profile | Log File Path                                                     |
| --------------- | ----------------------------------------------------------------- |
| Domain          | `%systemroot%\system32\LogFiles\Firewall\pfirewall_Domain.log`     |
| Private         | `%systemroot%\system32\LogFiles\Firewall\pfirewall_Private.log`    |
| Public          | `%systemroot%\system32\LogFiles\Firewall\pfirewall_Public.log`     |

Each profile will use a maximum log file size of:

```text
20480 KB
```

This is approximately 20 MB per profile, compared with our previous 4096 KB limit.

| Storage configuration       | Before policy | After policy |
| --------------------------- | ------------- | ------------ |
| Maximum size per log file   | 4 MB          | 20 MB        |
| Combined three-profile limit | 12 MB        | 60 MB        |

These figures represent the combined configured file-size limits rather than actual disk consumption.

Separating the files helps us investigate network activity associated with the relevant firewall profile.

```text
Windows Firewall
       │
       ├── Domain
       │      └── pfirewall_Domain.log
       │
       ├── Private
       │      └── pfirewall_Private.log
       │
       └── Public
              └── pfirewall_Public.log
```

During our original firewall validation, the Public network profile was active, making the Public firewall log particularly relevant.

Before inspecting current traffic records, confirm the active network category using `Get-NetConnectionProfile` and examine the corresponding firewall log.

#### Logging Is Not the Same as Centralised Monitoring

These firewall logs are stored locally on the Windows endpoint.

Configuring them does not automatically send their contents to Microsoft Sentinel or establish centralised security monitoring.

We will introduce centralised telemetry collection, ingestion, retention, and security investigation capabilities during our later security operations implementation.

Successful-connection logging may also generate a considerable volume of information depending on endpoint activity.

Our maximum file size provides a local storage boundary, not a guaranteed retention period.

Before expanding this configuration, we will evaluate log volume, retention requirements, and operational impact.

#### Leave Unrelated Advanced Settings Unconfigured

Our current implementation does not introduce a dedicated IPsec authentication architecture, specialised Windows Filtering Platform auditing, or corporate TLS-based network identification.

Leave the following advanced configurations as Not configured or empty, as applicable:

- Certificate revocation list verification.
- Advanced IPsec exceptions.
- Stateful FTP changes.
- Packet queue settings.
- VM Creator Id / Target.
- Windows Filtering Platform audit categories.
- Allowed TLS Authentication Endpoints.
- Configured TLS Authentication Network Name.

These settings are not required simply because our Windows endpoint is running within VirtualBox.

Windows Filtering Platform auditing is also distinct from the text-based Windows Firewall logging we are configuring.

Enabling detailed packet-level auditing without an appropriate collection and retention strategy can introduce unnecessary event volume.

We will introduce additional auditing only where a documented monitoring requirement exists.

### 8. Assign Our Firewall Policy to the Pilot

Continue to **Scope tags** and retain:

**Default**

Under **Assignments**, configure:

| Assignment setting | Wire Finance configuration |
| ------------------ | -------------------------- |
| Included groups    | `SG-DEVICES-WINDOWS-PILOT` |
| Excluded groups    | None                       |
| Intended endpoint  | `DESKTOP-QDSCPUK`          |
| Scope tag          | Default                    |

Confirm that the correct Microsoft Entra device object remains a member of our assigned Windows pilot device group.

Select **Review + create**.

Before creating the policy, verify that:

- All three firewall profiles are enabled.
- Default inbound and outbound actions are correctly configured.
- The local rule-merging settings match our intended pilot configuration.
- Each network profile has its own log file path.
- Logging is enabled for dropped packets and successful connections.
- The policy targets only our Windows pilot population.

Select **Create**.

We have now established our intended centrally managed firewall configuration.

### 9. Verify Firewall Policy Delivery in Intune

During our controlled pilot, we can initiate a manual device synchronisation to encourage policy processing.

Navigate to:

```text
Devices
   ↓
All devices
   ↓
DESKTOP-QDSCPUK
   ↓
Sync
```

Our original synchronisation produced the following result:

![Intune sync completed for five policy operations]({{ '/assets/images/active-directory/wf-firewall-intune-sync-complete.png' | relative_url }})

The overall device synchronisation reported five successful policy operations.

However, that summary does not independently establish that our specific firewall policy has been successfully applied.

We must inspect the named policy's deployment report.

Navigate to:

```text
Endpoint security
       ↓
Firewall
       ↓
WF-SEC-WIN-FIREWALL
```

Open:

**Device and user check-in status → View report**

Where necessary, generate the Device assignment status report.

Locate `DESKTOP-QDSCPUK` and inspect its reported deployment result.

Our original policy report showed:

| Deployment result         | Observed value    |
| ------------------------- | ----------------- |
| Intended device           | `DESKTOP-QDSCPUK` |
| Successful device check-ins | 1               |
| Errors                    | 0                 |
| Conflicts                 | 0                 |
| In progress               | 0                 |

![Intune firewall policy with one successful check-in]({{ '/assets/images/active-directory/wf-firewall-policy-success.png' | relative_url }})

Intune reported successful processing of our firewall policy.

As established during our previous security implementations, this is useful administrative evidence, but we still need to investigate the effective Windows configuration.

### 10. Verify the Effective Firewall Settings

Return to Olivia's workstation and open elevated Windows PowerShell.

Run:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Format-List Name, Enabled, DefaultInboundAction,
                DefaultOutboundAction, LogBlocked, LogAllowed,
                LogMaxSizeKilobytes, LogFileName
```

We are deliberately inspecting the **ActiveStore**.

This allows us to investigate the effective firewall configuration rather than simply repeat the values entered into the Intune admin center.

Our original endpoint verification produced the following results:

| Property              | Domain          | Private          | Public          |
| --------------------- | --------------- | ---------------- | --------------- |
| Enabled               | True            | True             | True            |
| DefaultInboundAction  | Block           | Block            | Block           |
| DefaultOutboundAction | Allow           | Allow            | Allow           |
| LogBlocked            | True            | True             | True            |
| LogAllowed            | True            | True             | True            |
| LogMaxSizeKilobytes   | 20480           | 20480            | 20480           |
| LogFileName           | Domain-specific | Private-specific | Public-specific |

![PowerShell output confirming three effective firewall profiles]({{ '/assets/images/active-directory/wf-firewall-effective-profiles.png' | relative_url }})

The effective Windows configuration matches our intended profile protection and logging settings.

#### Compare the Before and After Configuration

| Configuration               | Before policy                  | After policy                    |
| --------------------------- | ------------------------------ | ------------------------------- |
| Domain firewall             | Enabled                        | Enabled                         |
| Private firewall            | Enabled                        | Enabled                         |
| Public firewall             | Enabled                        | Enabled                         |
| Default inbound action      | Block                          | Block                           |
| Default outbound action     | Allow                          | Allow                           |
| Dropped-packet logging      | Disabled                       | Enabled                         |
| Successful-connection logging | Disabled                     | Enabled                         |
| Maximum log size per profile | 4096 KB                       | 20480 KB                        |
| Log file configuration      | Existing Windows configuration | Separate profile-specific paths |

Our policy retains the intended default network protection behaviour while introducing centrally managed logging and profile settings.

However, this command does not display every advanced configuration value selected in our Intune policy.

Additional effective-setting inspection and rule-level testing would be required to independently validate all those settings.

### 11. Verify Firewall Logging and File Permissions

Our effective firewall configuration reports that logging is enabled.

We now need to establish whether Windows has actually created the intended files and recorded network activity.

#### Inspect the Firewall Log Directory

Run:

```powershell
Get-ChildItem "$env:windir\System32\LogFiles\Firewall" |
    Select-Object Name, Length, LastWriteTime
```

This command displays the available log files, their sizes, and their last modification timestamps.

Our initial inspection produced the following:

![Firewall log directory after policy deployment]({{ '/assets/images/active-directory/wf-firewall-log-files-initial.png' | relative_url }})

Windows had created the three intended profile-specific log files.

However, the Public firewall log was initially empty, while the Domain and Private logs contained only small header-sized files.

This does not independently indicate that logging has failed.

A file may be created before qualifying network traffic has been recorded.

Similarly, the presence of a log file does not prove that firewall logging is functioning.

We need to inspect actual traffic records.

#### Verify Firewall Service Permissions

Before modifying permissions or recreating the log files, inspect the existing directory access-control configuration.

Run:

```powershell
$LogPath = "$env:windir\System32\LogFiles\Firewall"

(Get-Acl -Path $LogPath).Access |
    Select-Object IdentityReference, FileSystemRights,
                  AccessControlType |
    Format-Table -AutoSize
```

Our original inspection produced the following:

![Firewall folder ACL showing mpssvc service access]({{ '/assets/images/active-directory/wf-firewall-log-permissions.png' | relative_url }})

The relevant service identity was:

```text
NT SERVICE\mpssvc
```

The directory permissions showed:

```text
FileSystemRights  : FullControl
AccessControlType : Allow
```

The directory also contained access entries for SYSTEM and Administrators.

This supports the Windows Firewall service's ability to write to its designated log directory.

We inspected the existing permissions without modifying them.

There was no requirement to grant additional access simply because the Public log was initially empty.

#### Inspect Actual Firewall Traffic Records

During our original firewall validation, the Public network profile was active.

We will therefore examine the Public firewall log to investigate the recorded network activity.

Run:

```powershell
Get-Content "$env:windir\System32\LogFiles\Firewall\pfirewall_Public.log" -Tail 25
```

The `-Tail 25` parameter displays the last 25 lines of the file.

If your current network category differs, inspect the corresponding Private or Domain log instead.

Our original investigation produced the following evidence:

![Public firewall log showing ALLOW and DROP entries]({{ '/assets/images/active-directory/wf-firewall-allow-drop-evidence.png' | relative_url }})

The log contained several types of network traffic records:

| Recorded activity | Meaning                                            |
| ----------------- | -------------------------------------------------- |
| `ALLOW TCP`       | Recorded TCP traffic permitted by the firewall      |
| `ALLOW UDP`       | Recorded UDP traffic permitted by the firewall      |
| `ALLOW ICMP`      | Recorded ICMP traffic permitted by the firewall     |
| `DROP UDP`        | Recorded UDP traffic dropped by the firewall        |

Source and destination IP addresses are masked in our publication screenshot.

The displayed records were dated 26 October 2026 and were collected during our original firewall validation.

We now have functional evidence that Windows Firewall recorded both permitted and dropped traffic.

These historical records remain useful for demonstrating firewall logging, although they do not represent a new traffic capture from our revised NAT-only networking configuration.

#### Understand the Firewall Log Entries

Firewall logs can provide useful network investigation information, including:

- Date and time.
- Recorded action.
- Network protocol.
- Source IP address.
- Destination IP address.
- Source and destination ports, where applicable.

The field header within the log identifies the available values and their ordering.

These records can help administrators investigate network communication problems and establish whether the endpoint's firewall recorded relevant traffic.

During our investigation, some dropped UDP traffic referenced destination port `1900`.

This port is commonly associated with Simple Service Discovery Protocol (SSDP).

However, a dropped network-discovery packet does not automatically establish that an attack has occurred.

Normal network activity may be blocked because it does not satisfy the applicable firewall configuration.

We should interpret network records in context rather than classify every dropped connection as malicious.

#### What Does This Evidence Establish?

Our Public firewall log confirms that actual network traffic was recorded.

However, it does not independently prove that a particular connectivity test generated any of these entries.

To attribute a firewall log entry to a specific connectivity test, we would need to correlate the relevant:

- Timestamp.
- Source and destination addresses.
- Network protocol.
- Direction and other available connection details.

Our NAT-only VirtualBox configuration also introduces an important consideration for inbound testing.

If traffic cannot reach the guest operating system because of VirtualBox NAT, Windows Firewall will not necessarily have an opportunity to evaluate or record that traffic.

We have verified actual ALLOW and DROP logging, but we are not presenting these records as evidence of a separately correlated inbound blocking test.

### 12. Confirm Microsoft Cloud Connectivity

Our firewall policy should protect the endpoint without unnecessarily preventing access to legitimate organisational services.

For Wire Finance, connectivity to Microsoft identity and device-management services is particularly important.

If Olivia's workstation cannot communicate with the required cloud services, our ability to authenticate users and manage the endpoint may be affected.

We will perform representative TCP connectivity tests.

From the enrolled Windows virtual machine, run:

```powershell
Test-NetConnection login.microsoftonline.com -Port 443

Test-NetConnection intune.microsoft.com -Port 443
```

These commands test whether Windows can establish TCP connections to the specified Microsoft endpoints on port 443.

Our original tests returned the following for both destinations:

```text
RemotePort       : 443
InterfaceAlias   : Ethernet
SourceAddress    : [private VM address redacted]
TcpTestSucceeded : True
```

![Successful TCP port 443 probes to Microsoft sign-in and Intune]({{ '/assets/images/active-directory/wf-firewall-microsoft-connectivity-pass.png' | relative_url }})

The results confirm that the tested Microsoft destinations were reachable over TCP port 443 through our NAT-connected Ethernet interface.

This provides an initial indication that our firewall configuration did not prevent these representative outbound connections.

Following any subsequent changes to our VirtualBox networking configuration, repeat these tests to confirm that the required connectivity remains available.

#### Understanding the Limits of This Test

A successful TCP connection does not independently establish that an application has completed its full communication process.

| Validation activity                   | What it establishes                                    |
| ------------------------------------- | ------------------------------------------------------ |
| `Test-NetConnection` to port 443       | TCP connectivity to the tested destination              |
| Successful organisational sign-in     | Authentication functionality for the tested identity and resource |
| Successful Intune check-in            | Communication with the device-management service       |
| Successful Microsoft 365 application use | Functionality of the tested employee application    |

Our current connectivity tests do not verify TLS negotiation, successful HTTP requests, every Microsoft 365 application workflow, or the complete list of required Intune service endpoints.

Those capabilities require their own validation activities.

Before widening the firewall policy scope, we will continue observing normal employee application behaviour and management connectivity.

---

### Troubleshooting — Windows Firewall Configuration and Logging

Our firewall implementation introduces several configuration and validation layers.

If the intended behaviour does not appear immediately, we should determine which layer requires investigation before modifying the security policy.

#### Problem 1 — The Firewall Policy Remains Pending

If Intune reports that the firewall policy is Pending, or the device does not appear in the assignment report:

1. Confirm membership in `SG-DEVICES-WINDOWS-PILOT`.
2. Verify that the intended Microsoft Entra device object is targeted.
3. Inspect the device's connectivity and latest Intune check-in.
4. Generate the relevant device assignment report where necessary.
5. Review the named firewall policy's processing status.

Do not immediately recreate the policy simply because its reporting state has not yet updated.

#### Problem 2 — Intune Reports Success but Firewall Logging Remains Disabled

Run:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
    Select-Object Name, Enabled, LogBlocked, LogAllowed,
                  LogMaxSizeKilobytes, LogFileName
```

Review the effective configuration of the relevant network profile.

Compare the result with the intended Intune configuration and inspect the policy's Per setting status.

A successful device-level report does not independently establish that every logging requirement is operational.

#### Problem 3 — The Firewall Log Exists but Is Empty

This was an observation during our original implementation.

Before assuming that logging has failed, investigate:

- Which network profile is currently active.
- Whether the correct log file is being inspected.
- Whether qualifying network traffic has occurred.
- The file's last modification timestamp.
- The effective logging configuration.

Allow normal network activity to occur and recheck the file.

An empty log file alone is not sufficient evidence of a logging failure.

#### Problem 4 — Firewall Traffic Is Not Being Recorded

If qualifying network traffic is occurring but no corresponding records appear, investigate the log file location and directory permissions.

Inspect the existing access-control configuration using:

```powershell
$LogPath = "$env:windir\System32\LogFiles\Firewall"

(Get-Acl -Path $LogPath).Access |
    Select-Object IdentityReference, FileSystemRights,
                  AccessControlType
```

Review the applicable permissions for `NT SERVICE\mpssvc`.

Also verify that the configured log path is valid and that the service has the required disk access.

Only modify permissions when a specific permission problem has been established.

Do not grant unnecessarily broad access to firewall log directories as a general troubleshooting measure.

#### Problem 5 — An Approved Application Encounters Connectivity Issues

Our initial policy retains local firewall rule merging to support application compatibility.

However, some applications may still encounter communication problems.

Investigate the application's actual requirements, including applicable network protocols, connection direction, destination, and existing firewall rules.

Where an additional firewall rule is necessary, establish an appropriately scoped and approved exception.

Do not disable Windows Firewall or open unnecessary inbound ports simply to make an application or connectivity test succeed.

#### Problem 6 — Microsoft Cloud Connectivity Fails

If our representative TCP connectivity tests return:

```text
TcpTestSucceeded : False
```

Investigate the relevant network path.

| Investigation area    | What to examine                                                              |
| --------------------- | ---------------------------------------------------------------------------- |
| DNS                   | Whether the destination name resolves correctly                               |
| Routing               | Whether the device has a usable network route                                 |
| VirtualBox networking | Whether the NAT adapter is enabled, its virtual cable is connected, and the guest has outbound connectivity |
| Proxy configuration   | Whether an applicable proxy affects connectivity                              |
| Firewall configuration | Effective rules and default traffic actions                                  |
| Destination availability | Whether the remote service is reachable                                    |

We can also inspect the current network configuration using:

```powershell
Get-NetAdapter

Get-NetIPConfiguration

Get-NetConnectionProfile
```

These commands provide information about the network adapter, IP configuration, default gateway, DNS configuration, and network classification.

A failed connectivity test does not automatically establish that Windows Firewall caused the failure.

Identify the affected communication layer before changing the endpoint security configuration.

#### Problem 7 — An Inbound Connectivity Test Fails

When using our NAT-only VirtualBox configuration, an inbound connection from the host computer or another network device may not reach the Windows guest.

This can occur independently of Windows Firewall.

Before interpreting an unsuccessful connection as a successful firewall blocking test, establish that:

- A valid network path exists between the test source and the Windows endpoint.
- The intended traffic can reach the guest operating system.
- The applicable Windows Firewall profile and rules are understood.
- The test can be correlated with relevant firewall log entries.

Without this evidence, we cannot confidently attribute the failed connection to Windows Firewall.

Do not introduce unnecessary port forwarding, change network classifications, or disable security controls simply to produce a successful test result.

A controlled inbound connectivity test can be designed separately when required.

### Our Firewall Security Validation Checkpoint

We have now implemented our centrally managed Windows Firewall policy and investigated its operational state.

| Validation activity                           | Recorded Wire Finance result                    |
| --------------------------------------------- | ----------------------------------------------- |
| Policy name                                   | `WF-SEC-WIN-FIREWALL`                           |
| Target group                                  | `SG-DEVICES-WINDOWS-PILOT`                      |
| Target device                                 | `DESKTOP-QDSCPUK`                               |
| Intune policy check-in                        | 1 Success                                       |
| Reported errors                               | 0                                               |
| Reported conflicts                            | 0                                               |
| Firewall service before deployment            | Running                                         |
| Domain firewall                               | Enabled                                         |
| Private firewall                              | Enabled                                         |
| Public firewall                               | Enabled                                         |
| Default inbound action                        | Block                                           |
| Default outbound action                       | Allow                                           |
| Dropped-packet logging                        | Enabled                                         |
| Successful-connection logging                 | Enabled                                         |
| Maximum log size                              | 20480 KB per profile                            |
| Separate firewall log files                   | Created                                         |
| Firewall service directory permissions        | Verified                                        |
| Public firewall log ALLOW records             | Confirmed during original validation            |
| Public firewall log DROP records              | Confirmed during original validation            |
| Microsoft identity endpoint TCP connectivity  | Successful during original validation           |
| Representative Intune endpoint TCP connectivity | Successful during original validation         |
| Current VirtualBox networking standard        | NAT only                                        |
| Post-network-change connectivity and profile checks | To reconfirm                               |
| Local firewall rule merging                   | Allowed by policy                               |
| Comprehensive effective firewall rule audit   | Not yet performed                               |
| Individually correlated inbound blocking test | Not established                                 |
| Complete Microsoft 365 application compatibility | Requires continued pilot observation         |
| Centralised firewall log collection           | Not yet implemented                             |
| Wider corporate deployment                    | Not yet authorised                              |

Our initial firewall policy has been successfully deployed, and the selected effective profile settings have been verified directly on Windows.

We have also confirmed that the firewall produces actual traffic records and that representative Microsoft cloud destinations were reachable during our original validation.

Our standard virtual machine networking configuration is now NAT only. The current network classification, management connectivity, and firewall logging should be rechecked following this adjustment.

The networking change does not require us to redesign our Intune firewall policy.

However, our current policy does not yet establish an exclusively centrally governed firewall rule set.

We will revisit local rule merging, approved exceptions, and application compatibility before expanding this configuration.

### Where This Takes Us

We have now introduced three complementary endpoint security controls.

| Security control             | Primary purpose                                               |
| ---------------------------- | ------------------------------------------------------------- |
| BitLocker                    | Protect organisational information stored on the endpoint     |
| Microsoft Defender Antivirus | Detect and remediate malicious content and activity            |
| Windows Defender Firewall    | Control network traffic and reduce unnecessary network exposure |

These controls provide an important foundation, but they do not address every technique that malicious software or an attacker could use.

For example, a legitimate application may be manipulated into launching an unexpected child process, executing a harmful script, or performing another activity that increases endpoint exposure.

Our next objective is to reduce the opportunities for these behaviours.

This introduces **Attack Surface Reduction (ASR)**.

During our Microsoft Defender Antivirus implementation, we already configured Network Protection in Audit mode.

We will consider that existing configuration when introducing our ASR policy, avoiding unnecessary overlap or conflicting configuration ownership.

We will begin with appropriate audit settings, evaluate the resulting behaviour, and introduce controlled enforcement where justified.

**Next: Attack Surface Reduction — audit, evaluation, and controlled enforcement.**

---

**Microsoft references:**

- [Windows Firewall overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall)
- [Firewall policy settings for endpoint security in Intune](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/ref-firewall-settings)
- [Configure Windows Firewall logging](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure-logging?tabs=intune)
- [Windows Firewall rules and policy merging](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)
- [Windows Firewall CSP reference](https://learn.microsoft.com/en-us/windows/client-management/mdm/firewall-csp)