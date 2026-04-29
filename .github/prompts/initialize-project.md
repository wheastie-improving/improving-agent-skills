---
name: "Initialize Project Workflow"
description: "Orchestrates the complete project initialization workflow: Enterprise Architecture → App Scaffolding → Startup Validation"
applyTo: []
---

# Project Initialization Workflow

## Overview

This workflow orchestrates the end-to-end project initialization process:

1. **Enterprise Architecture** — Creates System Design Document from PRD
2. **App Scaffolding** — Creates production-ready project structure
3. **Startup Validation** — Attempts to start the app and validates configuration
4. **Feedback Loop** — Issues get kicked back to app-scaffolder for fixes

## Workflow Steps

### Step 1: Locate or Create System Design Document

Check for System Design Document at `.agents-docs/architecture/system-design.md`:

- **If exists**: Skip to Step 2
- **If missing**: Look for PRD at `.agents-docs/requirements/prd.md`
  - **If PRD exists**: Run enterprise-architect skill to generate System Design Document
  - **If PRD missing**: Fail with clear message about missing inputs

### Step 2: Run App Scaffolder

Execute the app-scaffolder skill with:
- **Input**: System Design Document from `.agents-docs/architecture/system-design.md`
- **Output**: Complete project structure with all configuration files and boilerplate

### Step 3: Validate App Startup

Attempt to start the application:
- Run development server startup commands from package.json
- Check for successful build and server initialization
- Validate all critical services are accessible

### Step 4: Handle Issues

If any failures occur during Steps 1-3:
- **From Step 1 (EA)**: Ask enterprise-architect to refine System Design
- **From Step 2 (App Scaffolder)**: Kick back to app-scaffolder with error details for fixes
- **From Step 3 (Startup)**: Kick back to app-scaffolder to fix configuration issues
- Re-run from the failing step

### Step 5: Success

Once all steps complete successfully:
- Project is fully scaffolded
- App starts without errors
- Ready for feature development

## Input Requirements

### Required
- **System Design Document** at `.agents-docs/architecture/system-design.md`, OR
- **PRD** at `.agents-docs/requirements/prd.md` (will generate System Design Document)

### Output Artifacts
- Complete project structure
- All configuration files (tsconfig, eslint, prettier, etc.)
- Database schema scaffolding (Prisma)
- Authentication infrastructure
- CI/CD configuration
- Docker configuration
- Development server running successfully

## Usage

Trigger this workflow using:
```
/initialize-project
```

The workflow will automatically:
1. Check for required input documents
2. Generate missing System Design Document if needed
3. Scaffold the complete project
4. Validate startup
5. Report results with next steps
