# Early Career Progression Manager

A Power Platform proof of concept that replaces a spreadsheet-heavy early-career promotion nomination process with a structured workflow using **Power Apps, Power Automate, and Microsoft Dataverse**.

> **Project status:** Proof of concept  
> **Data:** 100% synthetic employee and compensation data  
> **Platform:** Microsoft Power Platform

---
## Application Preview

![Early Career Progression Manager](docs/images/manager-list.png)

*Manager-facing Power Apps experience for reviewing employee promotion eligibility and submitting nomination decisions.*

---
## Overview

The Early Career Progression Manager is a portfolio project inspired by a common HR operations challenge: managing promotion eligibility and manager nominations across a large employee population using spreadsheets.

The proof of concept demonstrates how Microsoft Power Platform can be used to centralize employee snapshot data, calculate promotion eligibility, provide managers with a focused nomination experience, enforce exception rules, and store decisions in a structured data model.

The current POC supports an end-to-end manager nomination workflow:

**Employee Snapshot → TIG Calculation → Eligibility Evaluation → Manager Review → Nomination Decision → Exception Handling → Dataverse**

---

## Business Problem

A spreadsheet-based promotion process can require HR teams to:

- combine employee and compensation data from multiple sources;
- calculate time in grade manually;
- determine promotion eligibility using formulas;
- distribute employee populations to managers;
- collect nomination decisions and comments;
- identify policy exceptions;
- consolidate manager responses for HR and compensation review.

This approach can introduce several challenges:

- duplicated or inconsistent calculations;
- manual consolidation work;
- difficult auditability;
- version-control issues;
- limited workflow visibility;
- risk of managers editing data outside their population;
- difficulty identifying exceptions consistently.

The goal of this project was to demonstrate how that process could be redesigned as a structured Power Platform application.

---

## Solution

The solution uses four primary components:

| Component | Purpose |
|---|---|
| Microsoft Dataverse | Stores employee snapshots, promotion cycles, job architecture, pay ranges, nominations, and reference data |
| Power Automate | Initializes employee references and calculates time-in-grade and promotion eligibility |
| Power Apps | Provides managers with an interface to review employees and submit nomination decisions |
| GitHub | Documents the architecture, business rules, screenshots, and design decisions for the portfolio project |

The application uses synthetic employee data so that no proprietary or personally identifiable employee information is included.

---

## Current POC Capabilities

The current proof of concept includes:

- cycle-specific employee snapshots;
- job architecture reference data;
- country budget reference data;
- time-in-grade calculation;
- time-in-grade grouping;
- promotion eligibility calculation;
- eligibility reason generation;
- manager-specific employee filtering;
- manager nomination decisions;
- manager comments;
- ineligible-employee exception handling;
- required justification for eligibility exceptions;
- structured nomination records stored in Dataverse.

---

## Demo Workflow

The manager experience follows this workflow:

1. A manager is selected in the Power Apps interface.
2. The application displays employees assigned to that manager.
3. The manager can review each employee's:
   - current role;
   - contributor level;
   - time in grade;
   - promotion eligibility;
   - eligibility reason.
4. The manager selects either **Nominate** or **Do Not Nominate**.
5. The manager can provide supporting comments.
6. If an ineligible employee is nominated, comments are required.
7. The nomination is automatically flagged as an **Eligibility Exception**.
8. The completed decision is saved to Dataverse.

---

## Manager Experience

The Canvas App provides managers with a focused view of their employee population and the information required to make promotion nomination decisions.

### Manager Employee List

Managers select their name and see only employees assigned to them.

The employee list highlights:

- contributor level;
- time in grade;
- promotion eligibility;
- eligibility reason;
- current nomination decision.

![Manager employee list](docs/images/manager-list.png)

*Manager landing page showing employee eligibility, time in grade, and nomination status.*

### Nomination Review

Managers can open an employee record to review promotion eligibility and submit a nomination decision.

The nomination screen displays the employee's:

- current role;
- contributor level;
- time in grade;
- promotion eligibility;
- manager decision;
- supporting comments.

![Employee nomination detail](docs/images/nomination-detail.png)

*Nomination review for an eligible employee selected for promotion consideration.*

### Eligibility Exception Handling

Eligibility does not act as a hard stop.

A manager may nominate an employee who does not meet the standard eligibility criteria, but the application treats the nomination as an exception.

When an ineligible employee is nominated:

- the application identifies the nomination as an eligibility exception;
- supporting manager comments become required;
- submission is blocked until justification is provided;
- the nomination is flagged for later review.

![Eligibility exception validation](docs/images/exception-validation.png)

*Validation shown when a manager attempts to nominate an ineligible employee without providing the required justification.*

---

## Solution Architecture

```mermaid
flowchart LR
    A[Synthetic Employee Data] --> B[Microsoft Dataverse]
    C[Reference Data] --> B

    B --> D[Power Automate]

    D --> E[TIG Calculation]
    E --> F[Eligibility Engine]

    F --> B
    B --> G[Power Apps Manager Experience]

    G --> H[Manager Decision]
    H --> I[Exception Validation]
    I --> B
```

---

## Dataverse Data Model

The POC separates reference data, employee snapshots, and transactional nomination data instead of storing the entire process in a single spreadsheet.

### Program Cycle

Defines the promotion cycle and important dates, including:

- effective date;
- snapshot date;
- nomination opening date;
- nomination closing date;
- cycle status.

### Employee Snapshot

Represents an employee at a specific promotion-cycle snapshot.

Key information includes:

- employee ID;
- employee name;
- manager;
- job;
- contributor level;
- country;
- compensation information;
- service date;
- last promotion date;
- career track change date;
- performance grouping;
- TIG start date;
- time in grade;
- eligibility result;
- eligibility reason.

### Job Architecture

Stores valid job progressions.

Instead of assuming that a promotion can be calculated using a formula such as `Job Code + 1`, the POC explicitly maps jobs to their next progression role.

This supports non-sequential job codes and makes career progression rules easier to maintain.

### Country Budget

Stores country-specific focal budget percentages used as reference data for future compensation calculations.

### Pay Range

Stores compensation ranges by job and compensation area.

### Nomination

Stores manager decisions and workflow information separately from the employee snapshot.

Examples include:

- manager decision;
- manager comments;
- eligibility exception flag;
- proposed job;
- compensation fields;
- workflow status;
- reviewer information.

---

## Eligibility Rules

Eligibility is calculated automatically using Power Automate.

### Time in Grade

The TIG start date is determined using the most recent applicable date from:

- Service Date;
- Last Promotion Date;
- Career Track Change Date.

The Adjusted Service Date is retained for reference but is not used in the TIG calculation.

### Contributor Level Requirements

| Contributor Level | Minimum TIG |
|---|---:|
| 201 | 12 months |
| 202 | 18 months |

### Performance Requirements

The following performance groupings are considered eligible:

- 1
- 2H
- 2M

The following are considered ineligible:

- 2L
- 3
- Unrated

An employee must satisfy both the TIG requirement and the performance requirement to be automatically eligible.

---

## Eligibility Exceptions

Eligibility does not prevent a manager from submitting a nomination.

Instead, the application treats an ineligible nomination as an exception.

If:

**Eligible for Promotion = No**

and:

**Manager Decision = Nominate**

then the application:

- requires manager comments;
- allows the manager to proceed after justification is provided;
- sets **Is Eligibility Exception = Yes**.

This design preserves manager judgment while making exceptions visible for later HR review.

---

## Power Automate

The initialization flow performs several data-enrichment activities for each employee snapshot.

The flow:

1. identifies the active program cycle;
2. resolves the employee's current job against Job Architecture;
3. calculates the TIG start date;
4. calculates completed TIG months;
5. assigns a TIG group;
6. evaluates contributor-level TIG requirements;
7. evaluates performance requirements;
8. determines overall promotion eligibility;
9. generates an eligibility reason;
10. updates the Employee Snapshot record.

A separate seed flow creates one Nomination record for each employee snapshot for the demonstration cycle.

---

## Power Apps

The Canvas App currently contains two primary screens.

### Manager List

The manager screen allows a demonstration manager to be selected and displays employees reporting to that manager.

The gallery provides visibility into:

- employee name;
- contributor level;
- time in grade;
- eligibility;
- eligibility reason;
- current manager decision.

### Nomination Detail

The nomination detail screen allows the manager to:

- review employee information;
- review promotion eligibility;
- select **Nominate** or **Do Not Nominate**;
- provide supporting comments;
- save the decision to Dataverse.

The application also validates eligibility exceptions before submission.

---

## Synthetic Test Data

The POC uses a synthetic dataset containing 24 fictional employee snapshots.

The test population intentionally contains different scenarios, including:

- Levels 201 and 202;
- employees above and below TIG thresholds;
- eligible and ineligible performance groupings;
- multiple countries;
- different salary positions;
- different job families;
- eligibility exceptions.

No real employee data is included in this repository.

---

## Technologies Used

- Microsoft Power Apps
- Microsoft Power Automate
- Microsoft Dataverse
- Microsoft Power Platform Solutions
- Power Fx
- Dataverse OData filtering
- GitHub
- Mermaid

---

## Design Decisions

### Cycle-Specific Employee Snapshots

Employee data is stored as a snapshot for each promotion cycle rather than continuously overwriting one employee master record.

This preserves the context used when a promotion decision was made.

### Separate Nomination Records

Manager decisions are stored separately from Employee Snapshot records.

This separates source employee information from workflow transactions and provides a cleaner structure for future review stages.

### Explicit Job Progression Mapping

Job progression is modeled using a Next Job relationship rather than calculating the next job code mathematically.

This accommodates non-sequential job architectures.

### Persisted Eligibility Results

TIG months, TIG grouping, eligibility, and eligibility reasons are stored in Dataverse after calculation.

This allows Power Apps and future reporting tools to filter and analyze results without recalculating the business rules every time.

### Exceptions Instead of Hard Stops

An ineligible employee can still be nominated.

The system requires justification and records the nomination as an exception instead of preventing the business from proceeding.

---

## Current Scope

The current version is intentionally a proof of concept rather than a production HR system.

The POC focuses on demonstrating:

- structured HR data;
- automated business rules;
- a usable manager workflow;
- exception controls;
- Dataverse persistence.

Production deployment would require additional work around security, integrations, governance, testing, and operational support.

---

## Future Enhancements

Potential future enhancements include:

- compensation recommendation calculations;
- automatic proposed-job determination;
- pay-range lookup;
- country focal budget calculations;
- 80% compa-ratio minimum logic;
- increases greater than 25% leadership approval flag;
- HR Advisor review;
- Compensation review;
- Leadership approval;
- Power BI reporting;
- role-based Dataverse security;
- automated notifications;
- HRIS integration;
- production-grade data ingestion and upsert logic.

---

## Portfolio Demonstration

The project demonstrates the ability to translate a spreadsheet-based HR process into a structured Power Platform solution.

Key skills demonstrated include:

- business-process analysis;
- data modeling;
- Dataverse configuration;
- Power Automate development;
- Power Fx;
- Canvas App development;
- business-rule automation;
- exception handling;
- synthetic data design;
- solution documentation.

---

## Privacy

This repository is a portfolio demonstration.

All employee names, IDs, salaries, organizational structures, job information, and business data used in the demonstration are fictional and synthetic.

No confidential employer data or personally identifiable employee information is included.
