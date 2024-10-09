# User Registration and Login

## Initiative
As a user, I want to enhance my experience by adding a secure and efficient authentication system that allows me to register and login easily.

## Epic - User Registration
1. As a user, I want to create an account on the platform by providing my personal information, and having my information validated and corrected by the system. 

### User Story 1
**As a** new user,
**I want to** register for an account,
**so that** I can access the platform's features.

**Acceptance Criteria**:
- The registration form must include fields for email, password, confirm password, first name, and last name
  - **Names** must be valid format
    - The first and last names must be at least one character 
    - Send error messages if the field is not filled out
  - **Email** must have valid format
    - Email must not already be used
    - If email is already in use, send an error message
  - **Password** must have valid format
    - Char type, length, special characters, etc.
    - If the password doesn't meet the requirements, send error message and prompt user to change their password
    - Password confirmation field
      - 'Passwords do not match' field
  - **Success/Fail Message**

### User Story 2
**Acceptance Criteria**:

### User Story 3
**Acceptance Criteria**:

---

## Epic - Login
1. I want the system to validate my registered information so I am able to login and access the platform

### User Story 1
**As a** registered user,
**I want to** log in using my email and password,
**so that** I can access my account.

**Acceptance Criteria**:
- **Email** and **password** field
  - error message 'Invalid email or password' if any is incorrect
  - protect against brute force attack with attempt limit cooldown
- 'Forgot Password?' prompt
  - send email as long as format valid, security reasons do not check for existence
- Proper redirect
  - **success/fail message**
- Account session must be persistent until log-out


### User Story 2
**As a** registered user,
**I want to** reset my password,
**so that** I can regain access to my account.

**Acceptance Criteria**:
- "Forgot Password?" prompt is accessible to users
- Input email field is available
  - should check for format, not verify existence
- Confirmation message for email acceptance
  - regardless of if email exists
- Email should include proper link to reset password
- Field to enter new password
- Confirmation field for password
- Proper error messages displayed if relevant
  - Length, special characters
- Success message upon successful reset
- Proper redirect to login page, so that user may log in with their new password
  - DO NOT redirect to authenticated page until user logs in again with their new password
