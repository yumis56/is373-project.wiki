# User Registration and Login

## Initiative
Implement user registration and login system.
- This initiative aims to enhance user experience by implementing user registration and login through a secure and efficient authentication system.

## Epic
1. Create a system that allows users to create an account on the platform by providing an email and a password.
2. Include functionality in the user registration to validate the users' input and handle invalid inputs
3. Create a system that allows users to log in to the platform by using an authentication method

## User Stories

### User Story 1: User Registration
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

### User Story 2: User Login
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
