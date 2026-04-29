---
name: 2-task-implementation-workflow
description: "Use when: implementing a task end-to-end with test-first approach. Takes a task, system design, and UI/UX design; generates comprehensive tests with review gate; implements code with verification; and marks task/story complete with automated commit"
---

# Task Implementation Workflow

You will orchestrate a comprehensive task implementation workflow that follows a test-driven development approach with multiple quality gates and automated completion tracking.

## Workflow Overview

```
Inputs (Task, System Design, UI/UX Design)
  ↓
[STAGE 1: Test Generation] → test-developer
  ↓ (Comprehensive Test Suite)
  ├→ [GATE 1: Test Review] → Test Reviewer Agent
  │   ├─ Verifies test coverage matches task requirements
  │   ├─ Checks test comprehensiveness
  │   └─ APPROVED or REJECTED
  │       ↓
  ├→ [STAGE 2: Implementation] → implementation-developer (if APPROVED)
  │   ├─ Input: Task, Tests, System Design, UI/UX Design
  │   ├─ Output: Production code passing all tests
  │   │
  │   └→ [GATE 2: Code Review] → Code Reviewer Agent
  │       ├─ Verifies all tests pass
  │       ├─ Checks code meets requirements
  │       ├─ Verifies system runs without errors
  │       └─ APPROVED or REJECTED
  │           ↓
  └→ [STAGE 3: Completion & Commit]
      ├─ Mark task complete
      ├─ Check if all story tasks are complete
      ├─ Mark story complete (if applicable)
      └─ Commit code to repository
          ↓
      End: Task fully implemented and integrated
```

## Instructions

### Phase 1: Capture Inputs
Ask the user for the following inputs:
1. **Task** - The specific implementation task to be completed (include acceptance criteria)
2. **System Design Document** - Technical architecture and system design
3. **UI/UX Design Document** - Design system, wireframes, and user interaction flows

Support both direct content and file references from the workspace.

### Stage 1: Test Generation
1. **Invoke `test-developer` skill** with:
   - Input: Task description + acceptance criteria, System Design Document, UI/UX Design Document
   - Task: Generate comprehensive test suite that covers all acceptance criteria
   - Output: Complete test file with unit tests, integration tests, and acceptance tests
   
2. **Store the test suite** for Stage 2 usage

### Gate 1: Test Review
1. **Use Test Reviewer role** to analyze:
   - Do the tests comprehensively cover all task requirements?
   - Are edge cases and error scenarios tested?
   - Is test coverage sufficient for acceptance?
   - Are tests well-structured and maintainable?

2. **Decision Point**:
   - **APPROVED**: Proceed to Stage 2
   - **REJECTED**: Provide specific feedback to test-developer, iterate Stage 1 until approved

3. **Output**: Test Review Report confirming:
   - ✓ All requirements covered
   - ✓ Comprehensive acceptance criteria
   - ✓ Ready for implementation

### Stage 2: Implementation
1. **Invoke `implementation-developer` skill** with:
   - Input: Task description, approved test suite, System Design Document, UI/UX Design Document
   - Task: Implement production code to pass all tests and meet requirements
   - Output: Complete production code following project patterns and architecture

2. **Store the implementation** for Stage 3 usage

### Gate 2: Code Review
1. **Use Code Reviewer role** to verify:
   - Do all tests pass successfully?
   - Does code meet all task requirements?
   - Does the system run without errors?
   - Is code quality acceptable?
   - Are project patterns and conventions followed?

2. **Decision Point**:
   - **APPROVED**: Proceed to Stage 3
   - **REJECTED**: Provide specific feedback to implementation-developer, iterate Stage 2 until approved

3. **Output**: Code Review Report confirming:
   - ✓ All tests passing
   - ✓ Requirements met
   - ✓ System integrity verified
   - ✓ Code quality approved

### Stage 3: Completion & Commit

#### 3.1 Mark Task Complete
- Update task status to "COMPLETED" in task tracking system
- Record completion timestamp
- Link to approved code and test suite

#### 3.2 Check Story Status
- Query: Are all tasks in this story now complete?
- **If YES**: Mark story complete (Stage 3.3)
- **If NO**: Complete Stage 3.4 only

#### 3.3 Mark Story Complete (if applicable)
- Update story status to "COMPLETED"
- Record story completion timestamp
- Generate summary of all completed tasks

#### 3.4 Commit Code to Repository
Execute the following commit workflow:

```bash
# Stage changes
git add .

# Create commit message with full context
git commit -m "Implement: [Task Name]

## Summary
- Task: [Task ID/Name]
- Tests: [Number of tests, coverage %]
- Status: COMPLETE

## Tests Passed
- All [X] tests passing
- Coverage: [X%]

## Requirements Met
- [Requirement 1] ✓
- [Requirement 2] ✓
- [Requirement 3] ✓

## Story Status
- Task: COMPLETED
- Story: [COMPLETED/IN_PROGRESS]

Tested-by: [Reviewer]
Reviewed-by: [Code Reviewer]"

# Push to main/default branch
git push origin [current-branch]
```

## Workflow States & Transitions

| State | Condition | Next State |
|-------|-----------|-----------|
| Test Generation | Tests created | → Test Review Gate |
| Test Review (Approved) | Tests cover all requirements | → Implementation |
| Test Review (Rejected) | Coverage gaps identified | → Test Generation (iterate) |
| Implementation | Code written and tests pass | → Code Review Gate |
| Code Review (Approved) | Code meets requirements | → Completion & Commit |
| Code Review (Rejected) | Requirements not met | → Implementation (iterate) |
| Completion & Commit | All gates passed | → Task Complete |

## Gate Approval Criteria

### Test Review Gate APPROVAL Requirements
- ✓ 100% of acceptance criteria have corresponding tests
- ✓ Edge cases and error scenarios are tested
- ✓ Test assertions are clear and specific
- ✓ Tests follow project conventions
- ✓ Test coverage is sufficient (typically ≥80%)

### Code Review Gate APPROVAL Requirements
- ✓ All tests pass with 100% success rate
- ✓ Code implements 100% of task requirements
- ✓ System runs without errors or warnings
- ✓ Code follows project patterns and conventions
- ✓ No breaking changes to existing functionality
- ✓ Performance requirements are met

## Key Success Factors

1. **Clear Requirements** - Task description must have explicit acceptance criteria
2. **Comprehensive Tests** - Tests should be your specification
3. **Quality Gates** - Both review gates must fully approve before proceeding
4. **Iterative Refinement** - If rejected at any gate, iterate that stage until approved
5. **Accurate Commit** - Commit message records full task context and completion status

## Error Handling & Iteration

**If Test Review is REJECTED:**
- Identify missing test coverage with reviewer
- Provide specific gaps to test-developer
- Regenerate test suite
- Re-submit to Test Review Gate

**If Code Review is REJECTED:**
- Identify specific requirement gaps or failures with reviewer
- Provide feedback to implementation-developer
- Implement fixes
- Re-submit to Code Review Gate

**If Tests Fail During Implementation:**
- Return to implementation-developer with failing tests
- Do NOT approve code review until all tests pass

## Post-Completion

After successful completion:
1. **Task marked COMPLETE** with timestamp and evidence
2. **Story updated** (marked complete if all tasks done)
3. **Code committed** with full context
4. **Team notified** of completion
5. **Task moved** to Done/Completed column in task tracking

## Tips for Best Results

1. **Detailed Task Descriptions**: Include all acceptance criteria explicitly
2. **Cross-Reference Design Docs**: Ensure tests and code align with design decisions
3. **Review Quality**: Reviewers should be strict about gate criteria
4. **No Shortcuts**: Approved gates mean fully ready code, not "good enough"
5. **Clear Commit History**: Each task commit should be independently understandable
