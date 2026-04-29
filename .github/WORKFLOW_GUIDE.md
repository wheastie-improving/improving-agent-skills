# PRD Orchestration Workflow Guide

## Overview

The PRD Orchestration Workflow is a multi-stage pipeline that transforms a Product Requirements Document (PRD) into complete, production-ready deliverables across four domains:

- **Validated Requirements** — Clean, unambiguous PRD with contradictions resolved
- **System Architecture** — Technical design showing how components interact
- **User Stories & Epics** — Sequenced deliverables organized as epics and stories
- **Design System & UX** — Wireframes, flows, design tokens, and accessibility specs

## How to Use

### 1. Invoke the Workflow

In VS Code chat, use the slash command to invoke the workflow:

```
/prd-orchestration-workflow
```

### 2. Provide Your PRD

The workflow will ask for your PRD. You can provide it in two ways:

**Option A: Direct Text**
```
Paste your PRD requirements directly into the chat. Include:
- Product vision and goals
- User personas
- Key features
- Success metrics
- Constraints and dependencies
```

**Option B: File Reference**
```
Reference a file in your workspace (e.g., docs/PRD.md or requirements.txt)
The workflow will read the file and process it.
```

### 3. Monitor the Stages

The workflow executes in this sequence:

| Stage | Skill | Input | Output |
|-------|-------|-------|--------|
| 1 | prd-validator | Original PRD | Validated PRD (fixes ambiguities, contradictions) |
| 2a | enterprise-architect | Validated PRD | System Design Document |
| 2b | epic-story-creation | Validated PRD | Epics with User Stories |
| 3 | ui-ux-designer | Validated PRD + System Design | Design System, Wireframes, Flows |

### 4. Review Outputs

Each stage's output is presented separately with:
- **Section Header** — Clearly labeled by stage
- **Content** — Generated deliverables
- **Next Steps** — Guidance for the next phase

## Workflow Diagram

```
Start: User provides PRD
       ↓
   STAGE 1: Validation
   ├─ prd-validator processes PRD
   └─ Outputs: Clean, validated PRD
       ↓
   STAGE 2: Parallel Processing
   ├─ 2a: enterprise-architect
   │    └─ Outputs: System Design Document
   │
   ├─ 2b: epic-story-creation  
   │    └─ Outputs: Epics + User Stories
   │
   └─ (Both use Validated PRD)
       ↓
   STAGE 3: Design System
   ├─ ui-ux-designer processes:
   │  ├─ Validated PRD
   │  └─ System Design Document (from 2a)
   │
   └─ Outputs: Design System, Wireframes, Flows, Accessibility
       ↓
   End: All deliverables ready
```

## Dependency Chain

- **Validated PRD** is the single source of truth for all downstream stages
- **Architecture output** is required for design system generation
- Stages 2a and 2b can execute in parallel (both depend only on validated PRD)
- Stage 3 must wait for Stage 2a to complete (needs architecture)

## When to Use Each Skill

If you only need a specific deliverable without the full workflow:

- **PRD Validation Only**: Use `prd-validator` skill directly
- **Architecture Only**: Use `enterprise-architect` skill (provide your PRD)
- **Stories Only**: Use `epic-story-creation` skill (provide your PRD)
- **Design System Only**: Use `ui-ux-designer` skill (provide PRD + architecture)

## Example Workflow

```
User: /prd-orchestration-workflow

Agent: Please provide your PRD. You can:
1. Paste the PRD content directly
2. Reference a file path (e.g., docs/ProductRequirements.md)

User: Here's our PRD: [paste or reference]

Agent: ✓ Stage 1: Validating PRD...
       [processes with prd-validator]

Agent: ✓ Stage 2a: Generating System Architecture...
       ✓ Stage 2b: Creating User Stories...
       [parallel execution with enterprise-architect and epic-story-creation]

Agent: ✓ Stage 3: Designing UI/UX System...
       [processes with ui-ux-designer, using validated PRD + architecture]

Agent: # Complete Deliverables

## Stage 1: Validated PRD
[clean PRD content]

## Stage 2a: System Architecture
[architecture document]

## Stage 2b: Epics & User Stories
[stories and epics]

## Stage 3: Design System
[design specifications]
```

## Tips for Best Results

1. **Detailed PRD**: More detailed PRDs produce better architecture, stories, and designs
2. **Clear Goals**: Include explicit success metrics and user personas
3. **Constraints**: Note any technical or business constraints upfront
4. **Review Validation**: Check the validated PRD output — this is the baseline for everything else
5. **Iterate**: If any stage needs adjustment, you can re-run individual skills with modified inputs

## Troubleshooting

**"The PRD validation flagged ambiguities"**
→ Review the validated PRD output and clarify those points before proceeding

**"Architecture and stories don't align"**
→ This is normal — review both outputs and determine if either needs refinement

**"Design system doesn't match the vision"**
→ Verify the system architecture was accurate; design decisions flow from architecture

**"I only need one deliverable"**
→ Don't use this workflow; invoke the specific skill directly instead

---

# Task Implementation Workflow Guide

## Overview

The Task Implementation Workflow is an end-to-end pipeline for implementing tasks using test-driven development with multiple quality gates. It ensures comprehensive test coverage, code quality verification, and automated task/story completion tracking.

**This workflow is for**: Converting a task + design documents into tested, production-ready code with full traceability and automated completion.

**Key characteristics**:
- **Test-First Approach** — Tests are created before implementation
- **Quality Gates** — Test review gate + code review gate ensure quality
- **Iterative Refinement** — Failed gates loop back to allow corrections
- **Automated Completion** — Tasks and stories marked complete with git commits
- **Design-Aligned** — Uses system design and UI/UX docs as implementation guides

## Workflow Phases

### Phase 1: Test Generation
- Test-developer generates comprehensive test suite covering all acceptance criteria
- Tests validate both happy paths and edge cases
- Output: Complete test file ready for review

### Phase 2: Test Review Gate (Quality Checkpoint 1)
- Dedicated Test Reviewer verifies tests comprehensively cover task requirements
- Checks for adequate edge case coverage
- **Decision**: APPROVED (proceed to implementation) or REJECTED (iterate tests)

### Phase 3: Implementation
- Implementation-developer writes production code to pass all tests
- Uses system design and UI/UX docs as guidance
- Output: Production code following project patterns

### Phase 4: Code Review Gate (Quality Checkpoint 2)
- Dedicated Code Reviewer verifies:
  - All tests pass
  - Requirements fully met
  - System runs without errors
  - Code quality acceptable
- **Decision**: APPROVED (proceed to completion) or REJECTED (iterate implementation)

### Phase 5: Completion & Commit
- Mark task as COMPLETED
- If all story tasks complete, mark story as COMPLETED
- Commit code to repository with full context
- Clean task history and traceability

## How to Use

### 1. Invoke the Workflow

In VS Code chat, use the slash command:

```
/task-implementation-workflow
```

### 2. Provide Required Inputs

The workflow will ask for three inputs:

**Input A: Task Description**
```
Include:
- Task title/ID
- Clear description of what to implement
- Explicit acceptance criteria (numbered list)
- Any edge cases to consider
- Links to related stories/epics
```

**Input B: System Design Document**
```
Reference or paste:
- Architecture overview
- Component interactions
- Data models and schemas
- API specifications
- Technology choices and constraints
```

**Input C: UI/UX Design Document**
```
Reference or paste:
- Wireframes and mockups
- User interaction flows
- Design system (colors, typography, components)
- Accessibility requirements
- Responsive design specs
```

All inputs support both direct content and workspace file references.

### 3. Monitor the Gates

The workflow has two critical quality gates:

**Gate 1: Test Review**
```
Approval Criteria (ALL must be met):
✓ 100% of acceptance criteria have tests
✓ Edge cases tested
✓ Test assertions are clear
✓ Tests follow conventions
✓ Coverage ≥80%
```

**Gate 2: Code Review**
```
Approval Criteria (ALL must be met):
✓ All tests pass (100% success)
✓ All requirements implemented
✓ System runs without errors
✓ Code follows patterns/conventions
✓ No breaking changes
✓ Performance meets requirements
```

### 4. Iteration Loop

If either gate is rejected:

```
REJECTED at Test Review
    ↓
Feedback identifies coverage gaps
    ↓
Test-developer refines test suite
    ↓
Re-submit to Test Review Gate
    ↓
[Continue until APPROVED]

REJECTED at Code Review
    ↓
Feedback identifies requirement gaps or failures
    ↓
Implementation-developer refines code
    ↓
Re-submit to Code Review Gate
    ↓
[Continue until APPROVED]
```

### 5. Post-Approval Completion

When both gates are approved:
1. Task marked COMPLETED with timestamp
2. All story tasks checked for completion
3. Story marked COMPLETED (if all tasks done)
4. Code committed with full context
5. Commit message includes task ID, test results, requirements checklist, and story status

## Workflow Diagram

```
START: User provides Task + Design Docs
  ↓
STAGE 1: Test Generation
├─ test-developer creates test suite
├─ Output: Comprehensive tests
└─ Tests → Test Review
  ↓
GATE 1: Test Review 
├─ Verify 100% requirement coverage
├─ Check edge cases
└─ ✓ APPROVED → Continue
  │ ✗ REJECTED → Iterate Stage 1
  ↓
STAGE 2: Implementation
├─ implementation-developer writes code
├─ Output: Production code passing tests
└─ Code → Code Review
  ↓
GATE 2: Code Review
├─ Verify all tests pass
├─ Check requirements met
├─ Verify system runs
└─ ✓ APPROVED → Continue
  │ ✗ REJECTED → Iterate Stage 2
  ↓
STAGE 3: Completion & Commit
├─ Mark task COMPLETED
├─ Check if story complete
├─ Mark story COMPLETED (if applicable)
├─ Commit code with context
└─ Update task tracking
  ↓
END: Task fully implemented and integrated
```

## Dependency & Data Flow

```
Task Description
    ↓ (input to both)
    ├→ Test Generator (+ System Design, UI/UX)
    │   └─ Test Suite
    │       ↓
    │   Test Review Gate
    │       ↓ (approved)
    │   Implementation Generator (+ System Design, UI/UX)
    │   └─ Implementation Code
    │       ↓
    │   Code Review Gate
    │       ↓ (approved)
    │   Completion & Commit
    │       ├─ Mark Task Complete
    │       ├─ Update Story Status
    │       └─ Git Commit
    ↓
System Design Document: Used by both test and implementation developers
UI/UX Design Document: Used by both test and implementation developers
```

## Example Workflow Execution

```
User: /task-implementation-workflow

Agent: I'll orchestrate your task implementation workflow.

Please provide:
1. Task Description (with acceptance criteria)
2. System Design Document
3. UI/UX Design Document

You can paste content or reference files in the workspace.

---

User: 
Task: Implement user authentication API endpoint
Acceptance Criteria:
- POST /auth/login accepts username and password
- Returns JWT token on success
- Returns 401 on invalid credentials
- Validates input is non-empty
- Rate limits to 5 attempts per minute

System Design: [reference: docs/system-design.md]
UI/UX Design: [reference: docs/ui-design.md]

---

Agent: ✓ STAGE 1: Generating comprehensive test suite...

[Test Review output with test cases]

Agent: → GATE 1: Test Review in progress...

✓ Tests cover: login success, invalid credentials, input validation, rate limiting
✓ Edge cases: empty password, null values, rapid requests
✓ Coverage: 92%

Agent: ✓ GATE 1 APPROVED - Proceeding to implementation

---

Agent: ✓ STAGE 2: Implementing production code...

[Implementation output with code]

Agent: → GATE 2: Code Review in progress...

✓ All 12 tests passing
✓ Requirements met: login, JWT, error handling, validation, rate limiting
✓ System runs without errors
✓ Follows project patterns

Agent: ✓ GATE 2 APPROVED - Proceeding to completion

---

Agent: ✓ STAGE 3: Finalizing task...

✓ Task marked: COMPLETED
✓ Story status: 3/5 tasks complete (59%)
✓ Committing code...

Commit created:
- Task ID: AUTH-001
- Tests: 12/12 passing
- Requirements: 5/5 met
- Story: IN_PROGRESS

Agent: ✓ TASK IMPLEMENTATION COMPLETE

Summary:
- Task: COMPLETED ✓
- Tests: 12 passing, 92% coverage ✓
- Code: Approved and committed ✓
- Story: 3/5 tasks complete
```

## Approval Checklist

### Test Review Gate Checklist
- [ ] All acceptance criteria have corresponding tests
- [ ] Happy path tested
- [ ] Error cases tested
- [ ] Edge cases tested (null, empty, boundary values)
- [ ] Input validation tested
- [ ] Rate limiting/security tested
- [ ] API contract tested
- [ ] Test names are clear and descriptive
- [ ] Assertions are specific (not just "passes")
- [ ] Test coverage ≥ 80% for task scope

### Code Review Gate Checklist
- [ ] All tests pass (100% success rate)
- [ ] Acceptance criterion 1 met
- [ ] Acceptance criterion 2 met
- [ ] Acceptance criterion 3 met
- [ ] (repeat for all criteria)
- [ ] No console errors or warnings
- [ ] No breaking changes to existing code
- [ ] Code follows project naming conventions
- [ ] Functions/methods have clear purposes
- [ ] Code is reasonably DRY (no major duplication)
- [ ] Error handling is appropriate
- [ ] Performance is acceptable

## Tips for Best Results

1. **Detailed Task Descriptions**: Include every acceptance criterion explicitly
2. **Numbered Criteria**: Make it easy for reviewers to verify each one
3. **Design Alignment**: Ensure design docs are current and match the task scope
4. **Strict Reviewing**: Reviewers should enforce 100% gate criteria, not accept "good enough"
5. **Iterative Honesty**: If gates are rejected, iterate; don't try to sneak past approvals
6. **Clear Commits**: Commit message should be understandable weeks later

## Common Scenarios

### Scenario 1: Test Review Rejected for Missing Edge Cases
```
Rejection Feedback: "Tests don't cover null input or empty string password"

Action:
1. Test-developer adds test cases for null and empty string
2. Re-submit to Test Review
3. APPROVED on second attempt
4. Proceed to implementation with comprehensive tests
```

### Scenario 2: Code Review Rejected for Missing Feature
```
Rejection Feedback: "Rate limiting not implemented; Acceptance Criterion 4 not met"

Action:
1. Implementation-developer adds rate limiting logic
2. Related tests should already exist and now pass
3. Re-submit to Code Review
4. APPROVED on second attempt
5. Proceed to completion
```

### Scenario 3: All Story Tasks Completed
```
Completion Sequence:
1. Task AUTH-001 COMPLETED ✓
2. Task AUTH-002 COMPLETED ✓
3. Task AUTH-003 COMPLETED ✓
4. Check: All tasks in AUTH story complete? YES
5. Mark story AUTH as COMPLETED ✓
6. All related tasks committed with story completion note
```

## Troubleshooting

**"Test generator created tests that are too trivial"**
→ Rejection at Test Review with specific feedback on what's missing; iterate

**"Implementation passes tests but doesn't feel right"**
→ That's normal! If tests pass and requirements are met, code is correct. Refine later via separate issues.

**"Story won't mark complete even though my task is done"**
→ Check for incomplete sibling tasks; story needs ALL tasks done

**"Git commit failed"**
→ Check for merge conflicts; resolve before workflow can finalize

## When NOT to Use This Workflow

- **Small bug fixes**: Use for features; for quick patches, implement directly
- **Refactoring without behavior change**: Use for new functionality only
- **Spike/research tasks**: Not suited for exploratory work
- **Documentation updates**: Use simpler process for docs

## When to Use This Workflow

- ✓ New feature implementation
- ✓ API endpoint development  
- ✓ Complex component implementation
- ✓ Cross-system features requiring coordination
- ✓ Tasks with explicit acceptance criteria
- ✓ Work requiring multiple developers' review
- ✓ Production-critical features
