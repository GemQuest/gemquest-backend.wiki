# **Permission Matrix**

Welcome to the **GemQuest Permission Matrix** documentation. This page provides a comprehensive overview of the roles and permissions within the GemQuest platform. Understanding the permission matrix is crucial for implementing Role-Based Access Control (RBAC) and ensuring that users have appropriate access levels.

---

## **Table of Contents**

1. [Introduction](#introduction)
2. [Roles Overview](#roles-overview)
3. [Entities and Actions](#entities-and-actions)
4. [Permission Matrix](#permission-matrix)
   - [Super Administrator](#1-super-administrator-super-admin)
   - [Client Administrator](#2-client-administrator-client-admin)
   - [Staff Member](#3-staff-member)
   - [End User (Customer/Visitor)](#4-end-user-customervisitor)
   - [Developer](#5-developer)
   - [Support Staff](#6-support-staff)
   - [Marketing Manager](#7-marketing-manager)
   - [Auditor/Compliance Officer](#8-auditorcompliance-officer)
   - [Partner/Vendor](#9-partnervendor)
   - [Content Moderator](#10-content-moderator)
5. [Detailed Permissions Explanation](#detailed-permissions-explanation)
6. [Implementation Considerations](#implementation-considerations)
7. [Next Steps](#next-steps)
8. [Appendix](#appendix)
   - [Glossary](#glossary)

---

## **Introduction**

The permission matrix defines the access levels and permissions for various user roles within the GemQuest platform. By implementing Role-Based Access Control (RBAC), we ensure that users have the necessary permissions to perform their tasks while maintaining system security and integrity.

---

## **Roles Overview**

1. **Super Administrator (Super Admin)**
2. **Client Administrator (Client Admin)**
3. **Staff Member**
4. **End User (Customer/Visitor)**
5. **Developer**
6. **Support Staff**
7. **Marketing Manager**
8. **Auditor/Compliance Officer**
9. **Partner/Vendor**
10. **Content Moderator**

Each role is designed with specific responsibilities and permissions tailored to their needs within the platform.

---

## **Entities and Actions**

### **Entities**

The key entities within the GemQuest platform are:

1. **Users**
2. **Experiences**
3. **Rewards**
4. **NFTs**
5. **Settings**
6. **Reports and Analytics**
7. **Content**
8. **System Logs**
9. **Billing and Subscription**
10. **API Access**

### **Actions**

The actions that can be performed on these entities are:

- **Create (C)**
- **Read/View (R)**
- **Update/Edit (U)**
- **Delete (D)**
- **Manage (M)**
- **Execute (E)**

---

## **Permission Matrix**

Below is the permission matrix detailing the permissions for each role across the key entities.

### **1. Super Administrator (Super Admin)**

| **Entity**               | **Permissions**        |
|--------------------------|------------------------|
| **Users**                | C, R, U, D, M          |
| **Experiences**          | C, R, U, D, M          |
| **Rewards**              | C, R, U, D, M          |
| **NFTs**                 | C, R, U, D, M          |
| **Settings**             | C, R, U, D, M          |
| **Reports and Analytics**| R, U, D, M             |
| **Content**              | C, R, U, D, M          |
| **System Logs**          | R, D, M                |
| **Billing and Subscription** | C, R, U, D, M      |
| **API Access**           | C, R, U, D, M          |

**Responsibilities:**

- Full system oversight and management.
- Access to all functionalities, including global settings and billing.

---

### **2. Client Administrator (Client Admin)**

| **Entity**               | **Permissions**                  |
|--------------------------|----------------------------------|
| **Users (Organization)** | C, R, U, D, M                    |
| **Experiences**          | C, R, U, D                       |
| **Rewards**              | C, R, U, D                       |
| **NFTs**                 | C, R, U, D                       |
| **Settings**             | R, U (Client-specific)           |
| **Reports and Analytics**| R                                |
| **Content**              | C, R, U, D                       |
| **System Logs**          | R (Client-specific)              |
| **Billing and Subscription** | R, U                         |
| **API Access**           | C, R, U, D (Organization)        |

**Responsibilities:**

- Manages their organization's data and settings.
- Cannot access data from other organizations.

---

### **3. Staff Member**

| **Entity**               | **Permissions**                             |
|--------------------------|---------------------------------------------|
| **Users**                | R (Limited to necessary information)        |
| **Experiences**          | R, U (Operational tasks)                    |
| **Rewards**              | R, U (Issuing rewards)                      |
| **NFTs**                 | R (View assigned NFTs)                      |
| **Settings**             | R (Operational settings)                    |
| **Reports and Analytics**| R (Operational metrics)                     |
| **Content**              | R                                           |
| **System Logs**          | -                                           |
| **Billing and Subscription** | -                                       |
| **API Access**           | -                                           |

**Responsibilities:**

- Executes day-to-day operational tasks.
- Limited permissions to prevent unauthorized changes.

---

### **4. End User (Customer/Visitor)**

| **Entity**               | **Permissions**        |
|--------------------------|------------------------|
| **Users**                | R, U (Own profile)     |
| **Experiences**          | R, E (Participate)     |
| **Rewards**              | R (Own rewards)        |
| **NFTs**                 | R (Own NFTs)           |
| **Settings**             | U (Personal settings)  |
| **Reports and Analytics**| -                      |
| **Content**              | R (Public content)     |
| **System Logs**          | -                      |
| **Billing and Subscription** | -                  |
| **API Access**           | -                      |

**Responsibilities:**

- Engages with experiences and manages personal rewards.
- No access to administrative functionalities.

---

### **5. Developer**

| **Entity**               | **Permissions**                      |
|--------------------------|---------------------------------------|
| **Users**                | R (Test accounts)                     |
| **Experiences**          | C, R, U, D (Sandbox environment)      |
| **Rewards**              | C, R, U, D (Sandbox environment)      |
| **NFTs**                 | C, R, U, D (Sandbox environment)      |
| **Settings**             | R (Development settings)              |
| **Reports and Analytics**| R (Test data)                         |
| **Content**              | C, R, U, D (Sandbox environment)      |
| **System Logs**          | R (Development logs)                  |
| **Billing and Subscription** | -                                 |
| **API Access**           | C, R, U, D (Development keys)         |

**Responsibilities:**

- Works in development environments.
- Cannot affect production data.

---

### **6. Support Staff**

| **Entity**               | **Permissions**                      |
|--------------------------|---------------------------------------|
| **Users**                | R, U (Support actions)               |
| **Experiences**          | R                                     |
| **Rewards**              | R                                     |
| **NFTs**                 | R                                     |
| **Settings**             | R (For troubleshooting)               |
| **Reports and Analytics**| R (Support metrics)                   |
| **Content**              | R                                     |
| **System Logs**          | R (Relevant logs)                     |
| **Billing and Subscription** | -                                 |
| **API Access**           | -                                     |

**Responsibilities:**

- Assists users and resolves issues.
- Limited access to sensitive data.

---

### **7. Marketing Manager**

| **Entity**               | **Permissions**                      |
|--------------------------|---------------------------------------|
| **Users**                | R (Anonymized data)                  |
| **Experiences**          | C, R, U, D (Marketing campaigns)     |
| **Rewards**              | C, R, U, D (Promotional rewards)     |
| **NFTs**                 | R (Related to campaigns)             |
| **Settings**             | R, U (Marketing settings)            |
| **Reports and Analytics**| R (Marketing metrics)                |
| **Content**              | C, R, U, D                           |
| **System Logs**          | -                                     |
| **Billing and Subscription** | -                                 |
| **API Access**           | -                                     |

**Responsibilities:**

- Manages marketing campaigns and content.
- Access to analytics relevant to marketing efforts.

---

### **8. Auditor/Compliance Officer**

| **Entity**               | **Permissions**        |
|--------------------------|------------------------|
| **Users**                | R (Audit purposes)     |
| **Experiences**          | R                      |
| **Rewards**              | R                      |
| **NFTs**                 | R                      |
| **Settings**             | R                      |
| **Reports and Analytics**| R                      |
| **Content**              | R                      |
| **System Logs**          | R                      |
| **Billing and Subscription** | R                  |
| **API Access**           | R                      |

**Responsibilities:**

- Ensures compliance with regulations.
- Read-only access for auditing purposes.

---

### **9. Partner/Vendor**

| **Entity**               | **Permissions**                             |
|--------------------------|---------------------------------------------|
| **Users**                | R (Limited to necessary data)               |
| **Experiences**          | R (Related to partnership)                  |
| **Rewards**              | R, U (As per agreement)                     |
| **NFTs**                 | R, U (As per agreement)                     |
| **Settings**             | -                                           |
| **Reports and Analytics**| R (Relevant to partnership)                 |
| **Content**              | -                                           |
| **System Logs**          | -                                           |
| **Billing and Subscription** | -                                       |
| **API Access**           | R, U (As per agreement)                     |

**Responsibilities:**

- Collaborates based on partnership agreements.
- Access is scoped to necessary functionalities.

---

### **10. Content Moderator**

| **Entity**               | **Permissions**                      |
|--------------------------|---------------------------------------|
| **Users**                | R (Limited to moderation needs)      |
| **Experiences**          | R                                     |
| **Rewards**              | R                                     |
| **NFTs**                 | R                                     |
| **Settings**             | -                                     |
| **Reports and Analytics**| R (Moderation metrics)                |
| **Content**              | R, U, D (Moderate content)           |
| **System Logs**          | R (Content-related logs)              |
| **Billing and Subscription** | -                                 |
| **API Access**           | -                                     |

**Responsibilities:**

- Monitors and moderates user-generated content.
- Ensures adherence to community guidelines.

---

## **Detailed Permissions Explanation**

### **Actions Definitions**

- **Create (C):** Ability to create new instances of an entity.
- **Read/View (R):** Ability to view or retrieve information.
- **Update/Edit (U):** Ability to modify existing instances.
- **Delete (D):** Ability to remove instances.
- **Manage (M):** Full control over the entity, including assigning permissions.
- **Execute (E):** Ability to perform or participate in an activity.

### **Entities**

- **Users:** Accounts within the system.
- **Experiences:** Gamified activities available to end-users.
- **Rewards:** Incentives earned through participation.
- **NFTs:** Digital assets managed via blockchain technology.
- **Settings:** Configuration options within the platform.
- **Reports and Analytics:** Data and insights generated from system usage.
- **Content:** Marketing materials, announcements, and user-generated content.
- **System Logs:** Records of system activities and events.
- **Billing and Subscription:** Financial aspects of client accounts.
- **API Access:** Interfaces for integrating with other systems.

---

## **Implementation Considerations**

- **Role-Based Access Control (RBAC):** Implemented to assign permissions based on roles.
- **Least Privilege Principle:** Users have only the permissions necessary for their tasks.
- **Permission Groups:** Related permissions are grouped for easier management.
- **Custom Roles:** System allows for the creation of custom roles if needed.
- **Audit Logs:** All permission changes and access to sensitive data are logged.
- **Dynamic Permissions:** Permissions can be updated without code changes.

### **Security Measures**

- **Regular Audits:** Permissions are reviewed periodically.
- **Alerts:** Notifications are set up for suspicious activities.
- **Data Protection:** Sensitive information is secured, and access is monitored.

---

## **Next Steps**

- **Integration into the Backend:** Implement the permission matrix within the backend application using middleware or decorators to enforce access control.
- **Database Design:** Update the database schema to include roles and permissions.
- **API Endpoints:** Modify existing endpoints to check for appropriate permissions.
- **Testing:** Conduct thorough testing to ensure permissions are correctly enforced.
- **Documentation Updates:** Keep the documentation up-to-date with any changes in roles or permissions.

---

## **Appendix**

### **Glossary**

- **RBAC (Role-Based Access Control):** A method of regulating access based on the roles of individual users.
- **Least Privilege Principle:** A security concept where users are granted the minimum levels of access required.
- **CRUD Operations:** Acronym for Create, Read, Update, Delete actions.
- **NFT (Non-Fungible Token):** A unique digital asset stored on a blockchain.
- **API (Application Programming Interface):** A set of functions allowing applications to access data and interact with external software components.

---

## **Integration into the Wiki**

To integrate the Permission Matrix into the wiki effectively:

- **Add to Documentation Index:** Include a link to the Permission Matrix in the [Documentation Index](Home#documentation-index) on the Home page.

  ```markdown
  - **[Permission Matrix](Permission-Matrix)**: Detailed roles and permissions within the platform.
  ```

- **Cross-Reference in Relevant Sections:** Mention the Permission Matrix in sections like [API Documentation](API-Documentation) and [Development Guidelines](Development-Guidelines) where understanding roles and permissions is crucial.

- **Update Navigation Sidebar:** If you have a sidebar for navigation, add the Permission Matrix to it.

  ```markdown
  [Home](Home)
  [Getting Started](Getting-Started)
  [Project Structure](Project-Structure)
  [API Documentation](API-Documentation)
  [Permission Matrix](Permission-Matrix)
  [Development Guidelines](Development-Guidelines)
  [Testing](Testing)
  [Deployment](Deployment)
  [Troubleshooting](Troubleshooting)
  [Contribution Guidelines](Contribution-Guidelines)
  ```

- **Link in API Documentation:** In the [Authentication and Authorization](API-Documentation#authentication-and-authorization) section of the API documentation, reference the Permission Matrix for more details on roles.

  ```markdown
  For detailed information on roles and permissions, refer to the [Permission Matrix](Permission-Matrix).
  ```
