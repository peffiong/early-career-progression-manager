# Early Career Progression Manager

A Microsoft Power Platform proof of concept that replaces a spreadsheet-heavy early-career promotion nomination process with a structured workflow using **Power Apps, Power Automate, and Microsoft Dataverse**.

> **Project status:** Proof of concept  
> **Data:** 100% synthetic employee and compensation data  
> **Built with:**  Power Apps, Power Automate, Dataverse, Power Fx

---

## Application Preview

![Early Career Progression Manager](docs/images/manager-list.png)

*Manager-facing Power Apps experience for reviewing employee promotion eligibility and nomination status.*

---

## The Problem

Promotion-review processes are often managed through spreadsheets that combine:

- employee data;
- time-in-grade calculations;
- performance eligibility;
- manager nominations;
- compensation calculations;
- exception tracking.

That can create manual work, inconsistent calculations, version-control issues, and limited visibility into exceptions.

This project demonstrates how that process can be redesigned as a structured Power Platform workflow.

---

## Solution Overview

The POC supports this workflow:

```text
Employee Snapshot
      ↓
TIG Calculation
      ↓
Eligibility Evaluation
      ↓
Manager Nomination
      ↓
Compensation Recommendation
      ↓
Exception Handling
      ↓
Dataverse
```

### Core Technologies

| Technology | Purpose |
|---|---|
| Dataverse | Employee snapshots, reference data, nominations, and calculated results |
| Power Automate | TIG and promotion-eligibility calculations |
| Power Apps | Manager nomination and compensation-review experience |
| Power Fx | Filtering, validation, and compensation logic |

---

## What the POC Does

The current version supports:

- cycle-specific employee snapshots;
- automatic TIG calculation;
- promotion eligibility rules;
- manager-specific employee filtering;
- Nominate / Do Not Nominate decisions;
- required justification for ineligible nominations;
- explicit job-progression mapping;
- country focal-budget lookup;
- target-job pay-range lookup;
- compensation recommendations;
- 80% compa-ratio protection;
- projected new salary and compa-ratio;
- leadership flags for recommended increases above 25%.

The demonstration uses **24 fictional employee records** designed to test different eligibility and compensation scenarios.

---

# Manager Experience

## Employee Population

Managers select their name and see the employees assigned to them.

Each employee card shows:

- contributor level;
- time in grade;
- eligibility;
- eligibility reason;
- current nomination decision.

![Manager employee list](docs/images/manager-list.png)

---

## Nomination and Compensation Preview

Compensation details appear only when the manager selects **Nominate**.

The preview shows:

- proposed job;
- current salary;
- country focal budget;
- default promotion increase;
- target-role midpoint;
- increase required to reach 80% compa-ratio;
- recommended increase;
- projected new salary;
- projected new compa-ratio.

![Standard nomination with compensation preview](docs/images/compensation-standard-nomination.png)

---

## Conditional Compensation Display

For **Pending** or **Do Not Nominate** decisions, compensation details are hidden.

![Pending nomination without compensation details](docs/images/compensation-pending.png)

---

## Eligibility and Compensation Exceptions

An ineligible employee can still be nominated, but manager comments are required.

The application also flags compensation recommendations above 25% for leadership review.

![Eligibility exception with compensation preview](docs/images/exception-compensation.png)

---

# Key Business Rules

## Promotion Eligibility

| Contributor Level | Minimum TIG |
|---|---:|
| 201 | 12 months |
| 202 | 18 months |

Eligible performance groupings:

```text
1
2H
2M
```

Ineligible groupings:

```text
2L
3
Unrated
```

An employee must meet both the TIG and performance requirements to be automatically eligible.

---

## TIG Start Date

TIG begins from the most recent of:

- Service Date;
- Last Promotion Date;
- Career Track Change Date.

---

## Compensation Recommendation

The default promotion increase is:

```text
1.5 × Country Focal Budget
```

The solution also calculates the increase required to place the employee at an **80% compa-ratio** in the proposed role.

```text
Required Increase =
((Target Midpoint × 80%) / Current Salary) - 1
```

The recommendation is:

```text
Recommended Increase =
MAX(Default Increase, Required Increase for 80% CR)
```

If the recommendation exceeds **25%**, the application displays a leadership-approval warning.

---

# Solution Architecture

```mermaid
flowchart LR
    A[Synthetic Employee Data] --> B[Dataverse]
    C[Reference Data] --> B

    B --> D[Power Automate]
    D --> E[TIG + Eligibility]
    E --> B

    B --> F[Power Apps]
    F --> G[Manager Nomination]

    G --> H{Nominate?}

    H -- No --> B
    H -- Yes --> I[Compensation Preview]

    I --> J[Job Architecture]
    I --> K[Country Budget]
    I --> L[Pay Range]

    J --> M[Recommendation]
    K --> M
    L --> M

    M --> N[80% CR Check]
    N --> O[>25% Leadership Flag]
```

---

# Data Model

The main Dataverse tables are:

| Table | Purpose |
|---|---|
| Program Cycle | Promotion-cycle dates and status |
| Employee Snapshot | Cycle-specific employee and eligibility data |
| Job Architecture | Current-to-next-job progression mapping |
| Country Budget | Country focal-budget percentages |
| Pay Range | Target-role compensation ranges |
| Nomination | Manager decisions, exceptions, and compensation fields |
| HR Advisor Access | Business-unit / advisor access mapping |

Employee data and manager decisions are stored separately so the original cycle snapshot is preserved.

---

# Technical Implementation

Detailed implementation notes, Power Automate expressions, Power Fx formulas, and design decisions are documented separately:

**[View the Technical Implementation Guide](docs/technical-implementation.md)**

Topics include:

- TIG start-date logic;
- completed TIG month calculation;
- eligibility engine;
- manager filtering;
- exception validation;
- compensation recommendation logic;
- leadership-approval flags;
- solution packaging.

---

# Downloadable Solution

An unmanaged Power Platform solution is included for technical review.

**[View the solution package](solution/)**

The package includes:

- Canvas App;
- Power Automate flows;
- Dataverse schema;
- relationships;
- Choices;
- Dataverse connection reference.

> Running the solution requires a Power Platform environment with Dataverse and appropriate permissions. Synthetic demo records are loaded separately.

---

# Design Decisions

### Cycle-specific snapshots

Employee information is captured by promotion cycle so decisions remain tied to the data available at that point in time.

### Separate nomination records

Manager decisions are stored separately from employee source data.

### Explicit job progression

The next role is maintained through Job Architecture rather than assuming sequential job codes.

### Exceptions instead of hard stops

Managers can submit justified exceptions rather than being prevented from proceeding.

### Conditional compensation preview

Compensation information only appears when an employee is being nominated.

### Visible compensation exceptions

Recommendations above 25% are surfaced for review instead of being silently capped.

---

# Current Scope

This is a proof of concept, not a production HR application.

A production version would require additional work around:

- authenticated manager security;
- HR Advisor review;
- Compensation review;
- Leadership approval workflow;
- notifications;
- production data integration;
- reporting;
- HRIS/payroll integration;
- audit controls.

---

# Repository Structure

```text
early-career-progression-manager/
│
├── README.md
│
├── docs/
│   ├── technical-implementation.md
│   └── images/
│       ├── manager-list.png
│       ├── compensation-standard-nomination.png
│       ├── compensation-pending.png
│       └── exception-compensation.png
│
├── solution/
│   ├── README.md
│   └── EarlyCareerProgressionManager_1_0_0_2.zip
│
└── sample-data/
    └── README.md
```

---

# Privacy

All employee names, salaries, job information, organizational structures, and compensation values used in this project are fictional.

No confidential employer data or personally identifiable employee information is included.
