# MinHon Project

MinHon Project is a full-stack e-commerce platform built as a **pnpm monorepo**. It includes a modern React storefront, a TypeScript API server, and shared workspace libraries for API schemas, database access, and integrations.

## Project Overview

The project provides a complete e-commerce hub with:

- A Vite + React frontend application
- An Express + TypeScript backend API
- Shared libraries for API clients, schemas, database access, and integrations
- A scalable monorepo structure using pnpm workspaces

## Purpose

The purpose of this project is to build a structured full-stack e-commerce system where the frontend, backend, and reusable packages are managed together in one workspace. The project demonstrates practical experience with frontend development, backend APIs, shared TypeScript packages, and modern project organization.

## Tech Stack

- pnpm workspaces
- TypeScript
- Vite
- React
- Tailwind CSS
- Radix UI
- React Query
- Zod
- Express
- Drizzle ORM
- bcryptjs
- pino logging
- qrcode.react

## Main Packages

### Frontend

**`@workspace/min-hon`**

The frontend is a Vite React application. It uses Tailwind CSS, Radix UI components, React Query, and QR code support.

Main frontend responsibilities include:

- Storefront interface
- UI components
- Client-side user experience
- API communication
- QR code-related functionality

### Backend

**`@workspace/api-server`**

The backend is an Express and TypeScript API server. It uses Drizzle ORM, session authentication, bcryptjs, Zod validation, and pino logging.

Main backend responsibilities include:

- API routes
- Authentication logic
- Database access
- Request validation
- Server logging

### Shared Libraries

The `lib/` folder contains reusable packages, including:

- API client packages
- API schema validation
- Database utilities
- OpenAI integration packages

## How to Run Locally

Install dependencies:

```bash
pnpm install
```

Start the frontend:

```bash
pnpm --filter @workspace/min-hon dev
```

Start the backend:

```bash
pnpm --filter @workspace/api-server dev
```

## What I Learned

Through this project, I gained practical experience with:

- Organizing a full-stack monorepo
- Working with React and TypeScript
- Building reusable UI components
- Structuring frontend and backend code
- Connecting frontend features with backend APIs
- Using Zod for validation
- Working with Drizzle ORM
- Managing packages with pnpm workspaces
- Understanding how real-world projects are structured

## Portfolio Note

This project demonstrates my programming foundation, my ability to work with modern web technologies, and my readiness to learn new frameworks such as Flutter.

Although I do not yet have professional Flutter experience, this project shows that I can work with structured codebases, frontend logic, TypeScript, UI components, and full-stack application development.
