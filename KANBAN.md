# 🛠️ PCFix — Kanban Board

> Computer Repair and Service Management System

![Status](https://img.shields.io/badge/Status-Planning-blue)
![Epics](https://img.shields.io/badge/Epics-5-purple)
![Features](https://img.shields.io/badge/Features-11-blue)
![User Stories](https://img.shields.io/badge/User_Stories-33-orange)
![Development Progress](https://img.shields.io/badge/Development-0%25-lightgrey)

## 📋 Project Information

| Information | Details |
|---|---|
| Project Name | PCFix |
| Subject | IT317 |
| Section | BSIT3-G6 |
| Group | Group 15 |
| Current Phase | Planning and Refinement |
| Project Budget | ₱14,300 |
| Last Updated | December 9, 2026 |
| Backlog Version | V3.1 |

## 👥 Scrum Team

| Member | Role |
|---|---|
| Cabanes, Nico Angello L. | Product Owner |
| Bacus, Jamuel H. | Business Analyst |
| Cellan, Clint Breal R. | Scrum Master |

All three members also serve as Developers during implementation.

---

## 📊 Project Status

| Metric | Count |
|---|---:|
| Total Epics | 5 |
| Total Features | 11 |
| Total User Stories | 33 |
| Acceptance Criteria | 330 |
| Returned for Refinement | 15 |
| Approved for Planning | 18 |
| Ready for Development | 0 |
| In Progress | 0 |
| Review and Testing | 0 |
| Done | 0 |

**Planning Approval:** 18/33 (54.55%)

**Development Progress:** 0/33 (0%)

---

## 📌 Kanban Board

| 🟡 Refinement (15) | 🔵 Planning Approved (18) | 🟣 Ready for Development (0) | 🟠 In Progress (0) | 🔍 Review & Testing (0) | 🟢 Done (0) |
|---|---|---|---|---|---|
| **S1.1.1** Account Registration 🔴 | **S1.1.2** Password Validation 🔴 | — | — | — | — |
| **S1.1.3** Role Assignment 🔴 | **S1.2.2** Account Lockout 🔴 | | | | |
| **S1.2.1** User Login 🔴 | **S1.2.3** Activate/Deactivate Account 🔴 | | | | |
| **S1.3.2** Inactivity Warning 🔴 | **S1.3.1** User Logout 🔴 | | | | |
| **S2.1.1** View and Update Profile 🟡 | **S1.3.3** Unsaved Changes Warning 🔴 | | | | |
| **S2.2.1** Manager Dashboard 🟡 | **S2.1.2** Change Password 🟡 | | | | |
| **S3.1.1** Manage Customer Records 🔴 | **S2.1.3** View User Account List 🟡 | | | | |
| **S3.2.1** Register Customer Device 🔴 | **S2.2.2** Technician Dashboard 🟡 | | | | |
| **S4.1.1** Create Repair Ticket 🔴 | **S2.2.3** Technician Workload 🟡 | | | | |
| **S4.1.2** Assign Technician 🔴 | **S3.1.2** Prevent Duplicate Customers 🔴 | | | | |
| **S4.2.1** Update Repair Status 🔴 | **S3.1.3** Deactivate Customer 🔴 | | | | |
| **S4.2.3** Estimated Repair Cost 🔴 | **S3.2.2** Update Device Details 🔴 | | | | |
| **S5.2.1** Search Records 🟡 | **S3.2.3** Prevent Duplicate Serial Numbers 🔴 | | | | |
| **S5.2.2** Filter Records 🟡 | **S4.1.3** Edit Open Repair Ticket 🔴 | | | | |
| **S5.2.3** Generate Service Report 🟡 | **S4.2.2** Add Diagnostic Notes 🔴 | | | | |
| | **S5.1.1** Device Repair History 🔴 | | | | |
| | **S5.1.2** View Past Repair Ticket 🔴 | | | | |
| | **S5.1.3** Customer Repair History 🔴 | | | | |

### Priority Legend

- 🔴 High Priority
- 🟡 Medium Priority
- 🟢 Low Priority

Priority is inherited from the parent feature in the Product Backlog.

---

## 🔄 Kanban Workflow

```mermaid
flowchart TD
    A["Product Backlog"] --> B["Refinement"]
    B --> C["Planning Approved"]
    C --> D{"Development DoR Passed?"}
    D -->|No| B
    D -->|Yes| E["Ready for Development"]
    E --> F["In Progress"]
    F --> G["Review and Testing"]
    G --> H{"Development DoD Passed?"}
    H -->|No| F
    H -->|Yes| I["Done"]

    style B fill:#9e6800,color:#fff
    style C fill:#0969da,color:#fff
    style E fill:#8250df,color:#fff
    style F fill:#bc4c00,color:#fff
    style G fill:#bf3989,color:#fff
    style I fill:#1a7f37,color:#fff
```

### Column Descriptions

| Column | Description |
|---|---|
| Refinement | Stories returned for clarification or rework. |
| Planning Approved | Stories approved for planning but not yet development-ready. |
| Ready for Development | Stories that satisfy all applicable Development DoR criteria. |
| In Progress | Stories currently being implemented. |
| Review & Testing | Stories undergoing code review, testing, and acceptance. |
| Done | Stories that satisfy all applicable Development DoD and acceptance criteria. |

---

## 📚 Product Backlog — Epic and Feature Mapping

| Epic | Feature ID | Feature | Priority | Dependencies | Proposed Sprint |
|---|---|---|---|---|---|
| E1 — Authentication Management | F1.1 | User Registration | 🔴 High | None | 2 |
| E1 — Authentication Management | F1.2 | Login | 🔴 High | F1.1 | 2 |
| E1 — Authentication Management | F1.3 | Logout | 🔴 High | F1.2 | 2 |
| E2 — User & Profile Management | F2.1 | User Profile | 🟡 Medium | F1.2 | 2 |
| E2 — User & Profile Management | F2.2 | Dashboard | 🟡 Medium | F1.2, F4.1, F4.2 | 5 |
| E3 — Customer & Device Management | F3.1 | Customer Management | 🔴 High | F1.2 | 3 |
| E3 — Customer & Device Management | F3.2 | Device Management | 🔴 High | F3.1 | 3 |
| E4 — Repair Ticket Management | F4.1 | Repair Ticket Creation | 🔴 High | F3.1, F3.2 | 4 |
| E4 — Repair Ticket Management | F4.2 | Repair Status Tracking | 🔴 High | F4.1 | 4–5 |
| E5 — Service History & Reporting | F5.1 | Service History | 🔴 High | F3.2, F4.1, F4.2 | 5 |
| E5 — Service History & Reporting | F5.2 | Search & Reporting | 🟡 Medium | F3.1, F3.2, F4.1, F4.2 | 5 |

> Target sprints are proposals and do not represent actual sprint commitments.
> Dependencies are subject to refinement.
> The F2.1 account list also supports F1.1/F1.2 administration.

---

## ✅ Definition of Ready (DoR)

<details>
<summary><b>Planning Definition of Ready</b></summary>

- [ ] PDoR-01 — Clear requirements and scope
- [ ] PDoR-02 — Documented backlog item
- [ ] PDoR-03 — Initial acceptance criteria
- [ ] PDoR-04 — Initial INVEST review
- [ ] PDoR-05 — Identified priority
- [ ] PDoR-06 — Dependencies, constraints, and information
- [ ] PDoR-07 — Team review

</details>

<details>
<summary><b>Development Definition of Ready</b></summary>

- [ ] DDoR-01 — Approved and defined requirement
- [ ] DDoR-02 — Complete acceptance criteria
- [ ] DDoR-03 — Passes all six INVEST criteria
- [ ] DDoR-04 — Estimated work and capacity
- [ ] DDoR-05 — Design and technical information available
- [ ] DDoR-06 — Dependencies and resources ready
- [ ] DDoR-07 — Sprint Planning readiness check

A story cannot enter Ready for Development until
all applicable Development DoR requirements are met.

</details>

---

## 🏁 Definition of Done (DoD)

<details>
<summary><b>Planning Definition of Done</b></summary>

- [ ] PDoD-01 — Requirements documented
- [ ] PDoD-02 — Backlog organized and reviewed
- [ ] PDoD-03 — User stories and criteria defined
- [ ] PDoD-04 — Priorities and dependencies identified
- [ ] PDoD-05 — Planning documentation consistent
- [ ] PDoD-06 — Ambiguities and review findings addressed
- [ ] PDoD-07 — Team review and agreement completed
- [ ] PDoD-08 — Final planning output recorded

</details>

<details>
<summary><b>Development Definition of Done</b></summary>

- [ ] DDoD-01 — All acceptance criteria passed
- [ ] DDoD-02 — Implementation completed and integrated
- [ ] DDoD-03 — Peer code review completed
- [ ] DDoD-04 — Functional and browser testing completed
- [ ] DDoD-05 — Access control and data protection verified
- [ ] DDoD-06 — Required defects resolved and retested
- [ ] DDoD-07 — Test deployment completed
- [ ] DDoD-08 — Documentation and PO acceptance completed

All applicable DoD criteria and agreed acceptance
criteria must pass before a story is marked Done.

</details>

> These checklists are reusable templates for individual
> items and are not a record of completed criteria.

---

## 🚧 Open Business Rules

| Rule ID | Description | Status | Responsible Role |
|---|---|---|---|
| OR-01 | Password requirements | Proposed | PO |
| OR-02 | Account lockout policy | Proposed | PO |
| OR-03 | Session inactivity timeout | Open | PO |
| OR-04 | User roles and account activation | Proposed | PO |
| OR-05 | Duplicate customer detection | Proposed | PO |
| OR-06 | Duplicate device serial detection | Proposed | PO |
| OR-07 | Repair ticket editing restrictions | Proposed | PO |
| OR-08 | Customer deactivation restrictions | Proposed | PO |
| OR-09 | Role permission matrix | Open | PO / BA |
| OR-10 | Dashboard, search, filters, and report rules | Open | PO |

---

## 🔧 Repair Status Workflow

```mermaid
flowchart LR
    A[Pending] --> B[Diagnosing]
    B --> C[Repairing]
    C --> D[Testing]
    D --> E[Completed]
```

The repair status workflow is separate from
the software development Kanban workflow.
The diagram illustrates the listed statuses;
detailed transition rules require confirmation.

---

## 📏 Proposed Kanban Working Rules

- Maximum of 3 stories in progress at a time.
- Maximum of 2 stories in review and testing at a time.
- Prioritize high-value stories while respecting dependencies.
- Record blockers and unresolved business rules.
- Assign an owner before implementation begins.
- Link pull requests and test evidence to user stories.
- Use mock data only during development and testing.
- Move stories to Done only after meeting the Development DoD.
- Update this board whenever a story changes status.
- Return unfinished stories to the Product Backlog.

WIP limits are proposed and subject to team agreement.

---

## 📝 Change Log

| Date | Changes |
|---|---|
| December 9, 2026 | Initial Kanban board based on Product Backlog V3.1. |

---

<p align="center">
    <b>PCFix — Computer Repair and Service Management System</b>
</p>

<p align="center">
    IT317 · BSIT3-G6 · Group 15
</p>
