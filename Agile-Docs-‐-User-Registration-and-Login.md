# User Registration and Login

## Initiative
As a user, I want to enhance my experience by adding a secure and efficient authentication system that allows me to register and login easily.

***

## Epic 1 - User Registration
As a new user, I want to create an account on the platform by providing my personal information, and having my information validated and corrected by the system. 

### User Story 1
**As a** new user,
**I want to** input my email address,
**so that** I can create an account with a unique ID.

**Acceptance Criteria**:
- Field to input email
  - Placeholder shows proper email format example ('example@email.com')
  - Must validate proper format (e.g. contains a domain)
  - Display error message for improper format
- Display error message for pre-existing email address
- Proper indication for acceptable email (e.g. a checkmark next to field)

### User Story 2
**As a** new user,
**I want to** create a password,
**so that** I can secure my account access.

**Acceptance Criteria**:
- Field for password
  - Validate proper format
  - minimum 8 characters long
  - Display error message for unacceptable password
- Confirmation field to double-check password
- Proper indication for acceptable password (e.g. a checkmark next to field)

### User Story 3
**As a** new user,
**I want to** accept terms and conditions,
**so that** I can proceed with my registration.

**Acceptance Criteria**:
- Checkbox must be present to accept terms and conditions
- Registration button should be disabled until checkbox is checked
- Link to terms and conditions is accessible and functional
  - link must open new tab, rather than redirecting current page

***

## Epic 2 - Login
As a registered user, I want the system to validate my registered information so I am able to login and access the platform

### User Story 1
**As a** registered user,
**I want to** log in using my email and password,
**so that** I can access my account.

**Acceptance Criteria**:
- Email and Password field
  - Check for proper format
  - Display error message 'Invalid email or password' if either is incorrect
- Success/fail message
- Prevent brute-force by including time out after 3 failed attempts
- Proper redirect upon success
- Account session must be persistent until log out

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
