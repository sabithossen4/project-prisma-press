# Prisma Press

A REST API built with Express, TypeScript, Prisma ORM, and PostgreSQL. The project currently includes user registration and login endpoints, password hashing, and a one-to-one user profile model.

## Features

- Express 5 application written in TypeScript
- PostgreSQL access through Prisma ORM and the `pg` driver adapter
- Modular route, controller, and service structure
- User registration with bcrypt password hashing
- User login endpoint with JWT-based authentication logic
- One-to-one relationship between users and profiles
- Role and account status enums

## Tech Stack

- **Runtime:** Node.js
- **Language:** TypeScript
- **Web framework:** Express
- **Database:** PostgreSQL
- **ORM:** Prisma ORM 7
- **Authentication:** bcryptjs and jsonwebtoken

## Prerequisites

- Node.js and npm
- A running PostgreSQL database

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root. Use `.env.example` as a starting point and provide your PostgreSQL connection string and application settings. The app reads `PORT`, `APP_URL`, `DATABASE_URL`, `BCRYPT_SALT_ROUNDS`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `JWT_ACCESS_EXPIRES_IN`, and `JWT_REFRESH_EXPIRES_IN`.

3. Generate the Prisma Client and apply the existing migrations:

   ```bash
   npx prisma generate
   npx prisma migrate deploy
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

The server uses the configured `PORT` (5000 in the example environment). The root route is available at `GET /`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the server with `tsx` watch mode |
| `npm run build` | Compile the TypeScript project |
| `npm start` | Start the compiled server |

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Basic server response |
| `POST` | `/api/users/register` | Register a user |
| `POST` | `/api/auth/login` | Log in a user |

## Project Structure

```text
prisma/
  migrations/      Database migration history
  schema/          Prisma schema files
src/
  config/          Application configuration
  lib/             Prisma client setup
  modules/
    auth/          Authentication routes, controllers, and services
    user/          User routes, controllers, and services
  utils/           Shared response and async-handler utilities
  app.ts           Express application and route registration
  server.ts        Server entry point
```

## Notes

- Prisma schema files are split across `prisma/schema/`.
- The current API provides registration and login; a complete user CRUD API is not implemented.
- The server's startup database connection check is currently commented out.
