# Okta "Joiner-Mover-Leaver" Lab (IAM) – Technical Write-Up

This is a hands-on Identity and Access Management (IAM) lab implemented in Okta, demonstrating the Joiner, Mover, and Leaver (JML) identity lifecycle.

The lab simulates a small enterprise environment where employee lifecycle events are used to provision users, assign access based on groups, modify access when employees change roles, and revoke access when employees leave the organization.

## Overview

This lab implements the following Identity Lifecycle scenarios:

- **Joiner:** New employee onboarding and access provisioning.
- **Mover:** Department or role change and access modification.
- **Leaver:** Employee termination and access revocation.

## Objectives

1. Configure an Okta Workforce Identity environment.
2. Create groups for each role.
3. Create sample applications to be used by employees.
4. Assign applications to groups based on business requirements.
5. Create users and simulate the JML process.

## Setup

1. Create an Okta account (Integrator or Free Trial).
2. Set up the administrator account and log in.
3. Configure the required groups and applications.
4. Begin executing the JML scenarios.

## Organization Structure

Due to Okta Integrator plan limitations, this lab uses a minimal organizational structure.

### Departments and Applications

```mermaid
flowchart LR
F[Finance Department]
M[Marketing Department]
E[Engineering Department]

G[GitLab]
H[HubSpot]
Q[QuickBooks]

E --> G
M --> H
F --> Q
```

## Screenshots

### Groups

![Groups](./assets/001-groups.png)

### Applications

![Applications](./assets/002-applications.png)

### Application-Group Assignments

#### 1. GitLab Assignment

![GitLab Assignment](./assets/003-app-assign-1.png)

#### 2. HubSpot Assignment

![HubSpot Assignment](./assets/004-app-assign-2.png)

#### 3. QuickSpot Assignment

![QuickSpot Assignment](./assets/005-app-assign-3.png)

## Lab Execution

### 1. Joiner – Employee Onboarding

John Doe (`johndoe@example.com`) joins the company as a Marketing Specialist.

![Joiner - User Creation](./assets/006-joiner-1.png)

John automatically gains access to the Marketing application, HubSpot, after being added to the Marketing Department group.

![Joiner - Application Access](./assets/007-joiner-2.png)

**Expected Result:**
- The new employee is created in Okta.
- The employee is added to the appropriate department group.
- Application access is provisioned based on group membership.

### 2. Mover – Employee Role Change

John Doe transitions from the Marketing Department to the Engineering Department. He is removed from the Marketing Department group and added to the Engineering Department group.

![Mover - Group Change](./assets/008-mover-1.png)

John Doe's access to Marketing tools is revoked, and he gains access to the Engineering Department's applications.

![Mover - Application Access Change](./assets/009-mover-2.png)

**Expected Result:**
- The employee's group membership is updated.
- Previous application access is revoked.
- New application access is provisioned based on the updated group membership.

### 3. Leaver – Employee Offboarding

John Doe exits the organization.

![Leaver - Employee Offboarding](./assets/010-leaver-1.png)

John Doe's Okta account is deactivated, resulting in the loss of access to applications assigned through Okta.

![Leaver - Account Deactivation](./assets
