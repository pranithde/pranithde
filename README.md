# Okta Joiner-Mover-Leaver (JML) Lab — IAM

A hands-on Identity and Access Management lab implemented in Okta, demonstrating the Joiner, Mover, and Leaver identity lifecycle.

The lab simulates a small enterprise environment in which employee lifecycle events are used to provision users, assign access through groups, modify access when employees change roles, and revoke access when employees leave the organization.

## Overview

This lab demonstrates three identity lifecycle scenarios:

- **Joiner:** New employee onboarding and access provisioning.
- **Mover:** Department or role change and corresponding access modification.
- **Leaver:** Employee termination and access revocation.

## Objectives

1. Configure an Okta Workforce Identity environment.
2. Create groups for each role or department.
3. Create sample applications for employees.
4. Assign applications to groups according to access requirements.
5. Create users and simulate the JML process.

## Setup

1. Create an Okta account using an available Integrator or trial environment.
2. Sign in with the administrator account.
3. Create the department groups and sample applications.
4. Assign each application to its intended group.
5. Create a test user and execute the Joiner, Mover, and Leaver scenarios.

## Organization structure

The lab uses a deliberately small organization structure to fit the capabilities of the Okta environment used.

### Departments and application mapping

| Department | Application |
|---|---|
| Finance | QuickBooks |
| Marketing | HubSpot |
| Engineering | GitLab |

```mermaid
flowchart LR
    F[Finance Department] --> Q[QuickBooks]
    M[Marketing Department] --> H[HubSpot]
    E[Engineering Department] --> G[GitLab]
```

### Configuration evidence

Add the original screenshots to the `assets/` folder using the exact filenames below. The screenshot slots in the project page will display them automatically once the files are present.

| Evidence | Screenshot |
|---|---|
| Department groups | `001-groups.png` |
| Applications | `002-applications.png` |
| GitLab group assignment | `003-app-assign-1.png` |
| HubSpot group assignment | `004-app-assign-2.png` |
| QuickBooks group assignment | `005-app-assign-3.png` |

## Lab execution

### 1. Joiner — New employee onboarding

John Doe (`johndoe@example.com`) joins the company as a Marketing Specialist.

**Execution:** Create the user in Okta and add the user to the Marketing Department group.

**Expected result:** Membership in the Marketing group grants access to the HubSpot application through the group assignment.

Evidence:
- `006-joiner-1.png` — user onboarding / group membership.
- `007-joiner-2.png` — application access after group assignment.

### 2. Mover — Department change

John Doe moves from Marketing to Engineering.

**Execution:** Remove John Doe from the Marketing Department group and add the user to the Engineering Department group.

**Expected result:** The Marketing application assignment is removed and the Engineering application assignment is granted through the respective group memberships.

Evidence:
- `008-mover-1.png` — group membership change.
- `009-mover-2.png` — resulting application access change.

### 3. Leaver — Employee termination

John Doe leaves the company.

**Execution:** Deactivate the user's Okta account.

**Expected result:** The deactivated account can no longer sign in to Okta, and access to assigned applications is revoked in accordance with the application's deprovisioning behavior.

Evidence:
- `010-leaver-1.png` — user deactivation.
- `011-leaver-2.png` — deactivated user / access status.

## Validation summary

| Lifecycle event | Action performed | Access outcome demonstrated |
|---|---|---|
| Joiner | Add user to Marketing group | HubSpot access is granted through group assignment |
| Mover | Remove Marketing membership; add Engineering membership | Marketing access is removed and GitLab access is granted through group assignment |
| Leaver | Deactivate the Okta user | User sign-in is disabled and assigned access is revoked according to app behavior |

## Conclusion

This lab provided hands-on practice with the Joiner-Mover-Leaver process in Okta. It demonstrates how group-based application assignments can support consistent access provisioning, access changes during internal transfers, and access revocation when an employee leaves.

> **Lab scope:** This is a demonstration using Okta groups and application assignments. It does not claim integration with an HR source system or automated downstream deprovisioning beyond the behavior verified in the lab.
