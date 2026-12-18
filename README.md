# Assignment No. 3 – Bug Reporting

## Overview
This repository contains the bug reports and release notes for **Assignment No. 3 – Bug Reporting**. Five sample web applications were explored to identify functional, validation, UI/visual, and usability defects using a standard bug reporting format.

## Files Included
- **`Bug_Reporting_Assignment3_Final.xlsx`**: Excel workbook containing:
  - **Sheet 1 (`Bug Reports`)**: 18 documented bugs with Bug ID, Application, Module, Bug Type, Title/Summary, Description, Steps to Reproduce, Expected Result, Actual Result, Severity, Priority, Environment, Status, and Reported By.
  - **Sheet 2 (`Release Notes`)**: Automated summary counts (`COUNTA`/`COUNTIF`), high-severity issues, major functional problems, and overall quality observations.

## Applications Tested
1. [ParaBank](https://parabank.parasoft.com/parabank) (5 bugs)
2. [Buggy Cars Rating](https://buggy.justtestit.org/) (4 bugs)
3. [TutorialsNinja Demo](https://tutorialsninja.com/demo) (3 bugs)
4. [OrangeHRM Demo](https://opensource-demo.orangehrmlive.com/) (3 bugs)
5. [OpenCart Demo](https://demo.opencart.com/) (3 bugs)

## Bug Summary
| Metric | Count |
|---|---|
| Total Bugs Reported | 18 |
| Major Severity | 5 |
| Minor Severity | 10 |
| Cosmetic Severity | 3 |
| High Priority | 2 |

## High Severity Highlights
- **BUG-001 (ParaBank – Major):** Registration form accepts letters in the Phone field.
- **BUG-003 (ParaBank – Major):** Transfer Funds accepts negative dollar amounts.
- **BUG-004 (ParaBank – Major):** Bill Pay accepts negative payment amounts.
- **BUG-007 (Buggy Cars Rating – Major):** Profile Age field accepts negative and unrealistic numbers.
- **BUG-010 (TutorialsNinja Demo – Major):** Shopping Cart quantity update with negative numbers gives no clear error message.

## Test Environment
- **Browser:** Google Chrome
- **Operating System:** Windows 10
- **Date:** December 18, 2026
