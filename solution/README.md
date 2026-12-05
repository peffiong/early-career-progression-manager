# Power Platform Solution

This folder contains the unmanaged Microsoft Power Platform solution for the Early Career Progression Manager proof of concept.

## Package

[Download the Power Platform solution](EarlyCareerProgressionManager_1_0_0_2.zip)

The solution includes:

The solution includes:

- Early Career Progression Manager Canvas App
- Initialize Employee Snapshot References Power Automate flow
- Seed Cycle Nominations Power Automate flow
- Dataverse table schema
- Dataverse relationships and Choices
- Microsoft Dataverse connection reference

## Requirements

Importing and running the solution requires:

- access to Microsoft Power Platform;
- an environment with Microsoft Dataverse;
- permission to import unmanaged solutions;
- appropriate Power Apps / Power Platform licensing and permissions.

The solution does not include reusable credentials or connections. The importing environment must provide its own Microsoft Dataverse connection.

## Demo Data

Dataverse employee and reference-data records are not included in the solution package.

Synthetic demonstration data should be loaded separately before running the initialization and nomination-seeding flows.

The current initialization flows expect a Program Cycle named:

`2026 Q4 Early Career Progression`

## Important

This package is provided as a portfolio proof of concept and is not intended for production HR use.
