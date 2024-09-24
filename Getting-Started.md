Here’s the updated **Getting Started** guide with the explanation of the `docker exec -it gemquest-postgres psql -U postgres` command:

---

# **Getting Started**

Welcome to the **GemQuest Backend** documentation! This guide will help you set up the GemQuest backend on your local machine for development and testing purposes.

---

## **Table of Contents**

1. [Prerequisites](#prerequisites)
2. [Installation Steps](#installation-steps)
   - [1. Clone the Repository](#1-clone-the-repository)
   - [2. Navigate to the Project Directory](#2-navigate-to-the-project-directory)
   - [3. Install Dependencies](#3-install-dependencies)
   - [4. Set Up Environment Variables](#4-set-up-environment-variables)
   - [5. Run Database Migrations](#5-run-database-migrations)
   - [6. Generate Prisma Client](#6-generate-prisma-client)
   - [7. Start the Development Server](#7-start-the-development-server)
   - [8. Verify the Server is Running](#8-verify-the-server-is-running)
3. [Using Docker (Optional)](#using-docker-optional)
   - [1. Build and Start the Containers](#1-build-and-start-the-containers)
   - [2. Access the PostgreSQL Database via Docker](#2-access-the-postgresql-database-via-docker)
   - [3. Stop the Containers](#3-stop-the-containers)
4. [Available Scripts](#available-scripts)
5. [Troubleshooting](#troubleshooting)
6. [Next Steps](#next-steps)

---

## **Prerequisites**

Before you begin, ensure you have the following software installed on your system:

- **Node.js**: Version 18.x
  - [Download Node.js](https://nodejs.org/en/download/)
- **npm**: Version 8.x (comes with Node.js)
- **PostgreSQL**: Version 13 or higher
  - [Download PostgreSQL](https://www.postgresql.org/download/)
- **Git**: For cloning the repository
  - [Download Git](https://git-scm.com/downloads)
- **Docker** and **Docker Compose** (Optional)
  - [Download Docker](https://www.docker.com/get-started)

---

## **Installation Steps**

### **1. Clone the Repository**

Clone the GemQuest-backend repository from GitHub:

```bash
git clone https://github.com/your-organization/GemQuest-backend.git
```

### **2. Navigate to the Project Directory**

Change your current directory to the project folder:

```bash
cd GemQuest-backend
```

### **3. Install Dependencies**

Install the required Node.js dependencies:

```bash
npm install
```

### **4. Set Up Environment Variables**

Copy the example environment file and rename it to `.env.development`:

```bash
cp .env.development.example .env.development
```

Open `.env.development` in your preferred text editor and update the environment variables as needed:

- **`JWT_SECRET`**: A secret key for JWT token signing (e.g., `your_jwt_secret`)
- **`DATABASE_URL`**: Your PostgreSQL connection string (e.g., `postgresql://username:password@localhost:5432/gemquest`)

Example `.env.development`:

```env
JWT_SECRET=your_jwt_secret
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/gemquest
```

### **5. Run Database Migrations**

Initialize the database and apply migrations using Prisma:

```bash
npm run migrate:dev
```

This command will create the necessary tables in your PostgreSQL database based on the Prisma schema.

### **6. Generate Prisma Client**

Generate the Prisma client to enable type-safe database access:

```bash
npm run generate
```

### **7. Start the Development Server**

Start the server in development mode:

```bash
npm run dev
```

The server should now be running at `http://localhost:3000`.

### **8. Verify the Server is Running**

You can test if the server is running by sending a request to one of the endpoints. For example, use `curl` or a tool like Postman to test the health check endpoint or the authentication endpoints.

---

## **Using Docker (Optional)**

If you prefer to use Docker and Docker Compose to run the application and the database, follow these steps:

### **1. Build and Start the Containers**

Ensure Docker is running on your machine, then execute:

```bash
docker-compose up --build
```

This command will build the Docker images and start the containers for both the application and the PostgreSQL database.

### **2. Access the PostgreSQL Database via Docker**

Once your PostgreSQL container is running, you can access the PostgreSQL command line interface inside the Docker container with the following command:

```bash
docker exec -it gemquest-postgres psql -U postgres
```

- **`docker exec -it`**: This command allows you to run commands inside a running Docker container.
- **`gemquest-postgres`**: This is the name of the PostgreSQL container defined in your `docker-compose.yml` file.
- **`psql -U postgres`**: This command opens the PostgreSQL shell as the `postgres` user.

Once inside the PostgreSQL shell, you can interact with the database, run SQL queries, or inspect the tables created by Prisma.

### **3. Stop the Containers**

To stop the running containers, press `CTRL+C` in the terminal where `docker-compose` is running, or execute:

```bash
docker-compose down
```

---

## **Available Scripts**

Here are some useful scripts defined in the `package.json` file:

- **Build the application**

  ```bash
  npm run build
  ```

- **Start the application in production mode**

  ```bash
  npm start
  ```

- **Run the application in development mode**

  ```bash
  npm run dev
  ```

- **Run database migrations**

  - Development:

    ```bash
    npm run migrate:dev
    ```

  - Production:

    ```bash
    npm run migrate:prod
    ```

- **Generate Prisma client**

  ```bash
  npm run generate
  ```

- **Run ESLint for code linting**

  ```bash
  npm run lint
  ```

- **Automatically fix linting issues**

  ```bash
  npm run lint:fix
  ```

- **Format code with Prettier**

  ```bash
  npm run format
  ```

---

## **Troubleshooting**

### **Common Issues**

- **Port Already in Use**

  If port `3000` is already in use, you can change the port in the `server.ts` file or stop the process occupying the port.

- **Database Connection Errors**

  - Ensure that your PostgreSQL server is running.
  - Verify that the `DATABASE_URL` in your `.env.development` file is correct.
  - Check that your database user has the necessary permissions.

- **Missing Dependencies**

  If you encounter errors about missing packages, ensure you've run:

  ```bash
  npm install
  ```

### **Getting Help**

- **Logs**

  Check the server logs in the terminal for error messages. The Fastify server is configured to output detailed logs during development.

- **Support**

  If you need assistance, please open an issue in the repository or contact the maintainers.

---

## **Next Steps**

- **Explore the API Endpoints**

  Refer to the [API Documentation](API-Documentation) to learn about the available endpoints and how to interact with them.

- **Set Up the Frontend**

  If you're working with the frontend components (e.g., `GemQuest-client-hub`), set them up to interact with the backend API.

- **Contribute to the Project**

  If you're interested in contributing, please read the [Contribution Guidelines](Contribution-Guidelines) for information on our development process.

---

## **Additional Information**

### **Project Structure Overview**

```
GemQuest-backend/
├── dist/                    # Compiled output folder
├── node_modules/            # Node.js modules
├── prisma/                  # Prisma schema and migrations
│   └── schema.prisma        # Prisma data model
├── src/                     # Source code
│   ├── @types/              # Custom type declarations
│   ├── plugins/             # Fastify plugins
│   ├── routes/              # Route handlers
│   ├── utils/               # Utility functions
│   └── server.ts            # Main server file
├── .env.development         # Environment variables for development
├── .env.production          # Environment variables for production
├── package.json             # NPM configuration
├── tsconfig.json            # TypeScript configuration
└── README.md                # Project documentation
```

### **Key Technologies**

- **Fastify**: Fast and low-overhead web framework for Node.js.
- **TypeScript**: Typed superset of JavaScript for better code quality.
- **Prisma**: Modern ORM (Object-Relational Mapping) for database interactions.
- **PostgreSQL**: Relational database for storing application data.
- **JWT**: JSON Web Tokens for authentication.
- **Docker**: Containerization platform for consistent environments.

---

## **Feedback**

Your feedback is valuable to us. If you have suggestions or encounter issues with this guide, please let us know by opening an issue in the repository.

---

**Thank you for contributing to GemQuest!**
