---
layout: lesson
title: "Building Our First Windows 11 Virtual Machine"
series: wire-finance
parent: endpoint-device-management-implementation
order: 6
description:
---

Our cloud-side preparation is complete.

We have configured our enrolment settings, Enrolment Status Page, Windows Autopilot deployment profile, and required application assignments.

Now it is time to give those configurations a device to work with.

We will use Oracle VirtualBox to build our first Windows 11 Pro workstation locally, representing corporate asset WF-LT-001, intended for Olivia Carter.

**Our objective in this lesson is to install Windows 11 manually and preserve the initial Windows Out-of-Box Experience (OOBE) for corporate provisioning.**

### 1. Prepare VirtualBox and the Windows 11 ISO

Before creating our virtual machine, ensure that we have:

- A compatible host computer with sufficient processor, memory, and storage resources.
- Oracle VirtualBox installed.
- A Windows 11 x64 installation image.
- Internet connectivity.
- Appropriate Windows licensing.

Download the required software from the official sources:

- [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads) for the computer hosting the VM.
- [Microsoft Windows 11](https://www.microsoft.com/en-gb/software-download/windows11) for the Windows 11 x64 ISO.

On the Microsoft download page:

1. Locate Download Windows 11 Disk Image (ISO) for x64 devices.
2. Select the available Windows 11 ISO.
3. Confirm the selection.
4. Select your preferred product language. For our deployment, we will use English (United States).
5. Select 64-bit Download.
6. Save the ISO somewhere accessible on your host computer.

For reference, the installation media used in our original Wire Finance lab was:

```
Windows11_Client_x64_en-us_26300_9457.iso
```

The ISO was approximately 8.43 GB.

Your filename and Windows build may differ as Microsoft releases newer installation images. Use an appropriately licensed and supported Windows 11 image.

### 2. Create Our Virtual Machine

Open **Oracle VirtualBox Manager** and select **New.**

Configure the initial virtual machine settings:

| Option | Selection |
|---|---|
| Name | `WF-LT-001` |
| Operating system | Microsoft Windows |
| Version | Windows 11 (64-bit) |
| ISO image | The Windows 11 x64 ISO |
| Unattended installation | Skipped |

Remember that WF-LT-001 is our asset identifier and VirtualBox machine name. We will verify the actual Windows hostname after deployment.

**Why Are We Skipping Unattended Installation?**

VirtualBox can automate Windows installation, including user account creation and other configuration activities.

Although convenient for ordinary testing, this would interfere with the onboarding experience we intend to observe.

We want Olivia's first organisational sign-in to occur during Windows Autopilot provisioning, not through an account configuration completed automatically by VirtualBox.

Depending on the VirtualBox version, the option may appear as **Skip Unattended Installation or Install OS Using Unattended Installation.**

Ensure that unattended installation is disabled before proceeding.

### 3. Configure the Virtual Hardware

Use the following configuration as our Wire Finance lab reference:

| VirtualBox setting | Value used |
|---|---|
| Base memory | 6,725 MB |
| Processors | 3 |
| Boot order | Floppy, Optical, Hard Disk |
| TPM type | v2.0 |
| EFI | Enabled |
| Secure Boot | Enabled |
| Acceleration | Nested Pagging, Hyper-V Paravirtualization |
| Graphics controller | VBoxSVGA |
| Video memory | 128 MB |
| Virtual hard disk | WF-LT-001.vdi |
| Virtual disk capacity | 80 GB |
| Storage controller | SATA |
| SATA Port 0 | Virtual hard disk |
| SATA Port 1 | Windows 11 ISO |
| Network Adapter 1 | Intel PRO/1000 MT Desktop - NAT |
| USB controller | xHCI |
| Shared folders | None |

We need outbound connectivity for script installation, Autopilot registration, organisational authentication, Windows provisioning, and Intune enrolment.

We will test connectivity during our registration walkthrough.

Understanding TPM and Autopilot Deployment Modes

We have configured a virtual TPM 2.0 and enabled EFI and Secure Boot to support our Windows 11 environment.

However, Windows 11 hardware requirements and Windows Autopilot deployment-mode requirements are separate considerations.

| Autopilot Deployment Mode | Suitable for our VM |
|---|---|
| User-driven | Yes |
| Self-deploying | No |
| Pre-provisioned deployment | No |

Self-deploying and pre-provisioned Autopilot deployments require supported physical-device TPM attestation and are not supported on virtual machines, even when a virtual TPM is present.

Our user-driven deployment does not require that Autopilot TPM attestation process, making it suitable for this lab.

This reinforces the deployment-mode decision we made when configuring WF_AP_CORPORATE_USER_DRIVEN.

**Keep the Virtual Hardware Stable**

During the next lesson, we will capture hardware-related identification information from this virtual machine and register it with Windows Autopilot.

Avoid unnecessary changes to the virtual hardware after registration, particularly changes that could affect the device's hardware identity.

This will help us maintain a consistent test endpoint throughout our deployment.

### 4. Install Windows 11 Pro Manually

With our virtual hardware configured and the installation ISO mounted, select:

**WF-LT-001 → Start**

The virtual machine should boot from the Windows installation image and display Windows Setup.

![Windows 11 setup language selection inside the WF-LT-001 VM]({{ '/assets/images/active-directory/wf-lt-001-windows-setup-language.png' | relative_url }})

For our installation, we will use:

| Installation Setting | Value |
|---|---|
| Language to install | English (United States) |
| Time and current format | English (United States) |

These operating system preferences are separate from the United Kingdom identity attributes and usage locations configured for our workforce in Microsoft Entra ID.

Proceed through Windows Setup:

Confirm the installation language, regional format, and keyboard preferences.

Select Install Windows 11 or Install now, depending on the installer version.

Supply an appropriate product key if prompted. If the installer offers I don't have a product key, installation can continue, but valid Windows licensing and activation requirements still apply.

Select Windows 11 Pro, not Windows 11 Home. If the installation media or product key automatically determines the edition, ensure that it is Pro.

Review and accept the applicable licence terms.

Select the clean or custom installation option where presented.

Select the unallocated 80 GB virtual disk and allow Windows Setup to create the required partitions.

Allow Windows to install and restart as necessary.

The exact wording and order of the installation screens may vary depending on the Windows version.

Our objective is to install Windows 11 Pro without completing the employee account setup.

We will also defer installing VirtualBox Guest Additions until after successful enrolment. They are not necessary for our initial Windows installation or Autopilot registration.

### 5. Stop at the Windows Out-of-Box Experience

Once Windows installation is complete, the virtual machine should reach its initial setup experience, known as the Out-of-Box Experience (OOBE).

For our deployment, stop at the first country or region selection screen.

![First Windows OOBE region screen in WF-LT-001]({{ '/assets/images/active-directory/wf-lt-001-oobe-region.png' | relative_url }})

Do not continue through the normal Windows account setup.

We will not:

- Create a local user account.
- Sign in with a personal Microsoft account.
- Sign in using Olivia's organisational credentials.
- Complete the remaining Windows setup process.

Although our Microsoft environment is prepared, this virtual machine has not yet been registered with Windows Autopilot.

We need to establish its corporate registration and confirm that the appropriate deployment profile has been assigned before proceeding with Olivia's onboarding.

Preserving OOBE will allow us to observe her actual first organisational sign-in, password-change requirements, Microsoft Authenticator registration, and subsequent corporate provisioning experience.

Our deployment journey now looks like this:

```text
Microsoft environment prepared
                ↓
WF-LT-001 created in VirtualBox
                ↓
Windows 11 Pro installed
                ↓
Initial OOBE region screen
             STOP HERE
                ↓
Autopilot registration — Lesson 7
                ↓
Corporate profile assignment validation
                ↓
Olivia's first sign-in — Lesson 8
```

### 6. Our VM-Build Checkpoint

Before moving forward, confirm that our virtual workstation has reached the intended preparation state.

| Validation Check | Expected State |
|---|---|
| Virtual machine | WF-LT-001 |
| Operating system | Windows 11 Pro |
| Virtual hardware | Configured |
| TPM 2.0, EFI and Secure Boot | Enabled |
| Unattended installation | Skipped |
| Windows installation | Completed |
| Initial OOBE region screen | Reached |
| VirtualBox Guest Additions | Deferred |
| Windows Autopilot registration | Not yet performed |
| Microsoft Entra join | Not yet performed |
|Intune enrollment | Not yet performed |
| Olivia's organisation sign-in | Not yet performed |

We now have our first Windows workstation prepared for corporate provisioning.

However, installing Windows does not register the device with Autopilot, establish its organisational identity, or bring it under Intune management.

Those are our next implementation milestones.

**Where This Takes Us**

In the next lesson, we will use Shift + F10 from the Windows OOBE environment to open a command shell and begin preparing the device for Windows Autopilot registration.

We will capture its hardware identity, work through any registration and authentication issues, and apply our CORPORATE Group Tag.

Before proceeding with Olivia's first sign-in, we will verify:

- Windows Autopilot registration.
- Membership in SG-DEVICES-AUTOPILOT-CORPORATE.
- Assignment of WF_AP_CORPORATE_USER_DRIVEN.

**Next: Windows Autopilot Registration and Troubleshooting — connecting our first Windows workstation to the Wire Finance provisioning environment.**

---

**Microsoft and Oracle references:** 
- [Oracle VirtualBox: Create a VM and skip unattended installation](https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/Introduction.html) · 
- [Windows Autopilot scenarios on virtual machines](https://learn.microsoft.com/en-us/windows/deployment/windows-autopilot/demonstrate-deployment-on-vm) · 
- [Using Windows virtual machines with Microsoft Intune](https://learn.microsoft.com/en-us/intune/solutions/windows-virtual-machines)
- [Windows Autopilot user-driven mode](https://learn.microsoft.com/en-us/autopilot/user-driven)