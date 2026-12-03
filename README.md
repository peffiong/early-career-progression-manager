# Early Career Progression Manager

A Microsoft Power Platform proof of concept that replaces a spreadsheet-heavy early-career promotion nomination process with a structured workflow using **Power Apps, Power Automate, and Microsoft Dataverse**.

> **Project status:** Proof of concept  
> **Data:** 100% synthetic employee and compensation data  
> **Platform:** Microsoft Power Platform

---

## Application Preview

![Early Career Progression Manager](docs/images/manager-list.png)

*Manager-facing Power Apps experience for reviewing employee promotion eligibility and nomination status.*

---

## Overview

The Early Career Progression Manager is a portfolio project inspired by a common HR operations challenge: managing promotion eligibility, manager nominations, compensation recommendations, and policy exceptions across an employee population using spreadsheets.

The proof of concept demonstrates how Microsoft Power Platform can be used to:

- centralize employee snapshot data;
- calculate time in grade automatically;
- evaluate promotion eligibility;
- provide managers with a focused nomination experience;
- enforce eligibility-exception controls;
- determine proposed progression roles;
- calculate promotion compensation recommendations;
- apply an 80% compa-ratio floor;
- flag unusually large increases for leadership review;
- store manager decisions in a structured Dataverse model.

The current POC supports the following end-to-end workflow:

**Employee Snapshot → TIG Calculation → Eligibility Evaluation → Manager Review → Nomination Decision → Compensation Recommendation → Exception Handling → Dataverse**

---

## Business Problem

A spreadsheet-based promotion process can require HR teams to:

- combine employee and compensation data from multiple sources;
- calculate time in grade manually;
- determine promotion eligibility using formulas;
- distribute employee populations to managers;
- collect nomination decisions and comments;
- identify policy exceptions;
- calculate promotion increases;
- compare salaries against new-role pay ranges;
- identify unusually large compensation recommendations;
- consolidate manager responses for HR, compensation, and leadership review.

This approach can introduce several challenges:

- duplicated or inconsistent calculations;
- manual consolidation work;
- version-control issues;
- limited workflow visibility;
- difficult auditability;
- inconsistent exception handling;
- risk of incorrect compensation calculations;
- difficulty tracing a decision back to the data and business rules used at the time.

The goal of this project was to demonstrate how that process could be redesigned as a structured Power Platform application.

---

## Solution

The solution uses four primary components:

| Component | Purpose |
|---|---|
| Microsoft Dataverse | Stores employee snapshots, program cycles, job architecture, country budgets, pay ranges, nominations, and reference data |
| Power Automate | Initializes employee references and calculates time in grade and promotion eligibility |
| Power Apps | Provides managers with an interface to review employees, submit nomination decisions, manage eligibility exceptions, and preview promotion compensation recommendations |
| GitHub | Documents the architecture, business rules, screenshots, design decisions, and future-state roadmap |

The application uses synthetic employee and compensation data so that no proprietary or personally identifiable employee information is included.

---

## Current POC Capabilities

The current proof of concept includes:

- cycle-specific employee snapshots;
- job architecture reference data;
- country budget reference data;
- pay-range reference data;
- time-in-grade start-date calculation;
- completed time-in-grade month calculation;
- time-in-grade grouping;
- promotion eligibility calculation;
- eligibility reason generation;
- manager-specific employee filtering;
- manager nomination decisions;
- manager comments;
- ineligible-employee exception handling;
- required justification for eligibility exceptions;
- proposed-job determination using explicit job architecture;
- country-specific focal budget lookup;
- default promotion increase calculation;
- target-job pay-range lookup;
- 80% compa-ratio floor calculation;
- compensation recommendation calculation;
- projected new salary;
- projected new compa-ratio;
- compensation recommendations displayed only when an employee is nominated;
- leadership-approval flag for recommended increases above 25%;
- structured nomination records stored in Dataverse.

---

## Project Outcomes

The proof of concept demonstrates how a spreadsheet-driven promotion process can be converted into a structured Power Platform workflow.

The current implementation:

- processes a synthetic population of 24 employee snapshots;
- calculates time in grade automatically;
- evaluates promotion eligibility using contributor-level and performance rules;
- provides managers with a filtered employee population;
- records Pending, Nominate, and Do Not Nominate decisions;
- requires justification when an ineligible employee is nominated;
- determines the employee's proposed progression role using explicit job architecture;
- combines country focal budgets and target-job pay ranges to generate compensation recommendations;
- applies an 80% compa-ratio floor when the standard promotion increase is insufficient;
- calculates projected new salary and new compa-ratio;
- flags recommended increases above 25% for leadership approval;
- stores manager decisions and exception indicators in Dataverse;
- separates reference data, employee snapshots, and nomination transactions into distinct data entities.

The project reduces reliance on manual spreadsheet formulas and demonstrates how HR business rules can be translated into reusable application and automation logic.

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

### Standard Nomination and Compensation Preview

When a manager selects **Nominate**, the application displays a compensation recommendation for the employee.

The compensation preview includes:

- proposed progression role;
- country focal budget;
- default promotion increase;
- increase required to reach the 80% compa-ratio floor;
- recommended promotion increase;
- projected new local salary;
- projected new compa-ratio;
- leadership-approval warning when the recommendation exceeds 25%.

![Standard nomination with compensation preview](docs/images/compensation-standard-nomination.png)

*Eligible employee nomination showing a compensation recommendation based on country budget, target-role pay range, and compa-ratio rules.*

### Compensation Preview Trigger

Compensation details are only displayed when the manager selects **Nominate**.

When the manager decision remains **Pending** or is changed to **Do Not Nominate**, the compensation recommendation is not shown because no promotion compensation decision is required.

![Pending nomination without compensation details](docs/images/compensation-pending.png)

*Pending nomination demonstrating that compensation recommendation details are only surfaced when the manager chooses to nominate the employee.*

### Eligibility Exception and Compensation Review

Eligibility does not act as a hard stop.

A manager may nominate an employee who does not meet the standard promotion eligibility criteria.

In this scenario, the application:

- identifies the nomination as an eligibility exception;
- requires supporting manager comments;
- calculates the proposed compensation recommendation;
- applies the 80% compa-ratio floor where necessary;
- flags recommended increases above 25% for leadership approval.

![Eligibility exception with compensation preview](docs/images/exception-compensation.png)

*Ineligible employee nomination showing required exception justification, compensation recommendation, compa-ratio adjustment, and leadership-approval flag.*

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

    H --> I{Nominate?}

    I -- No --> B
    I -- Yes --> J[Compensation Preview]

    J --> K[Proposed Job]
    J --> L[Country Budget]
    J --> M[Target Pay Range]

    K --> N[Recommended Increase]
    L --> N
    M --> N

    N --> O[80% Compa-Ratio Check]
    O --> P[Leadership Flag if >25%]

    P --> B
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
- career-track change date;
- performance grouping;
- TIG start date;
- time in grade;
- TIG group;
- eligibility result;
- eligibility reason.

### Job Architecture

Stores valid job-progression relationships.

Instead of assuming that a promotion can be calculated using a formula such as `Job Code + 1`, the POC explicitly maps jobs to their next progression role.

This supports non-sequential job codes and makes career progression rules easier to maintain.

### Country Budget

Stores country-specific focal budget percentages used when generating compensation recommendations.

### Pay Range

Stores target-job compensation ranges by:

- job;
- compensation area;
- currency;
- minimum point;
- midpoint;
- maximum point.

The midpoint is used in the compa-ratio calculation for the proposed promotion role.

### Nomination

Stores manager decisions and workflow information separately from the Employee Snapshot.

Examples include:

- manager decision;
- manager comments;
- eligibility exception flag;
- proposed job;
- proposed job level;
- focal budget;
- default increase;
- new midpoint;
- recommended increase;
- projected new salary;
- projected new compa-ratio;
- compensation exception indicators;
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

Adjusted Service Date is retained for reference but is not used in the TIG calculation.

### Contributor-Level Requirements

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
- sets the nomination as an eligibility exception.

This design preserves manager judgment while making exceptions visible for later HR review.

---

## Compensation Recommendation Preview

The proof of concept includes a conditional compensation recommendation preview for employees selected for promotion.

Compensation calculations become relevant only when the manager chooses **Nominate**.

For Pending or Do Not Nominate decisions, compensation details are not displayed.

When a nomination is selected, the application combines:

- employee compensation data;
- country focal budgets;
- proposed job architecture;
- target-job pay ranges;

to produce a recommended promotion increase.

---

### Proposed Job

The employee's proposed promotion role is determined using the **Next Job** relationship in the Job Architecture table.

This avoids assuming that promotion job codes are sequential and allows progression paths to be explicitly maintained.

---

### Country Focal Budget

Each country is assigned a focal promotion budget.

Example:

```text
Country Focal Budget = 3.0%
```

---

### Default Promotion Increase

The default promotion increase is calculated as:

```text
Default Increase = 1.5 × Country Focal Budget
```

For example:

```text
3.0% × 1.5 = 4.5%
```

---

### 80% Compa-Ratio Floor

The solution evaluates whether the default promotion increase would leave the employee below an 80% compa-ratio against the midpoint of the proposed role.

The increase required to reach the 80% threshold is calculated as:

```text
Required Increase =
((Target Job Midpoint × 80%) / Current Salary) - 1
```

If the employee already meets or exceeds the threshold, the required increase is treated as zero.

---

### Recommended Increase

The recommendation is the greater of:

```text
Default Promotion Increase
```

or:

```text
Increase Required to Reach 80% Compa-Ratio
```

In formula form:

```text
Recommended Increase =
MAX(
    Default Promotion Increase,
    Increase Required for 80% CR
)
```

This ensures that the recommended promotion increase does not leave the promoted employee below the defined compa-ratio floor.

---

### Projected New Salary

Projected salary is calculated as:

```text
New Salary =
Current Salary × (1 + Recommended Increase)
```

The application displays the result in the employee's local currency.

---

### New Compa-Ratio

The projected compa-ratio is calculated as:

```text
New Compa-Ratio =
New Salary / Target Job Midpoint
```

This allows the manager to see how the recommended promotion salary compares with the midpoint of the new role.

---

### Leadership Approval Exception

If the recommended increase exceeds 25%, the application displays:

**Leadership approval required — recommended increase exceeds 25%**

The application does not silently cap or suppress the recommendation.

Instead, the exception remains visible for downstream review.

The compensation preview is currently advisory and does not implement the full downstream compensation or leadership approval workflow.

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

The Canvas App contains two primary screens.

### Manager List

The manager screen allows a demonstration manager to be selected and displays employees reporting to that manager.

The gallery provides visibility into:

- employee name;
- contributor level;
- time in grade;
- eligibility;
- eligibility reason;
- current manager decision.

### Nomination Review

The nomination detail screen allows the manager to:

- review employee information;
- review promotion eligibility;
- select Nominate or Do Not Nominate;
- provide supporting comments;
- review compensation recommendations when Nominate is selected;
- view compensation exceptions;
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
- different compensation areas;
- different salary positions;
- different job families;
- different focal budgets;
- compensation recommendations requiring an 80% compa-ratio adjustment;
- compensation recommendations above 25%;
- standard nominations;
- eligibility exceptions.

No real employee or employer data is included in this repository.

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

This separates source employee information from workflow transactions and provides a cleaner structure for future HR, Compensation, and Leadership review stages.

### Explicit Job Progression Mapping

Job progression is modeled using a Next Job relationship rather than calculating the next job code mathematically.

This accommodates non-sequential job architectures.

### Persisted Eligibility Results

TIG months, TIG grouping, eligibility, and eligibility reasons are stored in Dataverse after calculation.

This allows Power Apps and future reporting tools to filter and analyze results without recalculating the business rules every time.

### Exceptions Instead of Hard Stops

An ineligible employee can still be nominated.

The system requires justification and records the nomination as an exception instead of preventing the business from proceeding.

### Conditional Compensation Preview

Compensation recommendations are displayed only when the manager selects Nominate.

This keeps the manager experience focused and avoids presenting compensation information for employees who are not being considered for promotion.

### Compa-Ratio Protection

The recommendation logic compares the standard promotion increase against the increase required to reach an 80% compa-ratio in the proposed role.

The higher value becomes the recommendation.

### Visible Leadership Exceptions

Recommended increases above 25% are not automatically capped.

Instead, the application surfaces a leadership-approval warning so the exception remains visible for downstream review.

---

## Current Scope

The current version is intentionally a proof of concept rather than a production HR system.

The POC focuses on demonstrating:

- structured HR data;
- automated eligibility rules;
- a manager nomination workflow;
- exception controls;
- job-progression logic;
- compensation recommendation logic;
- compa-ratio protection;
- Dataverse persistence.

Production deployment would require additional work around security, integrations, governance, testing, approval workflows, and operational support.

---

## Future Enhancements

Potential future enhancements include:

- editable compensation recommendations with controlled override functionality;
- HR Advisor review workflow;
- Compensation review workflow;
- Leadership approval workflow;
- automated notifications;
- Power BI reporting and workforce analytics;
- role-based Dataverse security;
- production-grade data ingestion and upsert logic;
- HRIS and payroll integration;
- audit history and approval timestamps;
- configurable compensation policies by cycle or geography.

---

## Portfolio Demonstration

The project demonstrates the ability to translate a spreadsheet-based HR process into a structured Power Platform solution.

Key skills demonstrated include:

- business-process analysis;
- HR data modeling;
- Dataverse configuration;
- Power Automate development;
- Power Fx;
- Canvas App development;
- promotion eligibility modeling;
- compensation logic;
- compa-ratio calculations;
- exception handling;
- workflow design;
- synthetic data design;
- solution documentation.

---
## Downloadable Solution

The unmanaged Power Platform solution is included in this repository for technical review and demonstration.

[View the solution package](solution/)

The package contains the Canvas App, Power Automate flows, Dataverse schema, relationships, Choices, and connection-reference configuration used by the proof of concept.

> Running the application requires a Microsoft Power Platform environment with Dataverse and appropriate permissions. Synthetic demonstration records are not embedded in the solution and must be loaded separately.

## Project Structure

```text
early-career-progression-manager/
│
├── README.md
│
├── docs/
│   └── images/
│       ├── manager-list.png
│       ├── compensation-standard-nomination.png
│       ├── compensation-pending.png
│       └── exception-compensation.png
│
└── sample-data/
    └── README.md
```

The repository currently focuses on solution documentation and demonstration assets.

All screenshots and examples use synthetic employee data.

---

## Privacy

This repository is a portfolio demonstration.

All employee names, IDs, salaries, organizational structures, job information, compensation values, and business data used in the demonstration are fictional and synthetic.

No confidential employer data or personally identifiable employee information is included.
