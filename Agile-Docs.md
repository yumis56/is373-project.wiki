# User Registration and Login

## Initiative
As a user, I want to enhance my experience by adding a secure and efficient authentication system that allows me to register and login easily.

## Epic - New User / User Registration
1. As a user, I want to create an account on the platform by providing my email and a password.
2. I want the system to validate my information and guide me if I enter something incorrectly so that I can fix any mistakes easily.

### User Story
**As a** new user,
**I want to** register for an account,
**so that** I can access the platform's features.

**Acceptance Criteria**:
- The registration form must include fields for email, password, confirm password, first name, and last name
  - **Names** must be valid format
    - Char minimum?
  - **Email** must have valid format
    - Email must not already be used
    - If email is already in use, send an error message
  - **Password** must have valid format
    - Char type, length, special characters, etc.
    - If the password doesn't meet the requirements, send error message and prompt user to change their password
    - Password confirmation field
      - 'Passwords do not match' field
  - **Success/Fail Message**

---

## Epic - Registered User / Login
1. I want the system to validate my registered information so I am able to login and access the platform
2. I want to be able to find the right page/guide

### User Story - Login
**As a** registered user,
**I want to** log in to my account,
**so that** I can access my personalized dashboard.

**Acceptance Criteria**:
- **Email** and **password** field
  - error message 'Invalid email or password' if any is incorrect
  - protect against brute force attack with attempt limit cooldown
- 'Forgot Password?' prompt
  - send email as long as format valid, security reasons do not check for existence
- Proper redirect
  - **success/fail message**
- Account session must be persistent until log-out

### User Story - Find Guide
**As a** registered user,
**I want to** find an a guide on Docker
**so that** I learn and find additional resources.

**Acceptance Criteria**:
- Readme includes link
- Readme link redirects to correct document
- Document plaintext title is "About Docker"
- Section includes "Set Up Docker"
- Images are visible
- Links are not broken
