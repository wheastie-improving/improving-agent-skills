---
name: 1-prd-orchestration-workflow
description: "Use when: orchestrating a complete PRD-to-deliverables workflow. Takes a PRD through validation, then parallel processing by architecture and story creation, with design system generation from validated PRD and architecture output"
---

# PRD Orchestration Workflow

You will orchestrate a multi-stage workflow that transforms a PRD into validated requirements, system architecture, user stories, and design specifications.

## Workflow Overview

```
PRD Input
  ↓
[STAGE 1: Validation] → prd-validator
  ↓ (Validated PRD)
  ├→ [STAGE 2a: Architecture] → enterprise-architect
  │   ↓ (System Design Document)
  │
  ├→ [STAGE 2b: Story Creation] → epic-story-creation
  │   ↓ (Epics & User Stories)
  │
  └→ [STAGE 3: Design System] (using validated PRD + architecture)
      ↓ → ui-ux-designer
          ↓ (Design System, Wireframes, Flows, Accessibility)
```

## Instructions

1. **Capture Input**: Ask the user for the PRD. Support both:
   - Pasting PRD content directly
   - Referencing a PRD file path in the workspace

2. **Stage 1: PRD Validation**
   - Invoke the `prd-validator` skill
   - Input: Original PRD
   - Output: Clean, validated PRD with ambiguities resolved
   - **Store this output** for use in subsequent stages

3. **Stage 2a & 2b: Parallel Processing** (can run concurrently)
   - **Enterprise Architecture**: Invoke `enterprise-architect` skill
     - Input: Validated PRD
     - Output: System Design Document with components, architecture diagrams, data flows
   
   - **Epic & Story Creation**: Invoke `epic-story-creation` skill
     - Input: Validated PRD
     - Output: Epics with sequenced user stories

4. **Stage 3: Design System**
   - Invoke `ui-ux-designer` skill
   - Input: Validated PRD + System Design Document from Stage 2a
   - Output: Design system, wireframes, user interaction flows, accessibility guidelines

5. **Present Results**: Display each stage's outputs separately with clear headers:
   - Validated PRD (Stage 1)
   - System Architecture (Stage 2a)
   - Epics & User Stories (Stage 2b)
   - Design System & Specifications (Stage 3)

## Execution Notes

- After validation, all outputs depend on the **Validated PRD** — this is the single source of truth
- The architecture output is required input for the design system generation
- Present each section with context so users understand the progression
- If any stage produces clarifying questions or needs iterations, maintain that iterative path before proceeding to dependent stages
