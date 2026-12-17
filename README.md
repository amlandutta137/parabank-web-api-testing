# ParaBank – Web Application & API Testing

## Project Overview

This project focuses on Manual Web Application Testing and API Testing of the ParaBank demo banking application.

The project includes browser-based functional testing of banking features and REST API testing using Postman. Test cases, execution results, and identified defects are documented and tracked using Microsoft Excel and Jira.

The existing ParaBank application and its API documentation (Swagger UI) were used as references for conducting the testing activities.

## Application Under Test

**Application:** ParaBank Demo Banking Application

**Application URL:**  
https://parabank.parasoft.com/parabank/index.htm

**API Documentation:**  
Existing ParaBank API Documentation (Swagger UI)  
https://parabank.parasoft.com/parabank/api-docs/index.html

*Note: The application and API documentation are pre-existing resources provided by ParaBank. They were used as references for this testing project.*

## Project Scope

### 1. API Testing – Postman

REST API testing was performed using Postman to validate banking-related API operations, request parameters, response data, and application behavior.

**API Test Scenarios:**

1. Get Customer Details
2. Create New Account
3. Get Customer Accounts
4. Get Account Details
5. Get Account Transactions
6. Transfer Funds
7. Bill Pay
8. Find Transactions

**Total API Test Cases:** 9  
**Passed:** 9  
**Failed:** 0

### 2. Web Application Testing – Manual Testing

Manual functional testing was performed through the browser to validate the application's banking workflows and form validations.

**Modules Covered:**

- Login and Logout
- Account Overview
- Account Details
- Account Selection
- New Account Opening
- Fund Transfer
- Bill Payment
- Transaction History
- Form Validation and Error Handling

**Total Web Test Cases:** 22  
**Passed:** 17  
**Failed:** 5

## Test Execution Summary

| Testing Type | Total | Passed | Failed |
|---|---:|---:|---:|
| API Testing | 9 | 9 | 0 |
| Web Application Testing | 22 | 17 | 5 |
| **Overall** | **31** | **26** | **5** |

## Defect Reporting and Tracking – Jira

A total of 5 defects were identified during web application testing.

The defects were documented with:

- Bug Title
- Related Test Case ID
- Steps to Reproduce
- Test Data
- Expected Result
- Actual Result
- Severity
- Jira Issue Key

All five defects were created in Jira and linked to their related testing tasks.

**Defect Status:** Open / Pending Developer Resolution

Retesting will be performed after the reported defects are fixed and an updated application build is available.

## Test Documentation – Microsoft Excel

The project test documentation is maintained in an Excel workbook containing five sheets:

1. API Test Cases
2. Web Test Cases
3. Bug Report
4. Test Execution Summary
5. Test Summary

The workbook contains test scenarios, test steps, test data, expected and actual results, execution status, and defect details.

## Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Postman | REST API Testing |
| Microsoft Excel | Test Case Documentation, Execution Results and Bug Reporting |
| Jira | Test Task Management and Defect Tracking |
| Web Browser | Manual Web Application Testing |
| Swagger UI | Reference for Existing API Documentation |

## Project Deliverables

- Postman API Test Collection
- API Test Case Documentation
- Web Application Test Case Documentation
- Test Execution Summary
- Bug Report
- Jira Task and Defect Tracking
- Testing Evidence Screenshots

## Project Files & Evidence

- [Postman API Testing Collection](./postman/ParaBank_API_Testing.postman_collection.json)
- [Test Documentation – Excel Workbook](./test-documentation/)
- [Detailed Bug Report](./bug-reports/Bug_Report.md)
- [Jira Task and Defect Tracking Documentation](./jira-documentation/)
- [Testing Evidence Screenshots](./screenshots/)

## Project Status

API testing, manual web application testing, test execution documentation, and Jira defect reporting have been completed.

Developer-side bug resolution and subsequent retesting are pending.

## Disclaimer

ParaBank is a demo banking application used for testing and learning purposes. This project demonstrates practical software testing activities. The application and APIs were not developed by the project author.
