# Okta "Joiner-Mover-Leaver" Lab (IAM) - Technical Write Up

This is a hands-on Identity and Access Management (IAM) lab implemented in Okta, demonstrating the Joiner, Mover, Leaver (JML) identity lifecycle.

The lab simulates a small enterprise environment where employee lifecycle events are used to automatically provision users, assign access based on groups, modify access when employees change roles, and revoke access when employees leave the organization.

## Overview

This lab implements the following Identity Lifecycle scenarios:

- **Joiner**:  New employee onboarding and access provisioning
- **Mover**:  Department or role change and access modification
- **Leaver**:  Employee termination and access revocation

## Objectives

1. Configure an Okta Workforce Identity environment
2. Create groups for each role
3. Create sample applications to be used by employees
4. Assign the applications to groups based on requirement
5. Create users and simulate the JML process

## Setup

1. Create Okta account (Integrator or Free trial)
2. Setup admin account login
3. Begin Objectives
 
## Organization Structure

Due to Okta's integrator plan limitations, we will be having a very minimal Organization structure.

**Departments And Applications**:
```mermaid
flowchart LR

F[Finance Department]
M[Marketing Department]
E[Engineering Department]

G[GitLab]
H[HubSpot]
Q[Financy Quickbooks]

E --> G
M --> H
F --> Q
```

### Screenshots

**Groups**:

![groups](./assets/001-groups.png)

**Applications**:

![applications](./assets/002-applications.png)

**Application-Group Assignments**:

1. GitLab assignment:

![app-assign-1](./assets/003-app-assign-1.png)

2. HubSpot assignment:

![app-assign-2](./assets/004-app-assign-2.png)

3. QuickSpot assignment:

![app-assign-3](./assets/005-app-assign-3.png)

## Lab Execution

### 1. Joiner

John Doe (johndoe@example.com) joins the company as Marketing Specialist:

![joiner-1](./assets/006-joiner-1.png)

John automatically gains access to the Marketing tool Hubspot as soon as he is put in the Marketing Group:

![joiner-2](./assets/007-joiner-2.png)

### 2. Mover

John Doe shifts to the Engineering department (He is removed from "Marketing Department" group and added to "Engineering Department" group):

![mover-1](./assets/008-mover-1.png)

John Doe's access to Marketing tools is revoked automatically and he gains access to Engineering Department's tools:

![mover-2](./assets/009-mover-2.png)

### 3. Leaver

John Doe exits the company:

![leaver-1](./assets/010-leaver-1.png)

John Doe's account has been de-activated so John Doe automatically loses access to all accounts:

![alt text](./assets/011-leaver-2.png)

## Conclusion

This lab has helped me understand the Joiner-Mover-Leaver process end-to-end in a hands-on lab environment in Okta. I learnt how to manage access and how to automatically grant and revoke access based on roles. 
