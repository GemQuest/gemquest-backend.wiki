## **Database Models**

### **Introduction**

The database for the GemQuest backend is powered by PostgreSQL and managed using Prisma ORM. This wiki provides an overview of the main database models and explains how to verify the correct creation of tables and data within a Dockerized PostgreSQL instance.

### **Key Models**

#### **1. User Model**
The `User` model represents the users of the GemQuest platform. Each user has a role that determines their permissions and access within the system.

| Field       | Type      | Description                               |
|-------------|-----------|-------------------------------------------|
| `id`        | `Int`     | Primary key, auto-incremented.             |
| `username`  | `String`  | Unique username for the user.              |
| `email`     | `String`  | Unique email address for login and contact.|
| `password`  | `String`  | Hashed password for authentication.        |
| `roleId`    | `Int`     | Foreign key linked to the `Role` model.    |
| `createdAt` | `DateTime`| Timestamp when the user was created.       |

#### **2. Role Model**
The `Role` model defines the different types of users (e.g., Admin, Collaborator) in the system.

| Field    | Type      | Description                     |
|----------|-----------|---------------------------------|
| `id`     | `Int`     | Primary key, auto-incremented.   |
| `name`   | `String`  | Unique role name (e.g., Admin).  |
| `users`  | `User[]`  | List of users with this role.    |

#### **3. Client Model**
The `Client` model represents the companies or organizations that use the platform.

| Field           | Type      | Description                                   |
|-----------------|-----------|-----------------------------------------------|
| `id`            | `Int`     | Primary key, auto-incremented.                 |
| `name`          | `String`  | Unique name of the client organization.        |
| `ownerId`       | `Int`     | Foreign key linked to the `User` who owns the client. |
| `plan`          | `String`  | The subscription plan associated with the client. |
| `createdAt`     | `DateTime`| Timestamp when the client was created.         |

#### **4. Collaborator Model**
The `Collaborator` model links a user to a client, representing a user collaborating within a specific organization.

| Field      | Type      | Description                                         |
|------------|-----------|-----------------------------------------------------|
| `id`       | `Int`     | Primary key, auto-incremented.                       |
| `userId`   | `Int`     | Foreign key linked to the `User` who is the collaborator. |
| `clientId` | `Int`     | Foreign key linked to the `Client` organization.     |
| `role`     | `String`  | The role of the collaborator within the client organization. |
| `createdAt`| `DateTime`| Timestamp when the collaborator was added.           |

---

### **Configuration with Docker**

To make the database setup and verification easier, GemQuest uses Docker to run a PostgreSQL container. Here’s a step-by-step guide to ensure your tables are created and data is correctly populated after running your Prisma migrations.

#### **Step 1: Running PostgreSQL in Docker**

If you're using Docker, make sure that your PostgreSQL container is running. The setup typically looks like this in your `docker-compose.yml` file:

```yaml
version: '3.8'
services:
  app:
    ...
  db:
    image: postgres:13
    container_name: gemquest-postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: your_password
      POSTGRES_DB: gemquest
    ports:
      - "5432:5432"
```

You can start the PostgreSQL container using:

```bash
docker-compose up -d
```

#### **Step 2: Running Migrations**

Once PostgreSQL is running, apply your Prisma migrations:

```bash
npx prisma migrate dev --name init
```

This will create the necessary tables based on your schema defined in `schema.prisma`.

#### **Step 3: Verification in PostgreSQL**

After running your migrations, you can verify that the tables were successfully created in PostgreSQL using the following steps:

1. **Connect to PostgreSQL in Docker:**

   Run the following command to access the PostgreSQL container:

   ```bash
   docker exec -it gemquest-postgres psql -U postgres
   ```

2. **Connect to the `gemquest` database:**

   Once inside the PostgreSQL session, connect to the `gemquest` database:

   ```sql
   \c gemquest
   ```

3. **List the tables to verify that the migrations worked:**

   Use the following command to list all tables:

   ```sql
   \d
   ```

   You should see tables like `User`, `Role`, `Client`, and `Collaborator`, based on your schema.

4. **View data in the `User` table (if applicable):**

   To check the data in the `User` table (for example, the first admin user):

   ```sql
   SELECT * FROM "User";
   ```

   This will display all the users currently stored in the database.

---

### **Summary**

By following the steps above, you can ensure your database is correctly configured with Docker and verify that your tables and data are correctly set up after running Prisma migrations. If you encounter any issues, check your Docker logs and ensure that the environment variables are correctly set.

Let me know if you need any further clarifications or adjustments!