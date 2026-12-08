---
layout: lesson
title: "Entra ID Implementation"
chapter: 7
series: wire-finance
author: Cybernetswork
image: assets/images/active-directory/entra.png
show_on_master: true
nav_id: entra-id-implementation
children_heading: "Explore the Entra ID Implementation"
description: "The identity design is complete. Now we turn those decisions into a working Microsoft Entra ID environment for Wire Finance."
---

Up to this point, Wire Finance has mostly existed as a **design.**

We have defined our organisation, established identity types and naming conventions, and designed how access should be organised.

We have separated standard, privileged, and emergency access.

We have also established how identities should be managed when employees join, change responsibilities, and eventually leave.

So far, we have been making decisions about how our identity environment should operate. We have not yet translated those decisions into actual configurations.

Now comes the part where those decisions have to survive contact with a real environment.

**It is time to build.**

### From Design to Implementation

A good identity design tells us what the environment **should** look like.

Implementation allows us to put that design into practice, while validation helps us determine whether it works as intended.

We will now begin translating our Wire Finance IAM model into Microsoft Entra ID.

Throughout this phase, the decisions we made earlier will gradually become real objects, configurations, and security controls.

**Our implementation will follow this progression:**

```text
Identity Design
       ↓
Environment Setup
       ↓
Tenant Review
       ↓
Group Creation
       ↓
Workforce Identities
       ↓
Administrative Access
       ↓
Authentication and Access Controls
       ↓
Validation, Logging and Monitoring
```

The goal is not simply to click through a portal until accounts and groups appear.

Every implementation decision should trace back to something we have already designed.

When we create a user, we should understand what type of identity it represents.

When we create a group, we should understand what business purpose it serves.

When we assign an administrative role, we should understand why that level of access is required.

And when we configure an authentication control, we should understand what risk it is intended to reduce.

That connection between **design and implementation** is what turns a collection of lab exercises into something much closer to a real organisational deployment.

### Building the Wire Finance Identity Foundation

We will build our Microsoft Entra ID environment in stages.

We will begin by preparing our Microsoft environment and reviewing its starting configuration.

Once that foundation is established, we will create our group structure before introducing workforce identities. We will then move towards administrative permissions, authentication, and the access controls needed to support our identity model.

Each stage will build on the one before it, allowing us to understand not only what we are configuring but also how it fits into the wider environment.

Throughout the implementation, we will keep asking the same question:

**Does what we are building still match the design?**

That matters because implementation has a habit of introducing shortcuts.

- A temporary permission becomes permanent.

- A test account gets forgotten.

- An administrator receives more access than originally intended.

- A naming convention gets ignored because creating one object manually seems harmless.

These small decisions are exactly how well-designed environments become difficult to manage and secure.

As we build Wire Finance, we will take a more deliberate approach. We will validate our configurations at appropriate stages, investigate unexpected behaviour, and document what we learn along the way.

We should not assume that a configuration works simply because the portal allows us to save it.

**A configured control is not necessarily a validated control.**

### The First Step

Before we begin creating users, groups, assigning roles, or configuring authentication policies, we need a suitable environment in which to implement our identity design.

This means preparing our Microsoft Entra ID environment, understanding its starting configuration, and establishing the foundation on which our subsequent implementations will depend.

Our first implementation question is therefore not:

**Who should we create first?**

It is:

**What does our Wire Finance environment need before we start building within it?**

In the next stage, we will prepare our Microsoft environment and begin establishing that foundation.