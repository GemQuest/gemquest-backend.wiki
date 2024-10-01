# API Routes and Testing with Postman

Below is a comprehensive guide to all the routes in your project, along with instructions on how to test them using Postman. This guide includes:

- **Route Overviews**: HTTP method, URL path, description, required parameters, and authentication requirements.
- **Testing Instructions**: Step-by-step guidance on setting up Postman requests, including headers, authentication, and sample data.

---

## Table of Contents

1. [Authentication Routes (`/auth`)](#authentication-routes-auth)
   - [POST `/auth/register`](#1-post-authregister)
   - [GET `/auth/confirm-email`](#2-get-authconfirm-email)
   - [POST `/auth/login`](#3-post-authlogin)
   - [POST `/auth/request-password-reset`](#4-post-authrequest-password-reset)
   - [POST `/auth/set-password`](#5-post-authset-password)
2. [Collaborator Routes (`/collaborators`)](#collaborator-routes-collaborators)
   - [POST `/collaborators`](#1-post-collaborators)
   - [GET `/collaborators`](#2-get-collaborators)
3. [Experience Routes (`/experiences`)](#experience-routes-experiences)
   - [POST `/experiences`](#1-post-experiences)
   - [GET `/experiences`](#2-get-experiences)
   - [PUT `/experiences/:id`](#3-put-experiencesid)
   - [DELETE `/experiences/:id`](#4-delete-experiencesid)
4. [Testing with Postman](#testing-with-postman)
   - [Prerequisites](#prerequisites)
   - [1. Register a New User](#1-register-a-new-user)
   - [2. Confirm Email](#2-confirm-email)
   - [3. Login and Obtain JWT Token](#3-login-and-obtain-jwt-token)
   - [4. Use JWT Token in Authenticated Requests](#4-use-jwt-token-in-authenticated-requests)
   - [5. Testing Protected Routes](#5-testing-protected-routes)
   - [6. Request Password Reset](#6-request-password-reset)
   - [7. Set New Password](#7-set-new-password)
   - [8. Collaborator Routes](#8-collaborator-routes)
   - [9. Experience Routes](#9-experience-routes)

---

## Authentication Routes (`/auth`)

### 1. **POST** `/auth/register`

- **Description**: Register a new user and send a confirmation email.
- **Request Body** (JSON):

  ```json
  {
    "email": "user@example.com",
    "password": "SecurePassword123",
    "username": "username"
  }
  ```

- **Response**:
  - **201 Created**

    ```json
    {
      "message": "User registered successfully. Please check your email to confirm your account.",
      "user": {
        "id": 1,
        "email": "user@example.com",
        "username": "username",
        "role": "Collaborator",
        "createdAt": "2023-10-05T12:00:00.000Z"
      }
    }
    ```

- **Errors**:
  - **400 Bad Request**: If the user already exists.
  - **500 Internal Server Error**: If the confirmation email fails to send.

---

### 2. **GET** `/auth/confirm-email`

- **Description**: Confirm user's email using a confirmation token.
- **Query Parameters**:

  - `token` (string): The confirmation token sent via email.

- **Response**:
  - **200 OK**

    ```json
    {
      "message": "Email confirmed successfully"
    }
    ```

- **Errors**:
  - **400 Bad Request**: If token is missing, invalid, or expired.

---

### 3. **POST** `/auth/login`

- **Description**: Log in a user and return a JWT token.
- **Request Body** (JSON):

  ```json
  {
    "email": "user@example.com",
    "password": "SecurePassword123"
  }
  ```

- **Response**:
  - **200 OK**

    ```json
    {
      "token": "jwt_token_here"
    }
    ```

- **Errors**:
  - **401 Unauthorized**: If email or password is incorrect, or email is not confirmed.

---

### 4. **POST** `/auth/request-password-reset`

- **Description**: Request a password reset; sends an email with a reset token.
- **Request Body** (JSON):

  ```json
  {
    "email": "user@example.com"
  }
  ```

- **Response**:
  - **200 OK**

    ```json
    {
      "message": "If that email is registered, you will receive a password reset email shortly."
    }
    ```

- **Errors**:
  - **500 Internal Server Error**: If sending the email fails.

---

### 5. **POST** `/auth/set-password`

- **Description**: Set a new password using a reset token.
- **Request Body** (JSON):

  ```json
  {
    "token": "reset_token_here",
    "newPassword": "NewSecurePassword456"
  }
  ```

- **Response**:
  - **200 OK**

    ```json
    {
      "message": "Password has been reset successfully"
    }
    ```

- **Errors**:
  - **400 Bad Request**: If token or newPassword is missing, invalid, or expired.

---

## Collaborator Routes (`/collaborators`)

### 1. **POST** `/collaborators`

- **Description**: Create a new collaborator and send an invitation email.
- **Request Body** (JSON):

  ```json
  {
    "email": "collaborator@example.com",
    "clientId": 1,
    "role": "Contributor"
  }
  ```

- **Response**:
  - **200 OK**

    ```json
    {
      "id": 1,
      "role": "Contributor",
      "userId": 2,
      "clientId": 1
    }
    ```

- **Errors**:
  - **400 Bad Request**: If collaborator already exists for the client.

---

### 2. **GET** `/collaborators`

- **Description**: Fetch all collaborators with user and client details.
- **Response**:
  - **200 OK**

    ```json
    [
      {
        "id": 1,
        "role": "Contributor",
        "user": {
          "id": 2,
          "email": "collaborator@example.com",
          "username": "collaborator@example.com"
        },
        "client": {
          "id": 1,
          "name": "Client Name"
        }
      },
      {
        "id": 2,
        "role": "Manager",
        "user": {
          "id": 3,
          "email": "manager@example.com",
          "username": "manager@example.com"
        },
        "client": {
          "id": 1,
          "name": "Client Name"
        }
      }
    ]
    ```

---

## Experience Routes (`/experiences`)

### 1. **POST** `/experiences`

- **Description**: Create a new experience.
- **Authentication Required**: Yes
- **Authorization Required**: Roles `["Client Administrator", "Super Administrator"]`
- **Request Headers**:

  - `Authorization`: `Bearer jwt_token_here`

- **Request Body** (JSON):

  ```json
  {
    "name": "Experience Name",
    "description": "Description of the experience"
  }
  ```

- **Response**:
  - **201 Created**

    ```json
    {
      "id": 1,
      "name": "Experience Name",
      "description": "Description of the experience",
      "createdById": 1
    }
    ```

- **Errors**:
  - **401 Unauthorized**: If not authenticated.
  - **403 Forbidden**: If not authorized.

---

### 2. **GET** `/experiences`

- **Description**: Get all experiences.
- **Response**:
  - **200 OK**

    ```json
    [
      {
        "id": 1,
        "name": "Experience Name",
        "description": "Description of the experience"
      },
      {
        "id": 2,
        "name": "Another Experience",
        "description": "Another description"
      }
    ]
    ```

---

### 3. **PUT** `/experiences/:id`

- **Description**: Update an experience by ID.
- **Authentication Required**: Yes
- **Authorization Required**: Roles `["Client Administrator", "Super Administrator"]`
- **Request Headers**:

  - `Authorization`: `Bearer jwt_token_here`

- **URL Parameters**:

  - `id`: ID of the experience to update.

- **Request Body** (JSON):

  ```json
  {
    "name": "Updated Experience Name",
    "description": "Updated description"
  }
  ```

- **Response**:
  - **200 OK**

    ```json
    {
      "id": 1,
      "name": "Updated Experience Name",
      "description": "Updated description"
    }
    ```

- **Errors**:
  - **401 Unauthorized**: If not authenticated.
  - **403 Forbidden**: If not authorized.

---

### 4. **DELETE** `/experiences/:id`

- **Description**: Delete an experience by ID.
- **Authentication Required**: Yes
- **Authorization Required**: Roles `["Client Administrator", "Super Administrator"]`
- **Request Headers**:

  - `Authorization`: `Bearer jwt_token_here`

- **URL Parameters**:

  - `id`: ID of the experience to delete.

- **Response**:
  - **204 No Content**

- **Errors**:
  - **401 Unauthorized**: If not authenticated.
  - **403 Forbidden**: If not authorized.

---

## Testing with Postman

### Prerequisites

- **Postman Installed**: Download and install [Postman](https://www.postman.com/downloads/).
- **API Running**: Ensure your API server is running on `http://localhost:3000`.
- **Email Setup**: To test email functionalities, configure your SMTP settings correctly.

---

### 1. Register a New User

- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/register`
- **Headers**: `Content-Type: application/json`
- **Body**:

  ```json
  {
    "email": "user@example.com",
    "password": "SecurePassword123",
    "username": "username"
  }
  ```

- **Instructions**:
  1. Open Postman and create a new `POST` request.
  2. Set the URL to `http://localhost:3000/auth/register`.
  3. Under the **Headers** tab, add `Content-Type` as `application/json`.
  4. In the **Body** tab, select `raw` and `JSON` format.
  5. Paste the JSON body provided above.
  6. Click **Send**.
  7. Check the response for a success message.

- **Note**: An email will be sent to the provided address with a confirmation token.

---

### 2. Confirm Email

- **Method**: `GET`
- **URL**: `http://localhost:3000/auth/confirm-email?token=your_confirmation_token`

- **Instructions**:
  1. Retrieve the `token` from the confirmation email sent to you.
  2. Create a new `GET` request in Postman.
  3. Set the URL, replacing `your_confirmation_token` with the actual token.
  4. Click **Send**.
  5. Check for a success message in the response.

---

### 3. Login and Obtain JWT Token

- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/login`
- **Headers**: `Content-Type: application/json`
- **Body**:

  ```json
  {
    "email": "user@example.com",
    "password": "SecurePassword123"
  }
  ```

- **Instructions**:
  1. Create a new `POST` request.
  2. Set the URL to `http://localhost:3000/auth/login`.
  3. Set the headers and body as above.
  4. Click **Send**.
  5. Copy the `token` from the response.

---

### 4. Use JWT Token in Authenticated Requests

- **Adding Token to Headers**:
  - In subsequent requests that require authentication:
    - Under the **Headers** tab, add:
      - Key: `Authorization`
      - Value: `Bearer your_jwt_token`

- **Instructions**:
  1. For each protected route, include the `Authorization` header.
  2. Replace `your_jwt_token` with the token obtained from the login response.

---

### 5. Testing Protected Routes

#### Example: Create an Experience

- **Method**: `POST`
- **URL**: `http://localhost:3000/experiences`
- **Headers**:
  - `Content-Type`: `application/json`
  - `Authorization`: `Bearer your_jwt_token`
- **Body**:

  ```json
  {
    "name": "New Experience",
    "description": "Experience description"
  }
  ```

- **Instructions**:
  1. Create a new `POST` request.
  2. Set the URL to `http://localhost:3000/experiences`.
  3. Add the `Authorization` header with your token.
  4. Set the headers and body as above.
  5. Click **Send**.

- **Note**: Ensure the user has the required role (`Client Administrator` or `Super Administrator`).

---

### 6. Request Password Reset

- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/request-password-reset`
- **Headers**: `Content-Type: application/json`
- **Body**:

  ```json
  {
    "email": "user@example.com"
  }
  ```

- **Instructions**:
  1. Create a new `POST` request.
  2. Set the URL and headers as above.
  3. Click **Send**.
  4. Check your email for the reset token.

---

### 7. Set New Password

- **Method**: `POST`
- **URL**: `http://localhost:3000/auth/set-password`
- **Headers**: `Content-Type: application/json`
- **Body**:

  ```json
  {
    "token": "your_reset_token",
    "newPassword": "NewSecurePassword456"
  }
  ```

- **Instructions**:
  1. Retrieve the `token` from the password reset email.
  2. Create a new `POST` request.
  3. Set the URL and headers.
  4. Replace `your_reset_token` with the actual token.
  5. Click **Send**.

---

### 8. Collaborator Routes

#### Create a Collaborator

- **Method**: `POST`
- **URL**: `http://localhost:3000/collaborators`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:

  ```json
  {
    "email": "collaborator@example.com",
    "clientId": 1,
    "role": "Contributor"
  }
  ```

- **Instructions**:
  1. Create a new `POST` request.
  2. Set the URL, headers, and body.
  3. Click **Send**.
  4. Check the response for collaborator details.

#### Get All Collaborators

- **Method**: `GET`
- **URL**: `http://localhost:3000/collaborators`

- **Instructions**:
  1. Create a new `GET` request.
  2. Set the URL.
  3. Click **Send**.
  4. View the list of collaborators.

---

### 9. Experience Routes

#### Get All Experiences

- **Method**: `GET`
- **URL**: `http://localhost:3000/experiences`

- **Instructions**:
  1. Create a new `GET` request.
  2. Set the URL.
  3. Click **Send**.
  4. View the list of experiences.

#### Update an Experience

- **Method**: `PUT`
- **URL**: `http://localhost:3000/experiences/1` (replace `1` with the actual ID)
- **Headers**:
  - `Content-Type`: `application/json`
  - `Authorization`: `Bearer your_jwt_token`
- **Body**:

  ```json
  {
    "name": "Updated Experience Name",
    "description": "Updated description"
  }
  ```

- **Instructions**:
  1. Create a new `PUT` request.
  2. Set the URL, replacing `1` with the experience ID.
  3. Add headers and body as above.
  4. Click **Send**.

#### Delete an Experience

- **Method**: `DELETE`
- **URL**: `http://localhost:3000/experiences/1` (replace `1` with the actual ID)
- **Headers**:
  - `Authorization`: `Bearer your_jwt_token`

- **Instructions**:
  1. Create a new `DELETE` request.
  2. Set the URL, replacing `1` with the experience ID.
  3. Add the `Authorization` header.
  4. Click **Send**.

---

## Additional Notes

- **Authentication**:
  - Some routes require a valid JWT token.
  - Obtain the token by logging in and include it in the `Authorization` header as `Bearer your_jwt_token`.

- **Roles and Authorization**:
  - Certain routes require specific roles.
  - Ensure the user you're testing with has the necessary role.
  - Roles include `Collaborator`, `Client Administrator`, and `Super Administrator`.

- **Email Functionality**:
  - For routes that send emails (e.g., registration, password reset), ensure your SMTP settings are correctly configured.
  - If testing locally without email capabilities, consider mocking email sending functions.

- **Environment Variables**:
  - The base URL `http://localhost:3000` assumes your server is running locally on port `3000`.
  - Adjust the URLs if your server runs on a different port or host.

- **Data Persistence**:
  - Be aware that actions like creating or deleting resources affect your database.
  - Use a test database or reset your data as needed during testing.

- **Error Handling**:
  - Pay attention to error responses to understand what went wrong.
  - Common errors include missing parameters, invalid tokens, or insufficient permissions.

- **Postman Collections**:
  - Consider creating a Postman collection to save and organize your requests.
  - You can set up environment variables in Postman for tokens and base URLs.

---

## Conclusion

By following this guide, you should be able to test all the routes in your project using Postman. Ensure you handle authentication and authorization correctly and that your server is running and configured properly. Happy testing!