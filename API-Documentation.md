Certainly! Here's the updated **API Documentation** with your organization name **"GemQuest"** and the URLs updated accordingly:

---

# **API Documentation**

Welcome to the **GemQuest Backend API Documentation**. This guide provides detailed information about the available API endpoints, their usage, request and response formats, and authentication requirements. This documentation will help you integrate with the GemQuest backend services effectively.

---

## **Table of Contents**

1. [Overview](#overview)
2. [Authentication](#authentication)
   - [Register a New User](#register-a-new-user)
   - [User Login](#user-login)
   - [Get User Profile](#get-user-profile)
3. [HTTP Status Codes](#http-status-codes)
4. [Authentication and Authorization](#authentication-and-authorization)
   - [JWT Authentication](#jwt-authentication)
   - [Protected Routes](#protected-routes)
5. [Error Handling](#error-handling)
6. [Sample Code](#sample-code)
7. [Postman Collection](#postman-collection)
8. [Next Steps](#next-steps)
9. [Feedback](#feedback)

---

## **Overview**

The GemQuest Backend API allows clients to interact with the backend services of the GemQuest platform. The API is RESTful and uses JSON for request and response bodies. All endpoints are prefixed with `/auth` for authentication-related routes.

---

## **Authentication**


### **Register a New User**

**Endpoint:**

```
POST /auth/register
```

**Description:**

Registers a new user account in the system.

**Headers:**

- `Content-Type: application/json`

**Request Body:**

```json
{
  "username": "string",
  "password": "string"
}
```

- **`username`** (string): The desired username for the new account. Must be unique.
- **`password`** (string): The password for the new account. Will be hashed before storage.

**Response:**

- **Success (200 OK):**

  ```json
  {
    "message": "User registered successfully"
  }
  ```

- **Error Responses:**

  - **400 Bad Request**: Username already exists.

    ```json
    {
      "error": "User already exists"
    }
    ```

  - **500 Internal Server Error**: Registration failed due to server error.

    ```json
    {
      "error": "Registration failed"
    }
    ```

**Example Request:**

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
        "username": "john_doe",
        "password": "SecurePassword123!"
      }'
```

### **User Login**

**Endpoint:**

```
POST /auth/login
```

**Description:**

Authenticates a user and returns a JWT token upon successful login.

**Headers:**

- `Content-Type: application/json`

**Request Body:**

```json
{
  "username": "string",
  "password": "string"
}
```

- **`username`** (string): The username of the account.
- **`password`** (string): The password of the account.

**Response:**

- **Success (200 OK):**

  ```json
  {
    "token": "jwt_token_string"
  }
  ```

- **Error Responses:**

  - **401 Unauthorized**: Invalid username or password.

    ```json
    {
      "error": "Invalid username or password"
    }
    ```

  - **500 Internal Server Error**: Login failed due to server error.

    ```json
    {
      "error": "Login failed"
    }
    ```

**Example Request:**

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
        "username": "john_doe",
        "password": "SecurePassword123!"
      }'
```

**Example Successful Response:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### **Get User Profile**

**Endpoint:**

```
GET /auth/profile
```

**Description:**

Retrieves the authenticated user's profile information.

**Headers:**

- `Authorization: Bearer jwt_token_string`

**Authentication:**

- **Required**: Yes (JWT Token)

**Request Parameters:**

- None

**Response:**

- **Success (200 OK):**

  ```json
  {
    "id": 1,
    "username": "john_doe",
    "createdAt": "2023-10-01T12:34:56.789Z"
  }
  ```

- **Error Responses:**

  - **401 Unauthorized**: Missing or invalid JWT token.

    ```json
    {
      "error": "Unauthorized"
    }
    ```

  - **404 Not Found**: User not found.

    ```json
    {
      "error": "User not found"
    }
    ```

  - **500 Internal Server Error**: Unable to fetch profile.

    ```json
    {
      "error": "Unable to fetch profile"
    }
    ```

**Example Request:**

```bash
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

---

## **HTTP Status Codes**

The API uses standard HTTP status codes to indicate the success or failure of a request:

- **200 OK**: The request was successful.
- **201 Created**: A new resource was successfully created.
- **400 Bad Request**: The request was invalid or cannot be served.
- **401 Unauthorized**: Authentication failed or user is not authorized.
- **403 Forbidden**: The user does not have the necessary permissions.
- **404 Not Found**: The requested resource could not be found.
- **500 Internal Server Error**: An error occurred on the server.

---

## **Authentication and Authorization**

For detailed information on roles and permissions, refer to the [Permission Matrix](Permission-Matrix).

### **JWT Authentication**

The GemQuest Backend uses JSON Web Tokens (JWT) for authentication. After logging in, users receive a JWT token that must be included in the `Authorization` header of subsequent requests to protected endpoints.

**Header Format:**

```
Authorization: Bearer jwt_token_string
```

**Token Structure:**

The JWT token includes the following payload:

```json
{
  "userId": 1,
  "username": "john_doe",
  "iat": 1633092841,
  "exp": 1633179241
}
```

- **`userId`**: The unique identifier of the user.
- **`username`**: The username of the user.
- **`iat`**: Issued at timestamp.
- **`exp`**: Expiration timestamp.

### **Protected Routes**

Endpoints that require authentication will expect the JWT token in the `Authorization` header. If the token is missing, expired, or invalid, the server will respond with a `401 Unauthorized` status code.

---

## **Error Handling**

The API returns error responses in the following format:

```json
{
  "error": "Error message detailing what went wrong"
}
```

**Common Error Scenarios:**

- **Validation Errors**: Missing or invalid request parameters.
- **Authentication Errors**: Invalid credentials or missing JWT token.
- **Authorization Errors**: Insufficient permissions to access a resource.
- **Server Errors**: Unexpected errors on the server side.

---

## **Sample Code**

### **Node.js Example Using Axios**

```javascript
const axios = require('axios');

// Register a new user
async function registerUser() {
  try {
    const response = await axios.post('http://localhost:3000/auth/register', {
      username: 'john_doe',
      password: 'SecurePassword123!'
    });
    console.log(response.data);
  } catch (error) {
    console.error(error.response.data);
  }
}

// User login
async function loginUser() {
  try {
    const response = await axios.post('http://localhost:3000/auth/login', {
      username: 'john_doe',
      password: 'SecurePassword123!'
    });
    const token = response.data.token;
    console.log('JWT Token:', token);
    return token;
  } catch (error) {
    console.error(error.response.data);
  }
}

// Get user profile
async function getUserProfile(token) {
  try {
    const response = await axios.get('http://localhost:3000/auth/profile', {
      headers: {
        Authorization: `Bearer ${token}`
      }
    });
    console.log('User Profile:', response.data);
  } catch (error) {
    console.error(error.response.data);
  }
}

// Example usage
(async () => {
  await registerUser();
  const token = await loginUser();
  if (token) {
    await getUserProfile(token);
  }
})();
```

---

## **Postman Collection**

To simplify testing and integration, you can import the GemQuest API collection into Postman:

1. **Download the Collection:**

   - *(Provide a link to the Postman collection file if available)*

2. **Import into Postman:**

   - Open Postman.
   - Click on **Import**.
   - Select the downloaded collection file.
   - The collection will appear in your workspace.

3. **Set Environment Variables:**

   - **`baseUrl`**: Set this to `http://localhost:3000` or your server's URL.
   - **`jwtToken`**: After logging in, set this variable to your JWT token for authenticated requests.

---

## **Next Steps**

- **Explore Additional Endpoints**: *(Upcoming)* As new features are added, additional endpoints will be documented here.
- **Roles and Permissions**: *(Upcoming)* Implement role-based access control to manage permissions for different user roles.
- **Web3 Integration**: *(Upcoming)* Endpoints for interacting with the blockchain components will be added.

---

## **Feedback**

Your feedback is important to us. If you encounter issues or have suggestions for improving the API or documentation, please:

- **Open an Issue**: Report it on our [GitHub Issues](https://github.com/GemQuest/GemQuest-backend/issues) page.
- **Contact Us**: Reach out via email at [support@gemquest.com](mailto:support@gemquest.com).

---

**Thank you for using the GemQuest Backend API!**
