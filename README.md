# Okta "Joiner-Mover-Leaver" Lab (IAM) – Technical Write-Up

This is a hands-on Identity and Access Management (IAM) lab implemented in Okta, demonstrating the Joiner, Mover, and Leaver (JML) identity lifecycle.

The lab simulates a small enterprise environment where employee lifecycle events are used to automatically provision users, assign access based on groups, modify access when employees change roles, and revoke access when employees leave the organization.

## Overview

This lab implements the following Identity Lifecycle scenarios:

- **Joiner:** New employee onboarding and access provisioning.
- **Mover:** Department or role change and access modification.
- **Leaver:** Employee termination and access revocation.

## Objectives

1. Configure an Okta Workforce Identity environment.
2. Create groups for each department or role.
3. Create sample applications to be used by employees.
4. Assign applications to groups based on business requirements.
5. Create users and simulate the Joiner-Mover-Leaver (JML) process.

## Setup

1. Create an Okta account using an Integrator account or Free Trial.
2. Set up the administrator account and log in.
3. Configure the required groups and applications.
4. Begin executing the JML lifecycle scenarios.

## Organization Structure

Due to the limitations of the Okta Integrator plan, this lab uses a minimal organizational structure to demonstrate identity lifecycle management.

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

![Groups](./001-groups.png)

### Applications

![Applications](./002-applications.png)

### Application-Group Assignments

#### 1. GitLab Assignment

![GitLab Application Assignment](./003-app-assign-1.png)

#### 2. HubSpot Assignment

![HubSpot Application Assignment](./004-app-assign-2.png)

#### 3. QuickSpot Assignment

![QuickSpot Application Assignment](./005-app-assign-3.png)

## Lab Execution

### 1. Joiner – Employee Onboarding

John Doe (`johndoe@example.com`) joins the company as a Marketing Specialist.

![Joiner - User Creation](./006-joiner-1.png)

John automatically gains access to the Marketing application, HubSpot, as soon as he is added to the Marketing Department group.

![Joiner - Application Access](./007-joiner-2.png)

**Expected Result:**
- The new employee is created in Okta.
- The employee is added to the appropriate department group.
- Application access is automatically provisioned based on group membership.

### 2. Mover – Employee Role Change

John Doe transitions from the Marketing Department to the Engineering Department.

He is removed from the Marketing Department group and added to the Engineering Department group.

![Mover - Group Change](./008-mover-1.png)

John Doe's access to Marketing applications is revoked automatically, and he gains access to the Engineering Department's applications.

![Mover - Application Access Change](./009-mover-2.png)

**Expected Result:**
- The employee's department group membership is updated.
- Previous application access is revoked.
- New application access is provisioned based on the updated group membership.

### 3. Leaver – Employee Offboarding

John Doe exits the organization.

![Leaver - Employee Offboarding](./010-leaver-1.png)

John Doe's Okta account is deactivated. As a result, he automatically loses access to the applications assigned through Okta.

![Leaver - Account Deactivation](./011-leaver-2.png)

**Expected Result:**
- The employee account is deactivated.
- Access to assigned applications is revoked or blocked.
- The employee can no longer authenticate through the deactivated Okta account.

## Conclusion

This lab helped me understand the Joiner-Mover-Leaver (JML) process end-to-end through a hands-on implementation in Okta.

I gained practical experience in managing the employee identity lifecycle, configuring group-based application assignments, and automating access provisioning and deprovisioning based on employee roles and lifecycle events.

This implementation demonstrates how Identity and Access Management (IAM) helps organizations enforce access control, improve security, and streamline employee onboarding, role transitions, and offboarding.
