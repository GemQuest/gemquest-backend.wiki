

# **GemQuest Backend Documentation**

Welcome to the **GemQuest Backend** wiki! This documentation provides all the information you need to understand, set up, and contribute to the GemQuest backend project.

---

## **Overview**

**GemQuest** is a SaaS solution designed to gamify wait times for large groups such as amusement parks, festivals, advertisers, and hypermarket chains. By integrating both Web2 (traditional backend services) and Web3 (blockchain-based smart contracts) components, GemQuest offers a unique and engaging experience for users.

The backend of GemQuest is built using **Node.js** with the **Fastify** framework and leverages **TypeScript** for robust type safety. **Prisma ORM** is used for database management with **PostgreSQL**, and authentication is handled via **JSON Web Tokens (JWT)**.

---

## **Key Features**

- **User Authentication and Authorization**: Secure user registration and login with JWT authentication and role-based access control.
- **Scalable Architecture**: Built with Fastify for high performance and scalability.
- **Database Integration**: Utilizes Prisma ORM for seamless interaction with PostgreSQL databases.
- **Extensible Plugin System**: Modular design using Fastify plugins for easy extension.
- **Docker Support**: Containerization with Docker and Docker Compose for consistent deployment.
- **Web3 Ready**: *(Upcoming)* Integration with Solana blockchain for NFT management.

---

## **Getting Started**

To get started with the GemQuest backend, visit the [Getting Started](Getting-Started) page for detailed instructions on setting up your development environment, installing dependencies, and running the application.

---

## **Documentation Index**

- **[Getting Started](Getting-Started)**: Setup instructions and installation guide.
- **[Project Structure](Project-Structure)**: Overview of the codebase and directory layout.
- **[API Documentation](API-Documentation)**: Detailed information on available API endpoints.
- **[Permission Matrix](Permission-Matrix)**: Detailed roles and permissions within the platform.
- **[Database Models](Database-Models)**: Information about the Prisma data models and relationships.
- **[Development Guidelines](Development-Guidelines)**: Coding standards, commit conventions, and contribution guidelines.
- **[Testing](Testing)**: Instructions on running tests and writing new ones.
- **[Deployment](Deployment)**: Information on deploying the application using Docker and other methods.
- **[Troubleshooting](Troubleshooting)**: Solutions to common issues and FAQs.
- **[Contribution Guidelines](Contribution-Guidelines)**: How to contribute to the project.
- **[Additional Resources](Additional-Resources)**: Links to external documentation and tools.

---

## **Project Structure**

Here's an overview of the repository structure:

```
GemQuest-backend/
├── dist/                    # Compiled JavaScript output
├── node_modules/            # Node.js modules
├── prisma/                  # Prisma schema and migrations
│   └── schema.prisma        # Prisma data model
├── src/                     # Source code
│   ├── @types/              # Custom TypeScript type declarations
│   ├── plugins/             # Fastify plugins
│   ├── routes/              # Route handlers
│   ├── utils/               # Utility functions
│   └── server.ts            # Main server file
├── .env.development         # Development environment variables
├── .env.production          # Production environment variables
├── package.json             # NPM configuration
├── tsconfig.json            # TypeScript compiler configuration
└── README.md                # Project documentation
```

For a detailed explanation, see [Project Structure](Project-Structure).

---

## **Technologies Used**

- **Node.js**
- **Fastify**
- **TypeScript**
- **Prisma ORM**
- **PostgreSQL**
- **JWT (JSON Web Tokens)**
- **bcryptjs**
- **Docker**

---

## **Contributing**

We welcome contributions from developers of all skill levels. To get started, please read our [Contribution Guidelines](Contribution-Guidelines). Here you'll find information on our coding standards, branching strategy, and how to submit pull requests.

---

## **Community and Support**

- **Issues**: Report bugs or request features via [GitHub Issues](https://github.com/GemQuest/GemQuest-backend/issues).
- **Discussions**: Engage with the community on [GitHub Discussions](https://github.com/GemQuest/GemQuest-backend/discussions).
- **Contact**: Reach out to the maintainers at [support@gemquest.com](mailto:support@gemquest.com).

---

## **License**

This project is licensed under the [Apache License 2.0](https://github.com/GemQuest/gemquest-backend?tab=Apache-2.0-1-ov-file).

---

## **Acknowledgments**

We thank all our contributors and the open-source community for their invaluable support.

---

**Happy Coding!**
