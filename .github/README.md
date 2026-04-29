# Workflow Orchestration

This directory contains workflow definitions and customizations for the AI Bootcamp System 4 project.

## Available Workflows

### PRD Orchestration Workflow

**Command**: `/prd-orchestration-workflow`

**Purpose**: Transform a PRD into complete project deliverables through validation, architecture, story creation, and design system generation.

**What it does**:
1. Validates the PRD (removes ambiguities, resolves contradictions)
2. Generates system architecture from the validated PRD
3. Creates epics and user stories from the validated PRD
4. Designs UI/UX system using both the validated PRD and architecture

**Outputs**:
- ✓ Validated, clean PRD
- ✓ System Design Document with technical architecture
- ✓ Epics and sequenced user stories
- ✓ Design system, wireframes, interaction flows, accessibility guidelines

**When to use**: You have a PRD and need end-to-end deliverables across requirements, architecture, product, and design domains.

**Documentation**: See [WORKFLOW_GUIDE.md](./WORKFLOW_GUIDE.md)

---

## File Structure

```
.github/
├── prompts/
│   └── prd-orchestration-workflow.prompt.md    # Workflow orchestration logic
├── WORKFLOW_GUIDE.md                            # Usage guide and documentation
└── README.md                                    # This file
```

## Skills Used

This workflow orchestrates these project skills:

| Skill | Purpose |
|-------|---------|
| `prd-validator` | Validates PRD and produces clean version |
| `enterprise-architect` | Creates system-level technical architecture |
| `epic-story-creation` | Generates epics with user stories |
| `ui-ux-designer` | Creates design system, wireframes, and flows |

All skills are in `.agents/skills/`

## Quick Start

1. Prepare your PRD (paste content or create a file)
2. In VS Code chat, type `/prd-orchestration-workflow`
3. Follow the prompts to provide your PRD
4. Review outputs as they're generated across all four stages

## Advanced Usage

### Running Individual Skills

If you only need specific deliverables without the full workflow:

```
# PRD Validation only
/prd-validator

# Architecture only
/enterprise-architect

# Stories only  
/epic-story-creation

# Design only
/ui-ux-designer
```

### Extending the Workflow

To add new stages or modify the workflow:

1. Edit `./prompts/prd-orchestration-workflow.prompt.md`
2. Update the workflow diagram in the prompt
3. Add new stages following the existing pattern
4. Update this README and WORKFLOW_GUIDE.md

---

**Last Updated**: April 29, 2026  
**Workflow Status**: Active
