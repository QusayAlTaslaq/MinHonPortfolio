# Project Summary

## What it is

A pnpm monorepo for an e-commerce platform and related tools. It includes a frontend app, a TypeScript API server, and shared libraries for API clients, database access, schemas, and integrations.

## Purpose

The project provides a full-stack e-commerce hub with a Vite React storefront, an Express/TypeScript backend, and reusable workspace packages.

## Key Technologies

- pnpm workspaces
- TypeScript
- Vite + React
- Tailwind CSS
- Radix UI
- React Query
- Zod
- Drizzle ORM
- Express
- pino logging

## Notable Packages

### Frontend

`@workspace/min-hon`

A Vite React app using Tailwind CSS, Radix UI components, React Query, and QR support through `qrcode.react`.

### Backend

`@workspace/api-server`

An Express/TypeScript server using Drizzle ORM, session authentication, bcryptjs, and shared validation schemas.

### Libraries

The `lib/` folder contains reusable packages for:

- API clients
- Zod schemas
- Database access
- OpenAI integrations

## Local Development Commands

```bash
pnpm install
pnpm --filter @workspace/min-hon dev
pnpm --filter @workspace/api-server dev
```
