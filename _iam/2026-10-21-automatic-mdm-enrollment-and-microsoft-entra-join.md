---
layout: lesson
title: "Automatic MDM Enrollment and Microsoft Entra Join"
series: wire-finance
parent: endpoint-device-management-implementation
order: 2
description:
---

Our custom Intune administrator role and pilot assignment are now in place.

But being **allowed to manage devices** is different from having **devices enrolled to manage.**

Before we prepare our Windows Autopilot experience, we need to answer two questions:

Who should be permitted to join a Windows device to our Wire Finance tenant?

Whose Windows devices should automatically enrol into Microsoft Intune?

These may sound like the same configuration, but they serve different purposes.

### 1. Understanding the Two Separate Controls

Microsoft Entra Join establishes an organisational identity for a Windows device, while Intune enrolment establishes its management relationship with our organisation.

For our planned user-driven Autopilot deployment, these controls will work together as follows:

```text
Olivia signs in to her future corporate Windows device
                       ↓
Microsoft Entra device-join permission
Can this user join a device to our tenant?
                       ↓
Automatic Intune MDM enrollment scope
Should this user's device enroll in Intune?
                       ↓
A joined and managed device — once provisioning succeeds
```

Without automatic MDM enrolment, a device could successfully join Microsoft Entra without automatically becoming Intune-managed.

Similarly, configuring automatic enrolment does not independently grant a user permission to join devices to our tenant.

For our initial deployment, we will use the Assigned security group established during our identity implementation:

SG-PILOT-IDENTITY

This group currently contains only Olivia Carter, our designated pilot user.

By targeting this group, we can prepare and validate our intended onboarding process without extending these configurations to the entire workforce.

### 2. Configure Automatic MDM Enrollment in Intune

Open the [Microsoft Intune admin center](https://intune.microsoft.com/) navigate to:

```
Devices
   ↓
Device onboarding
   ↓
Enrollment
   ↓
Automatic enrollment
```

Depending on the portal layout, you may need to select the **Windows** tab before accessing **Automatic enrollment.**

Here, we will configure the population for which automatic Mobile Device Management (MDM) enrolment is enabled.

Use the following settings:

| Setting | Value used |
|---|---|
| MDM user scope | Some |
| Groups | `SG-PILOT-IDENTITY` |
| WIP/MAM user scope | None |
| MDM terms of use URL | Leave at the portal-provided default |
| MDM discovery URL** | Leave at the portal-provided default |
| MDM compliance URL | Leave at the portal-provided default |

To configure these settings:

1. Under **MDM user scope**, select **Some**.
2. Open the **Groups** selector 
3. Search for and select `SG-PILOT-IDENTITY` 
4. Confirm the group selection.
5. Set the **WIP/MAM user scope** at **None**.
6. Leave the existing Microsoft Intune MDM URLs unchanged.
5. Select **Save**.

Once the configuration has been saved, reopen the page and confirm that our intended settings remain in place.

**Why Are We Selecting Some?**

The MDM user scope provides three options: 
| Option | Behaviour |
|---|---|
| None | Automatic MDM enrolment is disabled for users. |
| Some | Automatic MDM enrolment is enabled for selected users or groups. |
| All | Automatic MDM enrolment is enabled for all users. |

For Wire Finance, we are selecting Some because we want to begin with a controlled deployment population.

Olivia is currently the only employee within SG-PILOT-IDENTITY.

The remaining seven employees retain their organisational identities and Microsoft 365 E5 licences, but they are outside our configured automatic MDM enrolment scope.

When we are ready to expand our deployment, we can deliberately extend the scope rather than immediately enabling automatic enrolment for the entire organisation.

**Why Are We Leaving WIP/MAM at None?**

Our immediate objective is to establish management of corporate Windows devices through Intune.

We are not introducing a separate Windows application-management or Bring Your Own Device (BYOD) protection approach during this deployment.

These requirements can be evaluated separately as our device-management model develops.

The **WIP/MAM** setting should not be interpreted as a tenant-wide configuration governing every application protection capability across all platforms.

For additional guidance, see [Microsoft Learn: Set up automatic enrollment for Windows devices](https://learn.microsoft.com/en-us/intune/device-enrollment/windows/enable-automatic-mdm).

### 3. Configure Microsoft Entra Device-Join Permissions

We have now established our automatic Intune enrolment scope.

However, Olivia also needs permission to join her future Windows device to our Microsoft Entra tenant.

Open the [Microsoft Entra admin center](https://entra.microsoft.com/) and navigate to:

```
Entra ID
   ↓
Devices
   ↓
Overview
   ↓
Device settings
```

Locate Users may join devices to Microsoft Entra ID.

Configure the following:

| Setting | Wire Finance configuration |
|---|---|
| Users may join devices to Microsoft Entra ID* | Selected |
| Selected users/groups | `SG-PILOT-IDENTITY` |

To apply the configuration:

1. Select **Selected** rather than **All**.
2. Open the user and group selection control.
3. Search for and add **SG-PILOT-IDENTITY**.
4. Confirm the selection.
5. Select **Save**.

Reopen Device settings and confirm that the intended group remains selected.

We have now configured two separate controls across two administrative platforms.

```
SG-PILOT-IDENTITY
    Olivia Carter
          │
          ├── Microsoft Entra ID
          │   Device-join permission
          │
          └── Microsoft Intune
              Automatic MDM enrolment scope
```
The Microsoft Entra configuration permits Olivia to perform the user-driven device join.

The Intune configuration places her within the automatic MDM enrolment scope.

Neither configuration has created or enrolled a device at this stage.

These settings apply to our intended user-driven deployment. Other device-join and enrolment methods may behave differently or use separate controls.

For further guidance, see: [Microsoft Learn: Manage device identities in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities).

### 4. Keep User Enrollment and Device Targeting Separate

During our identity implementation, we established several groups that will support our endpoint environment.

Although these groups will work together throughout the deployment, they serve different purposes.

| Group | Purpose |
|---|---|
| `SG-PILOT-IDENTITY` | Identifies users within our selected device-join and automatic MDM enrolment scopes |
| `SG-DEVICES-WINDOWS-PILOT` | Identifies devices deliberately included in our delegated pilot administration scope |
| `SG-DEVICES-AUTOPILOT-CORPORATE` | Identifies Autopilot-classified devices intended to receive corporate provisioning configurations |

Notice that only SG-PILOT-IDENTITY has been selected for the two configurations introduced in this lesson.

These settings evaluate the identity of the user performing the intended onboarding.

The other two groups represent device populations.

Our corporate Autopilot group will become important in the upcoming lessons when we configure the Enrolment Status Page and Windows Autopilot deployment profile.

We will assign these configurations to:

**SG-DEVICES-AUTOPILOT-CORPORATE**

However, assigning a profile to a device group does not mean that a device is already a member of that group.

We have not yet built or registered our first Windows virtual machine.

When we reach Windows Autopilot registration, we will use the CORPORATE Group Tag and validate the device's resulting dynamic group membership and profile assignment.

For now, we are preparing the configurations that our device will depend on once it exists.

### 5. Validate Our Configuration

Before moving on, we need to confirm that our saved settings reflect the intended Wire Finance deployment scope.

| Validation Check | Expected Configuration |
|---|---|
| MDM user scope | Some |
| Automatic MDM enrolment group | SG-PILOT-IDENTITY |
| WIP/MAM user scope | None |
| Microsoft Entra device-join permission | Selected |
| Selected device-join group | SG-PILOT-IDENTITY |
| Pilot group membership | Olivia Carter only |
| Windows device join | Not yet tested |
| Automatic Intune enrolment | Not yet tested |

Our earlier identity implementation established the employee accounts, group memberships, and Microsoft 365 E5 licensing required to support this deployment.

However, having these prerequisites in place does not guarantee successful device onboarding.

If our first deployment does not behave as expected, we will need to investigate areas such as:

- User group membership.
- Microsoft Intune licensing.
- Microsoft Entra device-join permissions.
- Intune enrolment restrictions.
- Applicable device limits.
- Authentication and access requirements.

These are potential troubleshooting areas, not additional configurations we are claiming to have completed here.

At this stage, our device-join and automatic enrolment configurations are prepared.

We will validate their actual behaviour when Olivia attempts to provision her corporate Windows device.

**A successfully saved enrolment configuration is not the same as a successfully enrolled device.**

### Where This Takes Us

We have now established who can participate in our initial user-driven Microsoft Entra Join and automatic Intune enrolment process.

But once Olivia begins provisioning her Windows device, how will she know whether the required configurations and applications are ready?

Should she be allowed to access the Windows desktop immediately, or should certain provisioning activities be completed first?

This is where the **Enrolment Status Page (ESP)** becomes important.

In the next lesson, we will create WF-ESP-CORPORATE, define the provisioning experience, and establish our initial application-blocking requirements.

Once Company Portal has been configured during our application deployment lesson, we will return to the ESP and finalise its blocking-app selection.

**Next: Enrolment Status Page Configuration — controlling the Windows provisioning experience for our corporate devices.**