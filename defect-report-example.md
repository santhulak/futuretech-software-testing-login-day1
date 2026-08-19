# BUG_LOGIN_001 — Invalid Credentials Allow Dashboard Access

Defect ID: BUG_LOGIN_001
Title: Invalid credentials allow user to access dashboard.
Severity: Critical
Priority: High
Environment: Chrome / Windows
Module: Authentication / Login

Test Data:
Username: invaliduser
Password: WrongPassword

Steps to Reproduce:
1. Open Login page.
2. Enter invalid username.
3. Enter invalid password.
4. Click Login.

Expected Result:
Login should fail and an appropriate error message should be displayed.

Actual Result:
User is redirected to the dashboard.

Status: New

Business Impact:
An authentication failure could allow unauthorized access to protected functionality.
