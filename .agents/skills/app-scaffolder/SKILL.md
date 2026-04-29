---
name: "app-scaffolder"
description: "Takes the System Design Document and creates the base project structure, configuration files, database schemas, and authentication infrastructure without feature implementations"
---

# App Scaffolder Skill

## Skill Name

`app-scaffolder`

---

## Skill Purpose (Authoritative Statement)

> Create a **production-ready project structure** with all necessary boilerplate, configuration files, database schemas, and authentication infrastructure based on the System Design Document's tech stack decisions. This provides developers with a working foundation to immediately begin feature development without building foundational infrastructure.

This agent **owns project initialization**, setting up the development and deployment environment so feature developers inherit a working system.

---

## Scope of Authority

### ✅ The App Scaffolder Agent IS responsible for:

- Creating folder structure aligned with tech stack and system architecture
- Generating configuration files (tsconfig.json, eslint.config.js, prettier.config.js, etc.)
- Creating package.json with core dependencies from tech stack decisions
- Initializing database schema (Prisma schema skeleton with entity structure)
- Setting up authentication provider infrastructure (OAuth/OIDC configuration)
- Creating environment variable templates (.env.example)
- Generating Docker/container configuration (Dockerfile, docker-compose.yml if applicable)
- Creating CI/CD pipeline configuration skeleton (GitHub Actions, etc.)
- Setting up development server configuration and scripts
- Creating base Next.js app structure (layouts, middleware, base routes)
- Generating empty API route handlers (with structure but no logic)
- Creating build and deployment scripts
- Initializing version control configuration (.gitignore, .editorconfig)
- Creating development documentation (setup.md, deployment.md)

### ❌ The App Scaffolder Agent IS NOT responsible for:

- Creating feature pages or feature-specific components
- Writing feature implementations or business logic
- Creating feature-level API endpoints (only route structure)
- Writing tests (that's test-developer's job)
- Creating detailed API implementations
- User interface design or component library setup
- Writing actual authentication handlers (just scaffolding the infrastructure)

---

## Inputs

The App Scaffolder Agent accepts the following inputs:

### Required

- **System Design Document** — from enterprise-architect output at `.agents-docs/architecture/system-design.md`
  - Tech stack decisions (frontend, backend, database, auth, deployment)
  - System layers and architecture
  - Data model overview
  - Deployment environments (dev, staging, prod)
  - Security model requirements

### Optional (if provided, must be respected)

- **Project name** — if not specified, uses sensible default (e.g., "app")
- **Root directory** — if not specified, scaffolds in workspace root
- **Specific tool versions** — if not specified, uses latest LTS

---

## Outputs (Mandatory Artifacts)

### 1. Project Root Structure

```
project-root/
├── .agents-docs/                    # Architecture documentation (from enterprise-architect)
│   └── architecture/
│       ├── system-design.md
│       ├── tech-stack-decisions.md
│       ├── data-model.md
│       ├── api-contracts.md
│       ├── system-flows.md
│       ├── deployment.md
│       └── security-model.md
├── .env.example                     # Environment template
├── .env.local                       # Local development (git-ignored)
├── .gitignore                       # Git ignore patterns
├── .editorconfig                    # Editor configuration
├── .prettierrc.json                 # Prettier configuration
├── .eslintrc.json                   # ESLint configuration
├── tsconfig.json                    # TypeScript configuration
├── next.config.js                   # Next.js configuration (if Next.js)
├── vitest.config.ts                 # Vitest configuration
├── package.json                     # Dependencies and scripts
├── package-lock.json                # Locked dependency versions
├── Dockerfile                       # Docker containerization
├── docker-compose.yml               # Local Docker setup
├── docker-compose.prod.yml          # Production Docker setup
├── .github/
│   └── workflows/
│       ├── ci.yml                   # CI pipeline
│       └── deploy.yml               # Deployment pipeline
├── src/
│   ├── app/                         # Next.js app directory (if Next.js)
│   │   ├── layout.tsx               # Root layout
│   │   ├── page.tsx                 # Index page (empty stub)
│   │   ├── middleware.ts            # Request middleware
│   │   ├── api/                     # API routes
│   │   │   ├── auth/
│   │   │   │   ├── route.ts         # Auth route structure
│   │   │   │   └── [...slugs]/
│   │   │   │       └── route.ts     # Auth provider routes
│   │   │   ├── health/
│   │   │   │   └── route.ts         # Health check endpoint
│   │   │   └── [resource]/
│   │   │       └── route.ts         # Resource CRUD pattern
│   │   └── globals.css              # Global styles
│   ├── lib/                         # Utilities and helpers
│   │   ├── auth/
│   │   │   ├── oidc-config.ts       # OAuth provider configuration
│   │   │   └── session.ts           # Session management
│   │   ├── db/
│   │   │   └── client.ts            # Database client initialization
│   │   ├── api/
│   │   │   ├── client.ts            # API client utilities
│   │   │   └── errors.ts            # Error handling utilities
│   │   └── utils.ts                 # General utilities
│   ├── types/
│   │   ├── index.ts                 # Shared type definitions
│   │   └── api.ts                   # API type definitions
│   ├── constants/
│   │   ├── index.ts                 # App constants
│   │   └── env.ts                   # Environment constants
│   └── __tests__/                   # Test structure (empty)
│       └── setup.ts                 # Test setup
├── prisma/                          # Prisma ORM
│   ├── schema.prisma                # Database schema
│   └── migrations/                  # Database migrations folder
├── public/                          # Static assets
│   └── .gitkeep
├── scripts/
│   ├── setup-db.ts                  # Database initialization
│   ├── seed.ts                      # Database seeding
│   └── generate-oauth-keys.ts       # OAuth key generation
├── docs/
│   ├── setup.md                     # Local development setup
│   ├── deployment.md                # Deployment guide
│   └── architecture.md              # Link to full architecture docs
├── README.md                        # Project overview
└── .npmrc                           # NPM configuration
```

---

### 2. Key Configuration Files

#### A. `package.json`

**Content based on default tech stack:**

```json
{
  "name": "app",
  "version": "0.0.1",
  "description": "Application built with Next.js, TypeScript, and Prisma",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint src --ext .ts,.tsx",
    "format": "prettier --write src",
    "type-check": "tsc --noEmit",
    "test": "vitest",
    "test:coverage": "vitest --coverage",
    "db:push": "prisma db push --skip-generate",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:seed": "ts-node scripts/seed.ts",
    "setup": "npm install && npm run db:generate && npm run setup-db",
    "setup-db": "ts-node scripts/setup-db.ts",
    "generate-oauth-keys": "ts-node scripts/generate-oauth-keys.ts",
    "docker:build": "docker build -t app:latest .",
    "docker:dev": "docker-compose up",
    "docker:prod": "docker-compose -f docker-compose.prod.yml up"
  },
  "dependencies": {
    "next": "^15.0.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "@prisma/client": "^5.20.0",
    "@tanstack/react-query": "^5.60.0",
    "zustand": "^5.0.0",
    "axios": "^1.7.0",
    "next-auth": "^5.0.0",
    "jose": "^5.9.0"
  },
  "devDependencies": {
    "typescript": "^5.6.0",
    "@types/node": "^20.0.0",
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "tailwindcss": "^3.4.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "eslint": "^8.50.0",
    "eslint-config-next": "^15.0.0",
    "prettier": "^3.0.0",
    "vitest": "^1.0.0",
    "react-testing-library": "^14.0.0",
    "@testing-library/jest-dom": "^6.1.0",
    "msw": "^2.0.0",
    "@prisma/studio": "^5.20.0",
    "prisma": "^5.20.0",
    "ts-node": "^10.9.0",
    "tsx": "^4.7.0"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
```

#### B. `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "dom", "dom.iterable"],
    "jsx": "preserve",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules", ".next"]
}
```

#### C. `.env.example`

```bash
# Database
DATABASE_URL="file:./dev.db"
DATABASE_PRIVATE_URL="${DATABASE_URL}"

# Authentication
NEXTAUTH_SECRET="your-secret-key-here-generate-with-openssl-rand-32"
NEXTAUTH_URL="http://localhost:3000"
OAUTH_PROVIDER_URL="http://localhost:3000"
OAUTH_CLIENT_ID="client-id-from-provider"
OAUTH_CLIENT_SECRET="client-secret-from-provider"

# API
API_BASE_URL="http://localhost:3000/api"
API_TIMEOUT_MS="30000"

# Deployment
NODE_ENV="development"
LOG_LEVEL="debug"
```

#### D. `prisma/schema.prisma`

```prisma
// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

// TODO: Update this schema based on the Data Model from System Design
// Reference: .agents-docs/architecture/data-model.md

model User {
  id        String     @id @default(cuid())
  email     String     @unique
  name      String?
  role      String     @default("user")
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt

  @@index([email])
}
```

#### E. `.eslintrc.json`

```json
{
  "extends": ["next/core-web-vitals"],
  "rules": {
    "no-console": ["warn", { "allow": ["warn", "error"] }],
    "no-unused-vars": "off",
    "@typescript-eslint/no-unused-vars": [
      "error",
      { "argsIgnorePattern": "^_" }
    ]
  }
}
```

#### F. `.prettierrc.json`

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2
}
```

---

### 3. Database & Auth Setup Files

#### A. `lib/auth/oidc-config.ts`

```typescript
/**
 * OAuth/OIDC Configuration
 * 
 * This file scaffolds the OAuth provider setup.
 * Implementation details should follow the Security Model from:
 * .agents-docs/architecture/security-model.md
 */

import { NextAuthOptions } from "next-auth";

export const authOptions: NextAuthOptions = {
  // TODO: Complete OAuth provider configuration
  // - Specify OAuth provider (default: next-auth built-in providers)
  // - Configure session strategy (JWT or database)
  // - Add custom callbacks for user creation/updates
  // Reference: https://next-auth.js.org/configuration/providers
  
  providers: [
    // TODO: Add OAuth provider
    // Example:
    // GitHubProvider({
    //   clientId: process.env.GITHUB_ID,
    //   clientSecret: process.env.GITHUB_SECRET,
    // }),
  ],
  
  callbacks: {
    // TODO: Implement session callback to attach user data to session
    session: async ({ session, token }) => {
      // session.user.id = token.sub;
      return session;
    },
  },
  
  pages: {
    signIn: "/auth/signin",
    error: "/auth/error",
  },
};
```

#### B. `lib/db/client.ts`

```typescript
/**
 * Database Client Initialization
 * 
 * This file configures the Prisma ORM client.
 * Database schema is defined in: prisma/schema.prisma
 */

import { PrismaClient } from "@prisma/client";

const globalForPrisma = global as unknown as { prisma: PrismaClient };

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    log:
      process.env.NODE_ENV === "development"
        ? ["query", "error", "warn"]
        : ["error"],
  });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;

export default prisma;
```

#### C. `scripts/setup-db.ts`

```typescript
/**
 * Database Setup Script
 * 
 * Initializes the database with required tables and seeds initial data.
 * This runs during development setup and deployment.
 */

import { prisma } from "../src/lib/db/client";

async function main() {
  console.log("🔧 Setting up database...");

  // TODO: Add database initialization logic
  // - Create default roles
  // - Create admin user
  // - Initialize configuration records
  
  console.log("✅ Database setup complete");
}

main()
  .catch((e) => {
    console.error("❌ Database setup failed:", e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

#### D. `scripts/generate-oauth-keys.ts`

```typescript
/**
 * OAuth Key Generation Script
 * 
 * Generates cryptographic keys required for OAuth/OIDC providers.
 * Run: npm run generate-oauth-keys
 */

import { randomBytes } from "crypto";
import * as fs from "fs";
import * as path from "path";

function generateSecret(length: number = 32): string {
  return randomBytes(length).toString("hex");
}

async function main() {
  console.log("🔑 Generating OAuth keys...");

  const envPath = path.join(process.cwd(), ".env.local");
  const nextAuthSecret = generateSecret(32);

  // TODO: Generate provider-specific keys if needed
  // - OIDC signing keys (RSA or ECDSA)
  // - Encryption keys for sensitive data
  
  let envContent = `NEXTAUTH_SECRET="${nextAuthSecret}"\n`;

  if (fs.existsSync(envPath)) {
    const existing = fs.readFileSync(envPath, "utf-8");
    if (!existing.includes("NEXTAUTH_SECRET")) {
      fs.appendFileSync(envPath, envContent);
    }
  } else {
    fs.writeFileSync(envPath, envContent);
  }

  console.log("✅ OAuth keys generated and written to .env.local");
}

main().catch((e) => {
  console.error("❌ Key generation failed:", e);
  process.exit(1);
});
```

---

### 4. Next.js App Structure

#### A. `src/app/layout.tsx`

```typescript
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "Application",
  description: "Generated by app-scaffolder",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

#### B. `src/app/page.tsx`

```typescript
/**
 * Home Page
 * 
 * This is a placeholder. Feature pages should be implemented by:
 * software-architect → test-developer → implementation-developer
 * 
 * Reference: .agents-docs/architecture/system-design.md
 */

export default function Home() {
  return (
    <main>
      <h1>Welcome</h1>
      <p>Application is ready for feature development.</p>
    </main>
  );
}
```

#### C. `src/app/middleware.ts`

```typescript
/**
 * Next.js Request Middleware
 * 
 * This file handles global request processing:
 * - Authentication verification
 * - Request logging
 * - Header manipulation
 * 
 * Reference: .agents-docs/architecture/security-model.md
 */

import { NextRequest, NextResponse } from "next/server";

export function middleware(request: NextRequest) {
  // TODO: Implement middleware logic
  // - Verify authentication for protected routes
  // - Add request tracking
  // - Enforce security headers
  
  return NextResponse.next();
}

// TODO: Configure which routes should use middleware
export const config = {
  matcher: [
    /*
     * Match all request paths except for the ones starting with:
     * - _next/static (static files)
     * - _next/image (image optimization files)
     * - favicon.ico (favicon file)
     */
    "/((?!_next/static|_next/image|favicon.ico).*)",
  ],
};
```

#### D. `src/app/api/health/route.ts`

```typescript
/**
 * Health Check Endpoint
 * 
 * Returns system status for monitoring and load balancers.
 * Endpoint: GET /api/health
 */

import { NextRequest, NextResponse } from "next/server";

export async function GET(request: NextRequest) {
  return NextResponse.json(
    {
      status: "ok",
      timestamp: new Date().toISOString(),
      // TODO: Add database connectivity check
      // TODO: Add external service status checks
    },
    { status: 200 }
  );
}
```

#### E. `src/app/api/[resource]/route.ts`

```typescript
/**
 * API Route Pattern
 * 
 * This file demonstrates the RESTful pattern for CRUD operations.
 * Feature endpoints should follow this structure:
 * - GET /api/[resource] - List resources
 * - GET /api/[resource]/[id] - Get specific resource
 * - POST /api/[resource] - Create resource
 * - PUT /api/[resource]/[id] - Update resource
 * - DELETE /api/[resource]/[id] - Delete resource
 * 
 * Reference: .agents-docs/architecture/api-contracts.md
 */

import { NextRequest, NextResponse } from "next/server";

interface RouteParams {
  params: {
    resource: string;
  };
}

export async function GET(request: NextRequest, { params }: RouteParams) {
  // TODO: Implement GET /api/[resource]
  return NextResponse.json({ message: "Not implemented" }, { status: 501 });
}

export async function POST(request: NextRequest, { params }: RouteParams) {
  // TODO: Implement POST /api/[resource]
  return NextResponse.json({ message: "Not implemented" }, { status: 501 });
}

export async function PUT(request: NextRequest, { params }: RouteParams) {
  // TODO: Implement PUT /api/[resource]/[id]
  return NextResponse.json({ message: "Not implemented" }, { status: 501 });
}

export async function DELETE(request: NextRequest, { params }: RouteParams) {
  // TODO: Implement DELETE /api/[resource]/[id]
  return NextResponse.json({ message: "Not implemented" }, { status: 501 });
}
```

---

### 5. Type Definitions

#### A. `src/types/index.ts`

```typescript
/**
 * Shared Type Definitions
 * 
 * Central location for types used across the application.
 * Reference: .agents-docs/architecture/data-model.md
 */

// TODO: Add shared types based on data model
// Example:
// export interface User {
//   id: string;
//   email: string;
//   role: 'admin' | 'user';
//   createdAt: Date;
// }
```

#### B. `src/types/api.ts`

```typescript
/**
 * API Type Definitions
 * 
 * Request and response types for API endpoints.
 * Reference: .agents-docs/architecture/api-contracts.md
 */

// TODO: Add API request/response types
// Example:
// export interface CreateUserRequest {
//   email: string;
//   name: string;
// }
//
// export interface UserResponse {
//   id: string;
//   email: string;
//   name: string;
//   role: string;
// }
```

---

### 6. Docker Configuration

#### A. `Dockerfile`

```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Runtime stage
FROM node:18-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci --production

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public

EXPOSE 3000
CMD ["npm", "start"]
```

#### B. `docker-compose.yml`

```yaml
version: "3.8"

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=file:./dev.db
      - NEXTAUTH_URL=http://localhost:3000
    volumes:
      - .:/app
      - /app/node_modules
    command: npm run dev

  # TODO: Add services based on System Design
  # - PostgreSQL for production database
  # - Redis for caching/sessions
  # - Queue system (Bull, RabbitMQ) if needed
```

---

### 7. CI/CD Pipeline

#### A. `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: "18"
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: "18"
      - run: npm ci
      - run: npm run test

  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: "18"
      - run: npm ci
      - run: npm run build
```

---

### 8. Documentation Files

#### A. `docs/setup.md`

```markdown
# Local Development Setup

## Prerequisites

- Node.js 18+
- npm 8+
- Git

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Generate database client**
   ```bash
   npm run db:generate
   ```

4. **Generate OAuth secrets**
   ```bash
   npm run generate-oauth-keys
   ```

5. **Initialize the database**
   ```bash
   npm run setup-db
   ```

6. **Start the development server**
   ```bash
   npm run dev
   ```

   The app will be available at http://localhost:3000

## Environment Variables

Copy `.env.example` to `.env.local` and update as needed:

```bash
cp .env.example .env.local
```

## Common Commands

- `npm run dev` - Start dev server
- `npm run build` - Build for production
- `npm run lint` - Run linter
- `npm run test` - Run tests
- `npm run db:migrate` - Run database migrations
- `npm run db:seed` - Seed database with initial data

## Troubleshooting

### Database Issues

If you encounter database errors, reset the local database:
```bash
rm prisma/dev.db
npm run db:push
npm run setup-db
```

### Port Already in Use

If port 3000 is in use, set a different port:
```bash
PORT=3001 npm run dev
```

## Architecture Reference

See `.agents-docs/architecture/system-design.md` for full system architecture.
```

#### B. `docs/deployment.md`

```markdown
# Deployment Guide

## Overview

This application is deployed using [deployment strategy from System Design].

Reference: `.agents-docs/architecture/deployment.md`

## Deployment Environments

- **Development**: http://localhost:3000
- **Staging**: [staging-url]
- **Production**: [production-url]

## Pre-Deployment Checklist

- [ ] All tests passing
- [ ] Code reviewed
- [ ] Environment variables configured
- [ ] Database migrations tested
- [ ] Security scan passed

## Docker Deployment

### Build and Push

```bash
npm run docker:build
docker tag app:latest your-registry/app:latest
docker push your-registry/app:latest
```

### Run with Docker Compose

```bash
docker-compose up
```

## Database Migrations

Migrations are run automatically on deployment. To run manually:

```bash
npm run db:migrate
```

## Monitoring

After deployment, verify:

```bash
curl https://your-deployment-url/api/health
```

## Rollback

To rollback to previous version:

```bash
# TODO: Add rollback procedure
```
```

---

### 9. Test Setup

#### A. `vitest.config.ts`

```typescript
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: ["./src/__tests__/setup.ts"],
  },
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

#### B. `src/__tests__/setup.ts`

```typescript
/**
 * Test Setup File
 * 
 * Configures test environment and global mocks.
 */

import "@testing-library/jest-dom";

// TODO: Configure MSW for API mocking
// TODO: Add global test utilities
```

---

### 10. Additional Configuration Files

#### A. `.gitignore`

```
# Dependencies
node_modules/
/.pnp
.pnp.js

# Testing
/coverage

# Production
/.next
/out
/dist

# Misc
.DS_Store
*.pem
*.log

# Debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Local env files
.env
.env.local
.env.*.local

# Database
*.db
*.db-journal

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
Thumbs.db
```

#### B. `.editorconfig`

```
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.md]
trim_trailing_whitespace = false

[*.json]
indent_size = 2
```

---

## Execution Checklist

When App Scaffolder is invoked, it will:

1. **Read System Design Document** to extract tech stack and architecture decisions
2. **Create project root** with folder structure matching tech stack
3. **Generate configuration files** (tsconfig.json, package.json, etc.)
4. **Initialize Next.js app** structure (if using Next.js from tech stack)
5. **Create database scaffolding** (Prisma schema skeleton)
6. **Create authentication scaffolding** (OAuth/OIDC configuration)
7. **Generate Docker files** for containerization
8. **Create CI/CD pipeline** skeletons
9. **Create environment templates** (.env.example)
10. **Generate documentation** (setup.md, deployment.md)
11. **Create test infrastructure** (vitest config, test setup)
12. **Initialize git repository** (.gitignore, .editorconfig)
13. **Provide setup instructions** for developers

---

## Success Criteria

The App Scaffolder skill has succeeded if:

1. ✅ Project structure mirrors tech stack from System Design
2. ✅ All configuration files are correct and non-conflicting
3. ✅ `npm install` completes without errors
4. ✅ `npm run build` succeeds
5. ✅ `npm run dev` starts without errors
6. ✅ `/api/health` endpoint returns 200 OK
7. ✅ Database client initializes without errors
8. ✅ Linting and type-checking pass with no errors
9. ✅ All TODO comments guide developers to next steps
10. ✅ Development team can immediately start feature work

---

## Key Assumptions

1. Tech stack from System Design Document is valid and up-to-date
2. Project is greenfield (no existing codebase to merge with)
3. Developers will follow the TODO comments as guidance
4. Database migrations and seeding scripts are implemented by developers
5. Feature implementations follow the patterns established in scaffolding
