# FutureTech Software Testing Real-World Simulation #001
## Login Application Test Case Design

Don't Just Learn Software Testing. Simulate the Job.

This Day 1 project simulates the work of a Junior QA Engineer testing a Login feature.

Business requirement:
The application should allow registered users to log in using a valid username and password. Invalid credentials must not authenticate the user and should produce an appropriate error message.

Login page:
- Username
- Password
- Login button
- Forgot Password

## Objectives
- Analyze requirements
- Design test scenarios
- Create positive and negative test cases
- Prepare test data
- Apply boundary testing
- Check UI and validation behavior
- Identify security-testing considerations
- Report defects
- Identify automation candidates

## Repository Structure

futuretech-software-testing-login-day1/
- README.md
- test-scenarios.csv
- test-cases.csv
- test-data.csv
- automation-candidates.csv
- test-execution-checklist.csv
- login-test-case-template.xlsx
- defect-report-example.md
- CONTRIBUTING.md
- .gitignore

## File Guide

test-scenarios.csv: high-level Login scenarios.

test-cases.csv: detailed cases with preconditions, data, steps, expected results, type, priority, severity and automation candidate.

test-data.csv: reusable valid, invalid, empty, boundary and special-character data.

automation-candidates.csv: cases suitable for later Selenium or Playwright automation.

test-execution-checklist.csv: manual execution tracker.

login-test-case-template.xlsx: professional test-case worksheet with Actual Result, Status, Tester, Execution Date and Defect ID fields.

defect-report-example.md: realistic authentication defect report.

## Test Scenario vs Test Case

Test Scenario = WHAT needs to be tested.

Example: Verify Login functionality.

Test Case = HOW it will be tested.

Example:
1. Open Login page.
2. Enter valid username.
3. Enter valid password.
4. Click Login.
5. Verify successful authentication.

## Testing Areas

Positive testing:
Valid credentials should result in successful authentication.

Negative testing:
Invalid credentials should be rejected.

Boundary testing:
If username length is 5–30 characters, test 4, 5, 6, 29, 30 and 31 characters.

UI testing:
Verify fields, labels, buttons, links, masking and usability.

Validation:
Verify empty fields, invalid formats, spaces, special characters and length limits.

Security awareness:
Verify invalid credentials cannot authenticate and that error responses do not unnecessarily expose sensitive authentication information.

## Professional Test Case Fields

Test Case ID
Test Scenario
Precondition
Test Data
Test Steps
Expected Result
Actual Result
Status
Test Type
Priority
Severity
Tester
Execution Date
Defect ID
Automation Candidate

## Sample Defect

BUG_LOGIN_001
Title: Invalid credentials allow user to access dashboard.
Severity: Critical
Priority: High
Expected: Login fails and an appropriate error message is displayed.
Actual: User is redirected to the dashboard.

See defect-report-example.md.

## Automation Candidates

Good future candidates include:
- Valid login
- Invalid username
- Invalid password
- Empty username
- Empty password
- Both fields empty
- Password masking
- Forgot Password navigation
- Login button behavior

These will be automated in later Selenium/Playwright projects.

## Practical Assignment

Create at least:
- 5 positive test cases
- 10 negative test cases
- 5 boundary/edge cases
- 5 UI/validation cases

Classify them as Functional, UI, Validation, Security, Regression or Automation Candidate.

## Series Roadmap

001 - Login Test Case Design
002 - Selenium Login Automation
003 - Page Object Model Framework
004 - Data-Driven Testing
005 - BDD Automation
006 - Playwright Automation
007 - API Testing
008 - CI/CD Test Automation

## Resources

Blog:
https://futuretech-simulation.com/blog/b/software-testing-login-test-case-design

GitHub:
https://github.com/santhulak/futuretech-software-testing-login-day1

## Final Takeaway

Professional software testing starts with requirement understanding, risk identification, test design, execution, defect reporting and automation planning.

Learn -> Simulate -> Test -> Automate -> Improve -> Share

FutureTech Simulation Academy
Don't Just Learn Technology. Simulate the Job.
