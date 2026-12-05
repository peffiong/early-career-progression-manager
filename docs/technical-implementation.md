# Technical Implementation

This document explains how the **Early Career Progression Manager** proof of concept was implemented using Microsoft Dataverse, Power Automate, Power Apps, and Power Fx.

The main [README](../README.md) focuses on the business problem, user experience, and solution outcomes. This document focuses on the underlying data model, automation, formulas, application logic, and deployment approach.

---

## Implementation at a Glance

| Area | Implementation |
|---|---|
| Data model | Microsoft Dataverse |
| Eligibility engine | Power Automate |
| Manager experience | Power Apps Canvas App |
| Application logic | Power Fx |
| Compensation logic | Power Fx + Dataverse reference data |
| Deployment | Unmanaged Power Platform solution |

**Key sections:** [TIG Logic](#6-tig-start-date-logic) · [Eligibility Engine](#9-promotion-eligibility-engine) · [Exception Validation](#14-eligibility-exception-validation) · [Compensation Logic](#22-recommended-promotion-increase)

---

# 1. Solution Architecture

The solution separates reference data, cycle-specific employee snapshots, and manager nomination transactions.

```mermaid
flowchart TD
    A[Synthetic Employee Data] --> B[Employee Snapshot]
    C[Program Cycle] --> B
    D[Job Architecture] --> B

    B --> E[Power Automate]
    E --> E1[TIG Start Date]
    E1 --> E2[TIG Months]
    E2 --> E3[TIG Group]
    E3 --> E4[Eligibility]
    E4 --> B

    B --> F[Power Apps]
    F --> G[Nomination]

    D --> H[Proposed Job]
    I[Country Budget] --> J[Compensation Recommendation]
    K[Pay Range] --> J
    H --> J

    J --> L[80% Compa-Ratio Check]
    L --> M[Leadership Flag if >25%]

    G --> N[Dataverse]
    M --> N
```

### Core responsibilities

| Component | Responsibility |
|---|---|
| Dataverse | Stores employee snapshots, reference data, eligibility results, and nominations |
| Power Automate | Resolves references and calculates TIG and eligibility |
| Power Apps | Provides the manager workflow and compensation preview |
| Power Fx | Handles filtering, validation, compensation calculations, and conditional UI behavior |
| Power Platform Solution | Packages the app, flows, Dataverse schema, relationships, Choices, and connection reference |

---

# 2. Dataverse Data Model

The POC uses separate Dataverse tables instead of storing the entire process in a single spreadsheet.

## Program Cycle

Defines the promotion cycle and key dates.

Important fields include:

- Cycle Name
- Effective Date
- Snapshot Date
- Nomination Open Date
- Nomination Close Date
- Cycle Status

The current demonstration cycle is:

```text
2026 Q4 Early Career Progression
```

The **Effective Date** is used when calculating completed time in grade.

---

## Employee Snapshot

Represents one employee at one promotion-cycle snapshot.

Example fields include:

- Employee ID
- First Name
- Last Name
- Manager ID
- Manager Name
- Manager Email
- Job Code
- Current Job
- Contributor Level Code
- Country
- Compensation Area Code
- Currency Code
- Annual Salary Local
- Annual Salary USD
- Service Date
- Last Promotion Date
- Career Track Change Date
- Performance Grouping

Calculated fields include:

- TIG Start Date
- Time in Grade Months
- TIG Group
- Eligible for Promotion
- Eligibility Reason

The Employee Snapshot is deliberately cycle-specific rather than acting as a continuously updated employee master record.

---

## Job Architecture

Stores explicit job-progression relationships.

Example:

```text
Business Operations Analyst
        ↓
Business Operations Analyst II
        ↓
Senior Business Operations Analyst
```

The solution uses a self-referencing **Next Job** relationship rather than assuming:

```text
Next Job Code = Current Job Code + 1
```

This supports non-sequential job codes and makes progression paths maintainable.

---

## Country Budget

Stores focal compensation budgets by country and promotion cycle.

Example:

| Country | Focal Budget |
|---|---:|
| UAE | 3.0% |
| Australia | 3.5% |
| Armenia | 4.0% |
| Argentina | 27.0% |

These values are used in the compensation recommendation.

---

## Pay Range

Stores compensation ranges by:

- Job
- Compensation Area Code
- Currency
- Minimum Point
- Mid Point
- Maximum Point

The proposed-role midpoint is used in the compa-ratio calculation.

---

## Nomination

Stores manager workflow data separately from the Employee Snapshot.

Important fields include:

- Employee Snapshot
- Program Cycle
- Manager Decision
- Manager Comments
- Is Eligibility Exception
- Proposed Job
- Focal Budget %
- Default Increase %
- Required Increase for 80 CR %
- Recommended Increase %
- New Salary Local
- New Compa Ratio
- CR Adjustment Required
- Exceeds 25 Percent
- Leadership Approval Required
- Nomination Status

Separating nomination transactions from employee snapshots prevents manager decisions from modifying source snapshot data.

---

# 3. Power Automate – Employee Snapshot Initialization

The primary enrichment flow is:

```text
Initialize Employee Snapshot References
```

Its purpose is to prepare imported Employee Snapshot rows for use in the application.

High-level flow:

```text
Manual Trigger
      ↓
Get Program Cycle
      ↓
List Employee Snapshots
      ↓
Apply to each Employee
      ├── Get matching job
      ├── Calculate TIG Start Date
      ├── Calculate TIG Months
      ├── Determine TIG Group Choice
      ├── Determine Eligibility
      ├── Determine Eligibility Reason
      └── Update Employee Snapshot
```

![Employee snapshot initialization flow](images/flow-employee-initialization.png)

*Power Automate flow used to resolve employee references, calculate time in grade, evaluate eligibility, and update the Employee Snapshot.*

---

# 4. Program Cycle Lookup

The flow first identifies the demonstration cycle using Dataverse **List rows**.

OData filter:

```text
ecp_newcolumn eq '2026 Q4 Early Career Progression'
```

Only one cycle is expected.

The Program Cycle lookup is then written to Employee Snapshot using the Dataverse entity-set reference format:

```text
/ecp_programcycles(GUID)
```

Power Automate expression:

```text
concat(
  '/ecp_programcycles(',
  first(body('Get_Program_Cycle')?['value'])?['ecp_programcycleid'],
  ')'
)
```

---

# 5. Job Architecture Resolution

Each Employee Snapshot contains a source Job Code.

The flow looks up the matching Job Architecture record using:

```text
ecp_jobcode eq '<Employee Job Code>'
```

The resulting Dataverse row is written to the Current Job lookup.

Reference format:

```text
/ecp_jobarchitectures(GUID)
```

This converts imported source text into a proper Dataverse relationship.

---

# 6. TIG Start Date Logic

Time in Grade begins from the most recent applicable date among:

1. Service Date
2. Last Promotion Date
3. Career Track Change Date

Adjusted Service Date is retained as reference data but is not used in the TIG calculation.

Power Automate expression:

```text
if(
  greater(
    ticks(coalesce(item()?['ecp_lastpromotiondate'],'1900-01-01T00:00:00Z')),
    ticks(coalesce(item()?['ecp_careertrackchangedate'],'1900-01-01T00:00:00Z'))
  ),
  if(
    greater(
      ticks(coalesce(item()?['ecp_lastpromotiondate'],'1900-01-01T00:00:00Z')),
      ticks(item()?['ecp_servicedate'])
    ),
    item()?['ecp_lastpromotiondate'],
    item()?['ecp_servicedate']
  ),
  if(
    greater(
      ticks(coalesce(item()?['ecp_careertrackchangedate'],'1900-01-01T00:00:00Z')),
      ticks(item()?['ecp_servicedate'])
    ),
    item()?['ecp_careertrackchangedate'],
    item()?['ecp_servicedate']
  )
)
```

Blank promotion or career-track dates are replaced with a historical comparison date so Service Date can still be evaluated correctly.

---

# 7. Completed TIG Months

The flow calculates completed whole months between TIG Start Date and Program Cycle Effective Date.

Rather than approximating months as:

```text
Days / 30
```

the expression compares year, month, and day components so only completed months are counted.

```text
sub(
  add(
    mul(
      sub(
        int(formatDateTime(first(body('Get_Program_Cycle')?['value'])?['ecp_effectivedate'],'yyyy')),
        int(formatDateTime(outputs('Calculate_TIG_Start_Date'),'yyyy'))
      ),
      12
    ),
    sub(
      int(formatDateTime(first(body('Get_Program_Cycle')?['value'])?['ecp_effectivedate'],'MM')),
      int(formatDateTime(outputs('Calculate_TIG_Start_Date'),'MM'))
    )
  ),
  if(
    less(
      int(formatDateTime(first(body('Get_Program_Cycle')?['value'])?['ecp_effectivedate'],'dd')),
      int(formatDateTime(outputs('Calculate_TIG_Start_Date'),'dd'))
    ),
    1,
    0
  )
)
```

This behaves similarly to a completed-month `DATEDIF` calculation.

---

# 8. TIG Group Assignment

The application uses four fixed TIG bands.

| Completed TIG Months | TIG Group |
|---:|---|
| 0–11 | Less than 12 Months |
| 12–23 | 12 - 24 Months |
| 24–47 | 2 - 4 Years |
| 48+ | 4+ Years |

Current Dataverse Choice values:

```text
Less than 12 Months = 784660000
12 - 24 Months      = 784660001
2 - 4 Years         = 784660002
4+ Years            = 784660003
```

Power Automate expression:

```text
if(
  less(int(outputs('Calculate_TIG_Months')),12),
  784660000,
  if(
    less(int(outputs('Calculate_TIG_Months')),24),
    784660001,
    if(
      less(int(outputs('Calculate_TIG_Months')),48),
      784660002,
      784660003
    )
  )
)
```

A TIG Grouping reference table remains in the solution from the original model design, although the current Employee Snapshot implementation uses a Choice field.

---

# 9. Promotion Eligibility Engine

Eligibility depends on both:

- Contributor Level / TIG
- Performance Grouping

## TIG requirements

```text
Level 201 → at least 12 completed TIG months
Level 202 → at least 18 completed TIG months
```

## Eligible performance groupings

```text
1
2H
2M
```

## Ineligible performance groupings

```text
2L
3
Unrated
```

Dataverse Performance Grouping Choice values:

```text
1       = 784660000
2H      = 784660001
2M      = 784660002
2L      = 784660003
3       = 784660004
Unrated = 784660005
```

Eligibility expression:

```text
and(
  or(
    and(
      equals(int(item()?['ecp_contributorlevelcode']),201),
      greaterOrEquals(int(outputs('Calculate_TIG_Months')),12)
    ),
    and(
      equals(int(item()?['ecp_contributorlevelcode']),202),
      greaterOrEquals(int(outputs('Calculate_TIG_Months')),18)
    )
  ),
  or(
    equals(int(item()?['ecp_performancegrouping']),784660000),
    equals(int(item()?['ecp_performancegrouping']),784660001),
    equals(int(item()?['ecp_performancegrouping']),784660002)
  )
)
```

Example outcomes:

| Level | TIG | Performance | Result |
|---:|---:|---|---|
| 201 | 14 | 2H | Eligible |
| 201 | 8 | 1 | Not Eligible |
| 202 | 20 | 2M | Eligible |
| 202 | 22 | 2L | Not Eligible |

The flow also generates human-readable Eligibility Reasons such as:

```text
Eligible
```

```text
Level 202 requires at least 18 months TIG
```

```text
Performance grouping is not eligible
```

or:

```text
Performance grouping is not eligible; Level 202 requires at least 18 months TIG
```

---

# 10. Nomination Seeding Flow

A separate flow creates one Nomination row for each Employee Snapshot.

```text
Seed Cycle Nominations
```

High-level flow:

```text
Manual Trigger
      ↓
Get Program Cycle
      ↓
List Employee Snapshots
      ↓
Apply to each
      ↓
Create Nomination
```

![Nomination seeding flow](images/flow-seed-nominations.png)

*Power Automate flow that creates one Nomination transaction for each Employee Snapshot in the demonstration cycle.*

Each new nomination starts with:

- Employee Snapshot lookup
- Program Cycle lookup
- Manager Decision = Pending
- Is Eligibility Exception = No
- Nomination Status = Draft

This keeps employee source data separate from manager workflow transactions.

---

# 11. Power Apps – Manager Selection

The Canvas App uses a manager selector for the demonstration experience.

The dropdown displays Manager Name while retaining Manager Email as the filtering key.

```powerfx
SortByColumns(
    AddColumns(
        Distinct(
            'Employee Snapshots',
            'Manager Email'
        ) As mgr,
        ManagerName,
        LookUp(
            'Employee Snapshots',
            'Manager Email' = mgr.Value,
            'Manager Name'
        )
    ),
    "ManagerName",
    SortOrder.Ascending
)
```

The visible dropdown field is:

```text
ManagerName
```

while `Value` continues to contain Manager Email.

---

# 12. Manager Employee Filtering

The employee gallery filters nominations by the selected manager email.

```powerfx
Filter(
    Nominations,
    'Employee Snapshot'.'Manager Email' = drpManager.Selected.Value
)
```

This allows the demonstration manager to view only their assigned population.

A production implementation would replace this demo selector with authenticated-user context and role-based security.

---

# 13. Nomination Navigation

When the manager selects an employee, the current Nomination is stored in a variable.

```powerfx
Set(
    varNomination,
    ThisItem
);
Navigate(
    scrNominationDetail,
    ScreenTransition.Fade
)
```

The detail form uses:

```powerfx
varNomination
```

as its current record.

---

# 14. Eligibility Exception Validation

The POC intentionally allows a manager to nominate an employee who does not meet standard eligibility criteria.

However, supporting comments are required.

The Save button checks whether:

```text
Employee is not eligible
AND
Manager Decision = Nominate
AND
Manager Comments are blank
```

Power Fx:

```powerfx
With(
    {
        isEligibilityException:
            !varNomination.'Employee Snapshot'.'Eligible for Promotion' &&
            Text(frmNomination.Updates.'Manager Decision') = "Nominate"
    },
    If(
        isEligibilityException &&
        IsBlank(
            Trim(frmNomination.Updates.'Manager Comments')
        ),
        Notify(
            "Comments are required when nominating an ineligible employee.",
            NotificationType.Error
        ),
        SubmitForm(frmNomination)
    )
)
```

This uses an **exception model rather than a hard stop**.

The business can proceed with an exception, but the exception must be justified and visible.

---

# 15. Eligibility Exception Flag

After successful submission, the application updates the Nomination record.

The exception condition is:

```text
Eligible for Promotion = No
AND
Manager Decision = Nominate
```

The resulting flag can support future:

- HR review;
- reporting;
- exception counts;
- approval routing.

---

# 16. Conditional Compensation Preview

Compensation information is only shown when the manager selects:

```text
Nominate
```

Base Visible expression:

```powerfx
Text(frmNomination.Updates.'Manager Decision') = "Nominate"
```

For Pending or Do Not Nominate decisions, compensation information is hidden.

This keeps the manager interface focused on relevant information.

---

# 17. Proposed Job Calculation

The proposed promotion role is derived from the current Job Architecture record.

```text
Current Job
    ↓
Next Job
```

Example Power Fx:

```powerfx
varNomination.'Employee Snapshot'.'Current Job'.'Next Job'.'Job Title'
```

This avoids relying on sequential job-code assumptions.

---

# 18. Country Focal Budget

The employee's focal budget is retrieved from Country Budget using:

- Country
- Program Cycle

```powerfx
LookUp(
    'Country Budgets',
    Country = varNomination.'Employee Snapshot'.Country &&
    'Program Cycle'.'Cycle Name' =
        varNomination.'Program Cycle'.'Cycle Name',
    'Focal Budget %'
)
```

---

# 19. Default Promotion Increase

The default promotion increase is:

```text
Default Increase = 1.5 × Country Focal Budget
```

Example:

```text
3.0% focal budget
× 1.5
= 4.5% default increase
```

---

# 20. Target Pay Range

The application looks up the proposed role's pay range using:

- Proposed Job
- Compensation Area Code

```powerfx
LookUp(
    'Pay Ranges',
    Job.'Job Code' =
        varNomination.'Employee Snapshot'.'Current Job'.'Next Job'.'Job Code'
        &&
    'Comp Area Code' =
        varNomination.'Employee Snapshot'.'Comp Area Code',
    'Mid Point'
)
```

The target midpoint becomes the denominator for the projected compa-ratio.

---

# 21. 80% Compa-Ratio Floor

The increase required to place the employee at an 80% compa-ratio is:

```text
Required Increase =
((Target Midpoint × 80%) / Current Salary) - 1
```

Negative values are prevented:

```text
MAX(0, Required Increase)
```

Power Fx:

```powerfx
Max(
    0,
    ((newMid * 0.8) / salary) - 1
)
```

---

# 22. Recommended Promotion Increase

The recommended increase is the greater of:

1. Default promotion increase
2. Increase required to reach 80% compa-ratio

```text
Recommended Increase =
MAX(
    Default Increase,
    Required Increase for 80% CR
)
```

Core Power Fx pattern:

```powerfx
With(
    {
        focal:
            LookUp(
                'Country Budgets',
                Country = varNomination.'Employee Snapshot'.Country &&
                'Program Cycle'.'Cycle Name' =
                    varNomination.'Program Cycle'.'Cycle Name',
                'Focal Budget %'
            ),
        newMid:
            LookUp(
                'Pay Ranges',
                Job.'Job Code' =
                    varNomination.'Employee Snapshot'.'Current Job'.'Next Job'.'Job Code'
                    &&
                'Comp Area Code' =
                    varNomination.'Employee Snapshot'.'Comp Area Code',
                'Mid Point'
            ),
        salary:
            varNomination.'Employee Snapshot'.'Annual Salary Local'
    },
    Max(
        focal * 1.5,
        Max(
            0,
            ((newMid * 0.8) / salary) - 1
        )
    )
)
```

---

# 23. Projected New Salary

Projected local salary is:

```text
New Salary =
Current Salary × (1 + Recommended Increase)
```

The result is displayed using the employee/pay-range local currency.

---

# 24. Projected New Compa-Ratio

Projected compa-ratio is:

```text
New Compa-Ratio =
New Salary / Target Job Midpoint
```

This shows the employee's projected position relative to the midpoint of the proposed role.

---

# 25. Compa-Ratio Adjustment Indicator

The application displays an adjustment indicator when:

```text
Required Increase for 80% CR
>
Default Promotion Increase
```

When true, the app displays:

```text
80% compa-ratio floor adjustment applied
```

This makes it clear when the recommendation has been raised specifically to satisfy the CR floor.

---

# 26. Leadership Approval Flag

Recommended increases above 25% require additional review.

The visibility rule requires both:

1. Manager Decision = Nominate
2. Recommended Increase > 25%

```powerfx
With(
    {
        focal:
            LookUp(
                'Country Budgets',
                Country = varNomination.'Employee Snapshot'.Country &&
                'Program Cycle'.'Cycle Name' =
                    varNomination.'Program Cycle'.'Cycle Name',
                'Focal Budget %'
            ),
        newMid:
            LookUp(
                'Pay Ranges',
                Job.'Job Code' =
                    varNomination.'Employee Snapshot'.'Current Job'.'Next Job'.'Job Code'
                    &&
                'Comp Area Code' =
                    varNomination.'Employee Snapshot'.'Comp Area Code',
                'Mid Point'
            ),
        salary:
            varNomination.'Employee Snapshot'.'Annual Salary Local'
    },
    And(
        Text(frmNomination.Updates.'Manager Decision') = "Nominate",
        Max(
            focal * 1.5,
            Max(
                0,
                ((newMid * 0.8) / salary) - 1
            )
        ) > 0.25
    )
)
```

When true, the application displays:

```text
Leadership approval required — recommended increase exceeds 25%
```

The POC surfaces the exception rather than silently capping the recommendation.

---

# 27. Solution Packaging

The project is packaged as an unmanaged Microsoft Power Platform solution.

Current package:

```text
solution/
└── EarlyCareerProgressionManager_1_0_0_2.zip
```

The package contains:

- Canvas App
- Power Automate flows
- Dataverse schema
- Dataverse relationships
- Dataverse Choices
- Dataverse connection-reference configuration

The importing Power Platform environment must provide its own Dataverse connection.

Synthetic demonstration records are not embedded in the solution package.

See:

[Power Platform Solution](../solution/)

---

# 28. Current POC Tradeoffs

This project was intentionally scoped as a proof of concept.

## Authentication and Security

The manager selector is designed for demonstration purposes.

A production implementation would use:

- authenticated user context;
- Dataverse security roles;
- teams or business-unit access;
- server-side enforcement of manager population access.

---

## Program Cycle Configuration

The initialization flow currently references:

```text
2026 Q4 Early Career Progression
```

A production implementation would likely determine the active cycle through configuration rather than a hard-coded cycle name.

---

## Data Ingestion

The demonstration dataset was loaded using synthetic CSV imports.

A production implementation would use repeatable integration or dataflow logic with:

- stable business keys;
- alternate keys;
- upsert behavior;
- error handling;
- load reconciliation.

---

## Compensation Workflow

The compensation recommendation is advisory.

The POC does not implement:

- Compensation Reviewer approval;
- controlled recommendation overrides;
- formal Leadership approval routing;
- payroll integration.

---

## HR Advisor Workflow

The data model includes HR Advisor access concepts, but the full HR Advisor review experience is not implemented.

---

## Reporting

The model is structured to support reporting, but a dedicated Power BI dashboard is outside the current POC scope.

---

# 29. Key Technical Design Principles

## Preserve Source Snapshots

Promotion decisions should remain traceable to the employee data available at the time of the cycle.

## Separate Transactions from Source Data

Manager decisions belong in Nomination records rather than Employee Snapshot records.

## Model Progression Explicitly

Career progression should use maintained relationships instead of assuming sequential codes.

## Persist Important Calculations

TIG and eligibility results are stored in Dataverse so downstream applications do not need to reproduce the calculations.

## Surface Exceptions

The application allows justified business exceptions while making them visible for review.

## Separate Calculation from Approval

The POC calculates a recommendation but does not imply that the recommendation has been formally approved.

---

# 30. Repository Navigation

Return to the portfolio overview:

**[Main README](../README.md)**

Review the downloadable Power Platform package:

**[Power Platform Solution](../solution/)**
