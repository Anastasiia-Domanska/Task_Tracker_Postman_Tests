# Task Tracker API Testing (Postman)

This project contains a **Postman collection** for testing the API of a Contact Management application. 
It covers CRUD operations for projects and tasks, as well as user authentication endpoints.

## Project Overview
The collection is structured into three main folders:

### 1. Projects
- **Positive Tests**
  - Create a new project with valid title and description.
  - Retrieve project by ID.
- **Negative Tests**
  - Attempt to create a project with an empty title or description.
  - Validate response status code `400`, error messages, and field-specific validation errors.

### 2. Tasks
- **Positive Tests**
  - Create a task with random title and description.
  - Retrieve a task by ID.
  - Delete a task.
  - Get all tasks for a project.
- **Negative Tests**
  - Currently empty, but can include invalid task creation scenarios.

### 3. Auth / Test Endpoints
- **Positive Tests**
  - Verify `ROLE_USER`, `ROLE_ADMIN`, and other roles.
  - Confirm response structure and status codes.
- **Negative Tests**
  - Unauthorized access attempts, checking `401 Unauthorized` responses and error messages.

## Features
- Automated API validation using **Postman test scripts**.
- Positive and negative testing scenarios for both projects and tasks.
- Randomized data generation for tasks (`title` and `description`).
- Validation of response status codes, JSON structure, headers, and execution time.
- Data-driven testing potential with environment variables:
  - `baseURL` – API base URL.
  - `taskId`, `randomTitle`, `randomDescription` – for dynamic data handling.
  - `userEmail`, `userPassword`, `confirmationCode` – for auth tests.

## Skills Demonstrated
- REST API testing with Postman
- Positive and negative test case creation
- Automated validation using JavaScript in Postman tests
- Data-driven testing using environment variables
- Error handling and validation testing
- Understanding of authorization and role-based access control
