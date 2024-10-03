# Getting Started

Bienvenue dans le guide de démarrage rapide de GemQuest Backend. Ce guide vous expliquera comment configurer et exécuter le backend localement, soit en utilisant **Docker**, soit sans Docker.

## Table des Matières

1. [Prérequis](#prérequis)
2. [Cloner le Répertoire](#cloner-le-répertoire)
3. [Configuration des Variables d'Environnement](#configuration-des-variables-denvironnement)
4. [Utilisation avec Docker](#utilisation-avec-docker)
    - [a. Construire et Démarrer les Services](#a-construire-et-démarrer-les-services)
    - [b. Appliquer les Migrations et Seeder la Base de Données](#b-appliquer-les-migrations-et-seeder-la-base-de-donnees)
    - [c. Accéder à l'Application](#c-acceder-a-lapplication)
5. [Utilisation sans Docker](#utilisation-sans-docker)
    - [a. Installer les Dépendances](#a-installer-les-dependances)
    - [b. Configurer PostgreSQL Localement](#b-configurer-postgresql-localement)
    - [c. Appliquer les Migrations et Seeder la Base de Données](#c-appliquer-les-migrations-et-seeder-la-base-de-donnees-1)
    - [d. Démarrer le Serveur de Développement](#d-demarrer-le-serveur-de-developpement)
6. [Exécuter les Tests (Optionnel)](#executer-les-tests-optionnel)
7. [Dépannage](#depotage)
8. [Résumé](#resume)

---

## Prérequis

Avant de commencer, assurez-vous d'avoir installé les éléments suivants sur votre machine :

- **[Docker](https://docs.docker.com/get-docker/)** & **[Docker Compose](https://docs.docker.com/compose/install/)**
- **[Git](https://git-scm.com/downloads)**
- **[Node.js](https://nodejs.org/en/download/)** (pour l'utilisation sans Docker)
- **[PostgreSQL](https://www.postgresql.org/download/)** (pour l'utilisation sans Docker)

---

## Cloner le Répertoire

Clonez le dépôt GitHub de GemQuest Backend et naviguez dans le répertoire du projet :

```bash
git clone https://github.com/votre-utilisateur/gemquest-backend.git
cd gemquest-backend
```

---

## Configuration des Variables d'Environnement

Le backend nécessite des variables d'environnement pour fonctionner correctement. Créez les fichiers `.env` nécessaires.

### a. Créer les Fichiers `.env`

- **Environnement de Production (`.env.production`)**

    ```env
    NODE_ENV=production
    DATABASE_URL=postgresql://postgres:4LUqOgI6yUNUlX22DHMb@db:5432/gemquest
    JWT_SECRET=your_jwt_secret
    GEMQUEST_ADMIN_PASS=your_admin_password
    PROJECT_URL=http://localhost:3000
    SMTP_HOST=smtp.yourprovider.com
    SMTP_PORT=465
    SMTP_SECURE=true
    SMTP_USER=your_email@yourprovider.com
    SMTP_PASS=your_smtp_password
    ```

- **Environnement de Développement (`.env.development`)**

    ```env
    NODE_ENV=development
    DATABASE_URL=postgresql://postgres:4LUqOgI6yUNUlX22DHMb@db:5432/gemquest
    JWT_SECRET=your_jwt_secret
    GEMQUEST_ADMIN_PASS=your_admin_password
    PROJECT_URL=http://localhost:3000
    SMTP_HOST=smtp.yourprovider.com
    SMTP_PORT=465
    SMTP_SECURE=true
    SMTP_USER=your_email@yourprovider.com
    SMTP_PASS=your_smtp_password
    ```

### b. Sécuriser les Variables d'Environnement

Assurez-vous que les fichiers `.env` sont **exclus** du contrôle de version en ajoutant les lignes suivantes à votre `.gitignore` :

```gitignore
# .gitignore
.env*
```

---

## Utilisation avec Docker

Docker simplifie le déploiement en conteneurisant l'application et ses dépendances.

### a. Construire et Démarrer les Services

1. **Construire et Démarrer les Containers**

    Dans le répertoire racine du projet, exécutez :

    ```bash
    docker-compose up --build
    ```

    - **Flags :**
      - `--build` : Reconstruit les images Docker.
      - `-d` : (Optionnel) Exécute les containers en mode détaché.

2. **Vérifier les Services**

    - **Application Backend :** Accessible sur [http://localhost:3000](http://localhost:3000)
    - **Base de Données PostgreSQL :** Accessible sur le port `5432`

### b. Appliquer les Migrations et Seeder la Base de Données

Après avoir démarré les services Docker, appliquez les migrations et seeders.

1. **Appliquer les Migrations**

    ```bash
    docker-compose exec app npm run migrate:dev
    ```

2. **Seeder la Base de Données**

    ```bash
    docker-compose exec app npm run seed
    ```

### c. Accéder à l'Application

L'application devrait maintenant être en cours d'exécution sur [http://localhost:3000](http://localhost:3000). Vous pouvez utiliser des outils comme **Postman** ou **Insomnia** pour interagir avec les endpoints API.

---

## Utilisation sans Docker

Si vous préférez exécuter l'application directement sur votre machine sans conteneurs Docker.

### a. Installer les Dépendances

Assurez-vous que Node.js est installé, puis installez les dépendances du projet :

```bash
npm install
```

### b. Configurer PostgreSQL Localement

1. **Installer PostgreSQL**

    Suivez les instructions d'installation pour votre système d'exploitation depuis [PostgreSQL Downloads](https://www.postgresql.org/download/).

2. **Créer la Base de Données**

    Connectez-vous à PostgreSQL et créez la base de données :

    ```sql
    CREATE DATABASE gemquest;
    ```

3. **Configurer les Variables d'Environnement**

    Assurez-vous que `DATABASE_URL` dans vos fichiers `.env.development` pointe vers votre instance PostgreSQL locale.

    Exemple :

    ```env
    DATABASE_URL=postgresql://postgres:4LUqOgI6yUNUlX22DHMb@localhost:5432/gemquest
    ```

### c. Appliquer les Migrations et Seeder la Base de Données

1. **Appliquer les Migrations**

    ```bash
    npm run migrate:dev
    ```

2. **Seeder la Base de Données**

    ```bash
    npm run seed
    ```

### d. Démarrer le Serveur de Développement

Lancez le serveur en mode développement :

```bash
npm run dev
```

L'application sera accessible sur [http://localhost:3000](http://localhost:3000).

---

## Exécuter les Tests (Optionnel)

Pour exécuter les tests et vérifier le bon fonctionnement de l'application :

```bash
npm run test
```

- **Options :**
  - `npm run test:watch` : Exécute les tests en mode veille.
  - `npm run test:coverage` : Génère un rapport de couverture des tests.

---

## Dépannage

### 1. **Erreur : Cannot find module 'plugins/authPlugin'**

**Cause :** Chemins d'importation incorrects dans `src/server.ts`.

**Solution :**

- **Utiliser des chemins relatifs dans les importations.**

    **Avant :**

    ```typescript
    import { authPlugin } from 'plugins/authPlugin';
    import { prismaPlugin } from 'plugins/prismaPlugin.';
    ```

    **Après :**

    ```typescript
    import authPlugin from './plugins/authPlugin';
    import prismaPlugin from './plugins/prismaPlugin';
    ```

- **Vérifier les exportations des plugins :**

    Assurez-vous que les plugins sont exportés par défaut.

    ```typescript
    // src/plugins/authPlugin.ts
    export default fp(async (server: FastifyInstance) => { /*...*/ });
    ```

### 2. **Erreur : ENOENT: no such file or directory, open 'dist/templates/welcome.hbs'**

**Cause :** Les fichiers `.hbs` ne sont pas copiés dans le dossier `dist/templates` lors du build.

**Solution :**

- **Vérifier le script de build dans `package.json` :**

    ```json
    "scripts": {
      "build": "tsc && cpx \"src/templates/**/*.hbs\" dist/templates/",
      // ... autres scripts
    }
    ```

- **Assurer que `cpx` est installé :**

    ```bash
    npm install --save-dev cpx
    ```

- **Exécuter le build :**

    ```bash
    npm run build
    ```

- **Vérifier la présence des templates :**

    ```bash
    ls dist/templates
    ```

### 3. **Erreur de Connexion à la Base de Données PostgreSQL**

**Cause :** Mauvaise configuration de `DATABASE_URL` ou service PostgreSQL non démarré.

**Solution :**

- **Vérifier les variables d'environnement :**

    Assurez-vous que `DATABASE_URL` est correctement configuré dans les fichiers `.env`.

- **Assurer que PostgreSQL est en cours d'exécution :**

    Si vous utilisez Docker, vérifiez que le service `db` est actif :

    ```bash
    docker-compose ps
    ```

- **Appliquer les Migrations :**

    ```bash
    npm run migrate:dev
    ```

### 4. **Problèmes de Configuration SMTP**

**Cause :** Informations d'identification SMTP incorrectes ou réseau bloqué.

**Solution :**

- **Vérifier les variables d'environnement SMTP :**

    Assurez-vous que `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, et `SMTP_PASS` sont correctement configurés dans les fichiers `.env`.

- **Tester la Connectivité SMTP :**

    Utilisez des outils comme **Mailtrap** pour tester la configuration SMTP sans envoyer d'emails réels.

- **Consulter les Logs de l'Application :**

    Vérifiez les logs pour des erreurs spécifiques liées à l'envoi d'emails.

---

## Résumé

Ce guide vous a montré comment configurer et exécuter le backend de GemQuest localement, que vous choisissiez d'utiliser Docker ou non. Voici un récapitulatif des étapes clés :

1. **Cloner le dépôt et installer les dépendances.**
2. **Configurer les variables d'environnement dans les fichiers `.env`.**
3. **Utiliser Docker pour conteneuriser l'application ou configurer PostgreSQL localement.**
4. **Appliquer les migrations et seeders pour initialiser la base de données.**
5. **Démarrer le serveur en mode production ou développement.**
6. **Exécuter les tests pour assurer la qualité du code.**
7. **Résoudre les problèmes courants en suivant la section Dépannage.**

Pour toute assistance supplémentaire ou pour signaler des problèmes, n'hésitez pas à ouvrir une issue sur le dépôt GitHub ou à contacter l'équipe de développement.

---

**Bon développement ! 🚀**