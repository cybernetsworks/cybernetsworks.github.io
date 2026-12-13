---
layout: lesson
title: "Endpoint Security and Compliance Implementation"
chapter: 9
series: wire-finance
author: Cybernetswork
image: assets/images/active-directory/endpoint_management_in_action.png
show_on_master: true
nav_id: endpoint-security-and-compliance-implementation
children_heading: "Explore the Security and Compliance Implementation"
description: "Secure the first Wire Finance Intune-managed Windows endpoint, verify each protection, and build a tested device-compliance standard before expanding deployment."
---

Our first Wire Finance Windows endpoint is up and running.

In our previous chapter, Olivia Carter completed her first Windows Autopilot deployment, reached a usable Windows desktop, and received her intended corporate applications.

Our device is now recognised as a corporate-owned, Intune-managed Windows workstation.

**But a managed device is not automatically a secure device.**

We now need to protect the data on that workstation, reduce its exposure to threats, strengthen its administrative-access boundaries, and establish the security requirements it must satisfy.

This chapter is where we begin putting our endpoint security design into practice.

**From Managed to Protected**

Throughout this implementation, we will use three complementary capabilities:

- **Microsoft Intune** — to configure and manage endpoint security controls.
- **Microsoft Defender for Endpoint** — to provide endpoint threat detection, investigation capabilities, and device-risk signals.
- **Intune compliance policies** — to evaluate whether a device satisfies our defined security requirements.

These capabilities will eventually support our Conditional Access implementation, where device compliance can influence access to organisational resources.

```text
Windows Autopilot
Microsoft Entra Join
Microsoft Intune enrolment
             ↓
    Managed Windows device
             ↓
BitLocker · Antivirus · Firewall
ASR · Endpoint detection
Account protection and hardening
             ↓
   Security configuration validation
             ↓
    Device compliance evaluation
             ↓
 Compliant / Noncompliant
       + Remediation
             ↓
     Conditional Access
   (Later implementation)
```

Each layer serves a different purpose.

| Security Layer | Question it Answer |
|---|---|
| Endpoint security policies | How should the device be protected? |
| Microsoft Defender for Endpoint | What threats or risks are associated with the device? |
| Compliance policies | Does the device satisfy our defined requirements? |
| Conditional Access | Should the identity be permitted to access the requested resource? |

Security policies establish our intended protective configuration, while compliance policies evaluate the device against selected requirements.

Conditional Access will eventually allow us to use that evaluation when making access decisions.

However, we will not introduce our planned Conditional Access enforcement policies in this chapter.

**One Device First, Then Wider Deployment**

We will continue using Olivia's Windows 11 Pro virtual workstation as our initial security pilot.

| Reference | Wire Finance Configuration |
|---|---|
| Corporate asset / VM name | WF-LT-001 |
| Windows hostname | DESKTOP-QDSCPUK |
| Assigned employee | Olivia Carter — Finance Analyst |
| Initial security-policy target | SG-DEVICES-WINDOWS-PILOT |
| Later corporate deployment scope | SG-DEVICES-WINDOWS-CORPORATE |
| Controlled noncompliance testing | SG-DEVICES-NONCOMPLIANT-TEST |

Unlike our dynamic corporate Autopilot group, SG-DEVICES-WINDOWS-PILOT uses Assigned membership.

This allows us to deliberately select which devices receive our initial endpoint security configurations.

Before assigning our first security policy, we must confirm that our intended Windows device is a member of this group and that its Intune management connection is healthy.

We will also complete any outstanding post-deployment checks relevant to the security control being introduced.

Our objective is not to deploy every security setting across the organisation immediately.

Instead, we will follow a controlled implementation approach:

```
Configure the security control
              ↓
Assign to the pilot device group
              ↓
Verify policy delivery
              ↓
Validate the actual endpoint state
              ↓
Investigate and remediate issues
              ↓
Document the outcome
              ↓
Approve wider deployment when ready
```

This allows us to establish a validated security baseline before considering expansion to the wider corporate device population.

### Our Implementation Lessons

We will develop our Windows endpoint security environment through nine implementation lessons.

| Order | Implementation Lesson | What We Will Establish |
|---|---|---|
| 1 | BitLocker Encryption and Recovery-Key Protection | Configure drive encryption, verify protection status, and validate recovery-key escrow in Microsoft Entra ID. |
| 2 | Microsoft Defender Antivirus | Configure malware protection and validate the resulting antivirus settings on our pilot endpoint. |
| 3 | Windows Defender Firewall | Configure protection across the applicable Windows network profiles and verify the resulting firewall state. |
| 4 | Attack Surface Reduction | Introduce ASR rules using appropriate audit and enforcement settings, evaluating their impact before wider deployment. |
| 5 | Microsoft Defender for Endpoint Onboarding | Onboard our pilot endpoint to Defender and verify device visibility, sensor health, and available security telemetry. |
| 6 | Windows Security Baseline and Hardening | Evaluate security baseline settings, operating system and update requirements, and potential conflicts with existing endpoint policies. |
| 7 | Account Protection and Windows LAPS | Strengthen local administrative-access controls and establish secure local administrator password management. |
| 8 | Windows Compliance Policy and Device Risk | Create WF-COMP-WIN-CORPORATE and evaluate selected security requirements, including Defender device risk where supported |
| 9 | Compliance Testing and Validation | Validate successful compliance evaluation, introduce a controlled noncompliance scenario, and investigate remediation. |

Each lesson will introduce a specific security capability, explain our configuration decisions, and validate its behaviour.

**Why We Are Keeping Our Security Controls Modular**

Rather than placing every security configuration into one large policy, we will establish separate policies for our major endpoint security controls.

This approach will help us:

- Understand the purpose of each security configuration.
- Identify which policy is responsible for a particular setting.
- Investigate configuration failures and policy conflicts.
- Evaluate individual controls before wider deployment.
- Maintain clearer administrative and troubleshooting boundaries.

However, modular policies do not automatically prevent configuration conflicts.

When we introduce the Windows security baseline, we will review its settings against the individual policies we have already established.

Where multiple policies configure the same security setting, we will investigate their compatibility rather than assume they will work together.

We'll keep the controls modular. A single oversized baseline would make it harder to understand which setting caused a failure, especially while we're learning how Intune, Windows and Defender report different parts of the same device state.

**What Success Means**

By the end of this chapter, we want to demonstrate that our pilot endpoint:

- Receives the intended endpoint security configurations.
- Protects its operating system drive through BitLocker encryption.
- Has an appropriately managed recovery-key mechanism.
- Operates with the intended antivirus, firewall, and attack-surface reduction protections.
- Reports endpoint security information to Microsoft Defender for Endpoint.
- Has controlled local administrative access.
- Can be evaluated against our Windows compliance requirements.
- Responds predictably to a controlled noncompliance and remediation scenario.

We will verify these outcomes using administrative reports, Windows commands, endpoint inspection, and relevant security telemetry.

A successful Intune policy status alone will not be enough.

We need to establish that the intended security configuration is actually present and operating on the endpoint.

Similarly, a device reporting Compliant does not automatically mean that it is fully hardened, free from threats, or ready for unrestricted access to corporate resources.

We must understand the requirements behind that evaluation.

**Our First Security Control**

We will begin by protecting the data stored on Olivia's workstation.

If a corporate device is lost, stolen, or accessed outside its normal operating environment, organisational information stored on its drive could be exposed.

This introduces our first endpoint security configuration:

**BitLocker drive encryption.**

Before applying our BitLocker policy, we will verify the device's encryption readiness, TPM configuration, Secure Boot state, Windows Recovery Environment, and recovery-key management approach.

We will then create our first endpoint security policy:

**WF-SEC-WIN-BITLOCKER**

As with our earlier implementation, we will document the actual configuration, troubleshooting activities, and validation results rather than assume that a successfully assigned policy has achieved its intended outcome.

**Next: BitLocker Encryption and Recovery-Key Protection — protecting our first corporate Windows endpoint against unauthorised access to stored data.**