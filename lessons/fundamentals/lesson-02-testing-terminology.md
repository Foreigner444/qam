# Lesson 2: Testing Terminology: The QA Vocabulary

## Module F1: Testing Basics | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Use correct QA terminology in professional communication
- Distinguish between error, defect, and failure
- Define test artifacts (test case, test suite, test run)
- Understand coverage concepts and test basis

---

## Pattern: The Defect Lifecycle Terminology

```
Terminology Chain:
├── ERROR (Human Mistake)
│   └── Developer writes wrong logic
├── DEFECT (Bug in Code)
│   └── The incorrect code exists in the system
├── FAILURE (Observable Problem)
│   └── System behaves incorrectly during execution
└── INCIDENT (Reported Issue)
    └── Tester documents and reports the failure
```

---

## Core Concepts

### The Error-Defect-Failure Chain

| Term | Definition | Example |
|------|------------|---------|
| **Error** | Human mistake or misconception | Developer misunderstands requirement |
| **Defect** | Flaw in the product (bug) | Code has `>` instead of `>=` |
| **Failure** | System deviates from expected behavior | User sees wrong calculation result |
| **Incident** | Any event requiring investigation | Tester reports unexpected behavior |

> **Key Insight:** Not all defects cause failures (dormant bugs), and not all failures come from defects (environment issues).

### Test Artifact Terminology

```
Test Documentation Hierarchy:
├── TEST POLICY: Organization's testing philosophy
├── TEST STRATEGY: Project-level testing approach
├── TEST PLAN: Detailed testing activities for a release
├── TEST SUITE: Collection of related test cases
├── TEST CASE: Single verification scenario
├── TEST STEP: Individual action within a test case
├── TEST DATA: Input values used in testing
└── TEST RESULT: Outcome of test execution
```

### Essential Terms Reference Table

| Term | Definition | Example |
|------|------------|---------|
| **Test Case** | Documented set of conditions and steps to verify a requirement | TC-001: Verify login with valid credentials |
| **Test Suite** | Collection of test cases grouped logically | Login Test Suite |
| **Test Run** | Single execution of test suite/cases | Sprint 5 Regression Run |
| **Test Basis** | Documentation used to create tests | Requirements, user stories, designs |
| **Test Condition** | Aspect of test basis that can be verified | "User can reset password" |
| **Test Coverage** | Degree to which test basis is exercised | 80% of requirements have test cases |
| **Test Oracle** | Source of expected results | Specification, previous version |
| **Test Harness** | Tools and data needed to run tests | Test framework, test database |

---

## Analytical Thinking Framework

### Precision in Communication

Why terminology matters:

```
Vague Communication:
├── "It's broken" → What exactly doesn't work?
├── "There's a bug" → Where? How to reproduce?
├── "Tests failed" → Which tests? Why?
└── "Quality is bad" → By what measure?

Precise Communication:
├── "The login form throws a 500 error on submission"
├── "Defect in password validation: accepts spaces"
├── "3 of 15 regression tests failed in checkout suite"
└── "Test coverage is 60%, 5 P1 defects open"
```

### Test Oracle Application

When using terminology, connect to oracles:

| Term Usage | Oracle Connection |
|------------|-------------------|
| "This is a defect" | What oracle tells you it's wrong? |
| "Test case passed" | What defined the expected result? |
| "Coverage is incomplete" | What test basis items are missing? |
| "Requirements have gaps" | What user expectations aren't specified? |

---

## Micro-Execution Drills

### Drill 1: Error, Defect, or Failure? (3 minutes)

Classify each scenario:

| Scenario | Classification |
|----------|----------------|
| Developer wrote "==" instead of "===" | ? |
| User sees "$-10.00" for their balance | ? |
| PM forgot to include edge case in requirements | ? |
| System crashes when uploading large file | ? |
| Code has SQL injection vulnerability (unexploited) | ? |

**Model Solution:**
| Scenario | Classification | Reasoning |
|----------|----------------|-----------|
| Developer wrote "==" instead of "===" | Defect | Bug exists in code |
| User sees "$-10.00" for their balance | Failure | Observable incorrect behavior |
| PM forgot to include edge case in requirements | Error | Human mistake in documentation |
| System crashes when uploading large file | Failure | Observable system behavior |
| Code has SQL injection vulnerability (unexploited) | Defect | Flaw exists but hasn't caused failure |

### Drill 2: Map Test Artifacts (2 minutes)

Match the description to the correct term:

| Description | Term |
|-------------|------|
| "A collection of all checkout flow tests" | ? |
| "Step 3: Click the Submit button" | ? |
| "The user story this test verifies" | ? |
| "Last Tuesday's smoke test execution" | ? |
| "Valid email: test@example.com" | ? |

**Model Solution:**
| Description | Term |
|-------------|------|
| "A collection of all checkout flow tests" | Test Suite |
| "Step 3: Click the Submit button" | Test Step |
| "The user story this test verifies" | Test Basis |
| "Last Tuesday's smoke test execution" | Test Run |
| "Valid email: test@example.com" | Test Data |

### Drill 3: Translate Vague to Precise (3 minutes)

Rewrite each vague statement using proper terminology:

| Vague | Precise |
|-------|---------|
| "The app is buggy" | ? |
| "We didn't test enough" | ? |
| "The tests are done" | ? |

**Model Solution:**
| Vague | Precise |
|-------|---------|
| "The app is buggy" | "12 defects identified: 3 critical, 5 high, 4 medium severity" |
| "We didn't test enough" | "Test coverage is 45% of requirements; checkout flow has no test cases" |
| "The tests are done" | "Test run completed: 120 test cases executed, 115 passed, 5 failed" |

### Drill 4: Identify the Test Basis (2 minutes)

What would serve as the test basis for each scenario?

| Scenario | Test Basis |
|----------|------------|
| Testing a new login feature | ? |
| Regression testing after refactoring | ? |
| Verifying GDPR compliance | ? |

**Model Solution:**
| Scenario | Test Basis |
|----------|------------|
| Testing a new login feature | User story, acceptance criteria, design mockups |
| Regression testing after refactoring | Previous test cases, existing functionality specs |
| Verifying GDPR compliance | GDPR regulation, data protection requirements |

---

## Deep Dive: Test Coverage

### How Coverage Works

Test coverage measures what portion of the test basis has been tested:

```
Coverage Formula:
                     Items Tested
Coverage % = ─────────────────────── × 100
                   Total Items

Example:
├── 100 requirements total
├── 80 requirements have test cases
├── Coverage = 80/100 = 80%
```

### Types of Coverage

| Coverage Type | Measures | Example |
|---------------|----------|---------|
| **Requirements Coverage** | % of requirements tested | 50/60 user stories have tests |
| **Code Coverage** | % of code executed by tests | 75% of code lines executed |
| **Risk Coverage** | % of identified risks tested | 8/10 high-risk areas covered |
| **Functional Coverage** | % of features tested | All features have smoke tests |

### Mental Model: Coverage vs. Quality

```
High Coverage ≠ High Quality

Coverage tells you WHAT was tested
Quality tells you HOW WELL it was tested

100% coverage with poor test cases = False confidence
60% coverage with excellent test cases = Better quality signal
```

### When Coverage Metrics Don't Apply

- **Exploratory testing:** Coverage is emergent, not planned
- **Usability testing:** Qualitative, not countable
- **Performance testing:** Focus on metrics, not coverage
- **Security testing:** Can't enumerate all attack vectors

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Terminology audit | Review bug reports for vague terms | Quality improvement | "Broken," "doesn't work," vague descriptions |
| Test basis review | Compare tests to source documents | Coverage analysis | Missing test cases for requirements |
| Defect categorization | Classify bugs by error type | Root cause analysis | Patterns (many spec errors? many code errors?) |
| Artifact traceability | Link test cases to requirements | Audit, compliance | Orphan tests, untested requirements |
| Coverage reporting | Calculate coverage metrics | Planning, status | Gaps in testing |

---

## Bug Triage: Using Terminology

### Professional Bug Classification

When triaging bugs, use precise terminology:

```
Bug Triage Communication:
├── INCIDENT: "User reported checkout issue"
│   └── Investigation needed
├── FAILURE: "Checkout fails with 500 error"
│   └── Observable behavior documented
├── DEFECT: "Null pointer in payment processing"
│   └── Root cause identified
└── ERROR: "Developer assumed payment API is synchronous"
    └── Human mistake understood
```

### Terminology in Bug Reports

| Bad | Good |
|-----|------|
| "It's broken" | "Failure: Form submission returns 404" |
| "Doesn't work" | "Defect: Validation accepts invalid email format" |
| "Found a bug" | "Incident: Unexpected behavior in search results" |

---

## Professional Habits

### Documentation
- Use terminology consistently across all artifacts
- Create a team glossary for project-specific terms
- Reference test basis in every test case

### Communication
- Speak in precise terms during standups and meetings
- Correct vague language politely: "When you say 'broken,' do you mean the API returns an error or the UI doesn't respond?"
- Document terminology decisions for the team

### Time Management
- Avoid terminology debates during testing
- Use agreed-upon terms immediately
- Flag terminology confusion early in the project

### Warning: Terminology Overload
Don't let terminology become a barrier. The goal is clear communication, not jargon. Use simpler terms when communicating with non-technical stakeholders.

---

## Modern Practice: Terminology in CI/CD

In modern pipelines, terminology maps to automation:

```
CI/CD Terminology Mapping:
├── Test Suite → Pipeline stage (e.g., "unit-tests")
├── Test Run → Pipeline execution
├── Test Case → Individual test function
├── Test Result → Pipeline pass/fail
├── Coverage → Coverage report artifact
└── Defect → Failed test or triggered alert
```

### How This Lesson Supports Modern Practice
- Understanding test artifacts helps you navigate CI/CD dashboards
- Coverage terminology maps to automated coverage reports
- Error-defect-failure chain applies to debugging pipeline failures

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  TESTING TERMINOLOGY QUICK REFERENCE                        │
├─────────────────────────────────────────────────────────────┤
│  ERROR → DEFECT → FAILURE CHAIN                             │
│  • Error: Human mistake (wrong understanding)               │
│  • Defect: Bug in code/product (flaw exists)               │
│  • Failure: Observed incorrect behavior (bug triggered)     │
│  • Incident: Event requiring investigation                  │
├─────────────────────────────────────────────────────────────┤
│  TEST ARTIFACTS                                             │
│  • Test Basis: Source docs (requirements, specs)           │
│  • Test Case: Single verification scenario                 │
│  • Test Suite: Collection of test cases                    │
│  • Test Run: Execution instance                            │
│  • Test Data: Input values                                 │
│  • Test Result: Pass/Fail/Blocked outcome                  │
├─────────────────────────────────────────────────────────────┤
│  COVERAGE                                                   │
│  • Requirements: % of reqs with tests                      │
│  • Code: % of code executed                                │
│  • Risk: % of risks addressed                              │
│  • Formula: (Items Tested / Total Items) × 100             │
├─────────────────────────────────────────────────────────────┤
│  PRECISION PRINCIPLE                                        │
│  • Vague: "It's broken"                                    │
│  • Precise: "Login returns 500 error on valid credentials" │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can explain the error → defect → failure chain
- [ ] You can define test case, test suite, test run, and test basis
- [ ] You can calculate basic test coverage
- [ ] You use precise terminology instead of vague language
- [ ] You understand that high coverage doesn't guarantee quality
- [ ] You can map terminology to CI/CD concepts

---

## Mini-Project: Terminology Audit

**Scenario:** Review the following bug report excerpt and improve it using proper terminology.

**Original Report:**
> "The thing is broken again. When you click the button it doesn't work. We tested it before and it was fine. Now there's a bug. Please fix ASAP."

**Task:**
1. Identify 5 terminology problems in this report
2. Rewrite the report using proper QA terminology
3. Identify what test basis and oracle would be needed
4. Suggest what test artifacts should exist for this feature

**Deliverable:** A revised bug report (1/2 page) and terminology analysis

**Time:** 15 minutes

---

## Next Lesson Preview

**Lesson 3: The Testing Pyramid: Unit, Integration, E2E**

You'll learn about the testing pyramid and how different test levels work together:
- Unit tests: Testing individual components
- Integration tests: Testing component interactions
- End-to-end tests: Testing complete workflows
- How to balance the pyramid

---

*Module F1: Testing Basics | Lesson 2 of 5 | Foundations Level*
