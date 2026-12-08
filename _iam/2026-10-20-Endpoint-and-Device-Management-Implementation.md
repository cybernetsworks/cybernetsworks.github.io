---
layout: lesson
title: "Endpoint and Device Management Implementation"
chapter: 8
series: wire-finance
author: Cybernetswork
image: assets/images/active-directory/endpoint_management_in_action.png
show_on_master: true
nav_id: endpoint-device-management-implementation
children_heading: "Explore the Endpoint Implementation"
description: "Prepare Microsoft Intune and Windows Autopilot first, then build, register, deploy, and validate our first Wire Finance Windows 11 endpoint."
---

Our identity foundation is in place.

We have created our first eight Wire Finance employees, established their group memberships and licensing, and reviewed the existing authentication protections that may influence their sign-in experience.

But having an organisational account does not give Olivia Carter a company workstation.

**Now we need to turn an ordinary Windows computer into a Wire Finance-managed endpoint**

Earlier, in our Device Identity and Provisioning Model, we decided how devices should be owned, classified, joined, managed, and secured.

This chapter is where we begin putting those decisions into practice.

### Prepare the Cloud, Then Build the Device

Three Microsoft services will work together throughout our endpoint implementation:

- **Microsoft Entra ID** provides the device with an organisational identity.
- **Microsoft Intune** manages the device, its configurations, policies, and applications.
- **Windows Autopilot** simplifies the process of provisioning a Windows device for organisational use.

Each service has a different responsibility, but together they will help us deliver a managed corporate working environment.

Rather than creating our virtual machine first and repeatedly stopping to configure cloud services, we will prepare the management environment before beginning our Windows device deployment.

```text
Prepare the Microsoft environment
   Intune RBAC → Entra join + MDM enrollment
   → Enrollment Status Page → Autopilot profile
   → Required applications
                    ↓
Prepare the Windows device
   Build Windows 11 VM → Register with Autopilot
                    ↓
Deploy and verify
   Olivia signs in → Provisioning → Device validation
```

By following this approach, the necessary configurations and application assignments should already be in place when we begin provisioning our first device.

We will then validate whether those configurations are successfully applied during and after deployment.

### Our First Pilot Endpoint

During our identity implementation, we selected Olivia Carter as our initial pilot user.

We will now introduce the corporate device through which she will access Wire Finance resources.

For this initial deployment, we will use a local **Oracle VirtualBox virtual machine running Windows 11 Pro**, rather than purchasing physical hardware or consuming Azure virtual machine compute resources.

Our planned corporate asset is:

| Attribute | Planned Value |
|---|---|---|
| Asset identifier | WF-LT-001 | 
| Assigned employee | Olivia Carter |
| Department | Finance |
| Business role | Finance Analyst |
| Operating system | Windows 11 Pro |
| Hosting environment | Oracle VirtualBox |
| Ownership| Corporate |
| Deployment approach | User-driven Windows Autopilot |

WF-LT-001 represents our asset identifier. We will verify the actual Windows computer name during deployment rather than assume that it automatically matches this identifier.

We will also preserve the normal Windows **Out-of-Box Experience (OOBE)**.

Instead of signing in as Olivia beforehand to complete her initial authentication requirements, we will prepare her credentials immediately before deployment and observe her first organisational sign-in during Windows setup.

This will allow us to experience the onboarding process from the employee's perspective, including any password-change requirements and authentication-method registration prompts.

### Our Implementation Journey

We will build our endpoint management environment through nine implementation lessons.

| Order | Implementation lesson | What we'll do |
|---|---|---|
| **1** | **Intune Administrative Access and RBAC** | Create our custom endpoint-administrator role and configure its intended pilot management scope. |
| **2** | **Automatic MDM Enrollment and Microsoft Entra Join** | Configure who can join devices to Microsoft Entra and automatically enrol them into Intune. |
| **3** | **Enrollment Status Page Configuration** | Define the provisioning progress experience and its completion requirements. |
| **4** | **Windows Autopilot Deployment Profile** | Establish our corporate user-driven deployment configuration. |
| **5** | **Company Portal and Microsoft 365 Apps Deployment** | Configure application assignments and finalise the required blocking application. |
| **6** | **Building Our First Windows 11 Virtual Machine** | Build our planned corporate endpoint in VirtualBox and prepare it for OOBE. |
| **7** | **Windows Autopilot Registration and Troubleshooting** | Register the VM, apply the `CORPORATE` Group Tag, and investigate any issues we encounter. |
| **8** | **First Windows Autopilot Deployment — Olivia Carter** | Prepare Olivia's temporary credentials and follow her initial sign-in, authentication setup, and corporate provisioning experience. |
| **9** | **Post-Deployment Validation** | Verify device identity, Intune management, authentication activity, and application delivery. |

Each lesson will build on the configurations established in the previous stages.

However, some configurations depend on objects that we will introduce later in the chapter.

For example, we will establish our Enrolment Status Page in Lesson 3, but finalise its Company Portal blocking-app selection in Lesson 5, once the application has been configured in Intune.

We will identify these dependencies as we progress so that we are not attempting to reference policies, applications, or devices that do not yet exist.

### What Success Means

By the end of this chapter, we want to demonstrate that our first corporate device can:

- Be recognised by Windows Autopilot.

- Join our Microsoft Entra tenant.

- Automatically enrol into Microsoft Intune.

- Receive its intended configurations and required applications.

- Provide Olivia with a usable corporate working environment.

- Be inspected and validated through the relevant administrative portals and activity logs.

We will work through the actual portal configurations, commands, screenshots, problems, and troubleshooting activities as they arise.

Our objective is not simply to reach the Windows desktop. We need to understand what has happened throughout the provisioning process and verify the resulting device state.

Throughout this implementation, we will keep one principle in view:

**Enrolled does not automatically mean secure, compliant, or trusted.**

BitLocker, Microsoft Defender for Endpoint, device compliance, and Conditional Access enforcement will require their own configurations and validation.

These are additional security milestones, not conclusions we can draw simply because Windows reaches the desktop.

### Our First Step

Before we begin enrolling or provisioning devices, we need to establish how endpoint administration will be delegated.

During our identity implementation, we created PAG-INTUNE-ENDPOINT-ADMIN as part of our privileged-access group structure.

However, creating that group did not grant any Intune administrative permissions.

We will now begin connecting that group to the administrative authorisation model within Microsoft Intune.

This brings us to our first endpoint implementation lesson.

**Next: Intune Administrative Access and RBAC — establishing controlled administrative permissions for our managed endpoint environment.**
