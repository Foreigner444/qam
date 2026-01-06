# Lesson 6: Test Case Anatomy: Structure & Components

## Module F2: Test Case Design | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Write professional test cases with all required components
- Create clear, reproducible preconditions and steps
- Define verifiable expected results
- Incorporate test oracles into test case documentation

---

## Pattern: Test Case Template

```
Test Case Template:
├── ID: TC-[Module]-[Number]
├── Title: [Action] [Object] [Expected Result]
├── Priority: P1/P2/P3/P4
├── Test Basis: [Requirement/Story ID]
├── Oracle: [How do I know if this is correct?]
├── Preconditions: [Setup required before testing]
├── Test Data: [Specific inputs needed]
├── Steps:
│   1. [Action verb] [Object] [Details]
│   2. [Action verb] [Object] [Details]
│   3. [Verify] [Expected observation]
├── Expected Result: [Observable outcome]
├── Actual Result: [Fill during execution]
├── Status: [Pass/Fail/Blocked/Skipped]
├── Notes: [Environment, observations, related bugs]
└── Attachments: [Screenshots, logs, evidence]
```

---

## Core Concepts

### Test Case Components Explained

#### 1. Test Case ID
A unique identifier for tracking and reference.

```
ID Formats:
├── TC-001 (Simple sequential)
├── TC-LOGIN-001 (Module prefix)
├── TC-F2-001 (Feature prefix)
└── US-123-TC-01 (User story linked)
```

#### 2. Title
A concise description that tells you what the test verifies.

```
Title Formula: [Action] + [Object] + [Expected Outcome]

Good Titles:
├── "Verify login succeeds with valid credentials"
├── "Verify error displays for invalid email format"
├── "Verify search returns matching products"

Bad Titles:
├── "Test login" (too vague)
├── "Login functionality testing" (not specific)
├── "Check if it works" (meaningless)
```

#### 3. Priority
Importance of the test case for regression and release.

| Priority | Meaning | When to Run |
|----------|---------|-------------|
| P1 | Critical | Every build, smoke tests |
| P2 | High | Every release, regression |
| P3 | Medium | Full regression cycles |
| P4 | Low | When time permits |

#### 4. Test Basis
The source document this test case verifies.

```
Test Basis Examples:
├── "REQ-AUTH-001: User authentication"
├── "US-456: As a user, I can reset my password"
├── "Design spec v2.3, section 4.2"
└── "AC-3: Email validation enforced"
```

#### 5. Oracle
**Critical addition:** How you know if the result is correct.

```
Oracle Documentation:
├── "Specification: Login requirements doc v2.1"
├── "Consistency: Same behavior as v3.0"
├── "User Expectation: Standard login behavior"
└── "Regulatory: GDPR Article 17 compliance"
```

#### 6. Preconditions
Everything that must be true BEFORE the test starts.

```
Precondition Examples:
├── "User account exists: testuser@example.com"
├── "User is logged out"
├── "Product 'Widget A' exists with price $29.99"
├── "Browser cache and cookies cleared"
└── "Test environment: staging.example.com"
```

#### 7. Test Data
Specific values used in the test.

```
Test Data Examples:
├── "Username: testuser@example.com"
├── "Password: Test@123!"
├── "Credit Card: 4111-1111-1111-1111 (test)"
└── "Search query: 'blue widget'"
```

#### 8. Steps
Numbered actions with clear instructions.

```
Step Writing Rules:
├── Start with action verbs: Navigate, Click, Enter, Select, Verify
├── Be specific: "Click 'Submit' button" not "Click button"
├── One action per step
├── Include verification steps
└── Number steps sequentially
```

#### 9. Expected Result
The observable outcome if the test passes.

```
Expected Result Examples:
├── "User is redirected to dashboard"
├── "Error message displays: 'Invalid email format'"
├── "Order confirmation email received within 5 minutes"
└── "Search results show 3 products containing 'blue'"
```

#### 10. Status
The outcome of test execution.

| Status | Meaning |
|--------|---------|
| Pass | Expected result matches actual |
| Fail | Expected result doesn't match actual |
| Blocked | Cannot execute due to dependency |
| Skipped | Intentionally not executed |
| In Progress | Currently being executed |

---

## Analytical Thinking Framework

### Writing Testable Steps

**Input → Action → Output pattern:**

```
For each test step:
├── INPUT: What data or state is needed?
├── ACTION: What does the tester do?
└── OUTPUT: What should happen?
```

### Oracle Integration in Test Cases

Connect every expected result to an oracle:

| Expected Result | Oracle | Validation |
|-----------------|--------|------------|
| "Dashboard displays" | Specification | Requirement says redirect to dashboard |
| "Error message shown" | Specification | Error handling spec defines message |
| "Previous data preserved" | Consistency | Same as previous version |
| "Confirmation modal appears" | User Expectation | Standard UX pattern |

---

## Micro-Execution Drills

### Drill 1: Identify Missing Components (3 minutes)

What's missing from this test case?

```
Title: Test login
Steps:
1. Go to the page
2. Enter stuff
3. Click button
Expected: It works
```

**Model Solution:**
Missing components:
- ID (no tracking identifier)
- Priority (not ranked)
- Test Basis (no requirement link)
- Oracle (no validation source)
- Preconditions (no setup defined)
- Test Data (no specific values)
- Specific steps (vague actions)
- Specific expected result ("it works" is not measurable)

### Drill 2: Rewrite Bad Title (2 minutes)

Improve these test case titles:

| Bad Title | Good Title |
|-----------|------------|
| "Test password" | ? |
| "Login test #3" | ? |
| "Check email functionality" | ? |

**Model Solution:**
| Bad Title | Good Title |
|-----------|------------|
| "Test password" | "Verify password change succeeds with valid current password" |
| "Login test #3" | "Verify login fails with incorrect password" |
| "Check email functionality" | "Verify confirmation email sent after registration" |

### Drill 3: Write Preconditions (3 minutes)

Write preconditions for: "Test adding item to shopping cart"

**Model Solution:**
```
Preconditions:
1. User account exists: shopper@example.com
2. User is logged in
3. Product "Blue Widget" exists with SKU: BW-001
4. Product "Blue Widget" has stock quantity > 0
5. Shopping cart is empty
6. Browser: Chrome latest
7. Environment: staging.example.com
```

### Drill 4: Complete the Test Case (5 minutes)

Complete this test case for "Password reset":

```
ID: TC-AUTH-015
Title: ?
Priority: ?
Test Basis: ?
Oracle: ?
Preconditions: ?
Test Data: ?
Steps: ?
Expected Result: ?
```

**Model Solution:**
```
ID: TC-AUTH-015
Title: Verify password reset email sent for valid registered email
Priority: P1
Test Basis: US-089: User can reset forgotten password
Oracle: Specification - Password reset requirements v1.2

Preconditions:
- User account exists: testuser@example.com
- User has access to email inbox
- User is logged out
- Browser cache cleared

Test Data:
- Email: testuser@example.com
- Environment: staging.example.com

Steps:
1. Navigate to staging.example.com/login
2. Click "Forgot Password?" link
3. Enter email: testuser@example.com
4. Click "Send Reset Link" button
5. Check email inbox for testuser@example.com
6. Verify email received within 5 minutes

Expected Result:
- Success message displays: "Reset link sent to your email"
- Email received with subject: "Password Reset Request"
- Email contains reset link valid for 24 hours
```

---

## Deep Dive: Writing Effective Steps

### The Action Verb Library

```
Navigation:
├── Navigate to [URL]
├── Open [page/screen]
├── Go to [section]
└── Access [feature]

Interaction:
├── Click [button/link]
├── Enter [value] in [field]
├── Select [option] from [dropdown]
├── Check/Uncheck [checkbox]
├── Upload [file]
└── Drag [element] to [destination]

Verification:
├── Verify [element] displays
├── Confirm [message] appears
├── Check [value] equals [expected]
├── Validate [state] is [condition]
└── Assert [element] is [visible/enabled/selected]
```

### Common Step Writing Mistakes

| Mistake | Problem | Better |
|---------|---------|--------|
| "Fill in the form" | Too vague | "Enter 'John' in First Name field" |
| "Do step 1-5 from TC-001" | Creates dependency | Write out the steps |
| "Click somewhere" | Not specific | "Click 'Submit Order' button" |
| "Check it works" | Not verifiable | "Verify success message displays" |
| Multiple actions in one step | Hard to identify failure point | One action per step |

### Mental Model: Test Case as Recipe

Think of a test case like a cooking recipe:
- **Title:** Name of the dish
- **Preconditions:** Ingredients and equipment ready
- **Steps:** Numbered cooking instructions
- **Expected Result:** What the finished dish looks like

A recipe someone else can follow should produce the same result every time.

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Peer review | Another tester executes your case | Before finalizing | Ambiguous steps, missing info |
| Self-execution | Execute your own test case | After writing | Missing preconditions, unclear steps |
| Requirement mapping | Link each TC to requirement | Traceability review | Orphan tests, untested requirements |
| Oracle audit | Check each TC has oracle | Quality review | Missing validation source |
| Coverage check | Map TCs to features | Planning | Feature gaps |

---

## Bug Triage: Test Case Quality

### Signs of Poor Test Cases

| Problem | Symptom | Fix |
|---------|---------|-----|
| Vague steps | Different testers get different results | Make steps specific |
| Missing preconditions | Test fails on setup | Document all prerequisites |
| No oracle | Testers unsure if pass/fail | Add oracle reference |
| Missing test data | Testers make up values | Specify exact data |
| Compound steps | Can't identify failure point | Split into single actions |

### Test Case Review Checklist

```
Test Case Quality Checklist:
├── [ ] ID is unique and follows convention
├── [ ] Title describes what is tested
├── [ ] Priority is assigned
├── [ ] Test basis links to requirement
├── [ ] Oracle is specified
├── [ ] Preconditions are complete
├── [ ] Test data is specific
├── [ ] Steps use action verbs
├── [ ] Each step has one action
├── [ ] Expected result is measurable
└── [ ] Another tester could execute without questions
```

---

## Professional Habits

### Documentation
- Use templates consistently
- Version control test cases
- Update test cases when requirements change
- Archive obsolete test cases (don't delete)

### Communication
- Review test cases with developers before writing code
- Share test cases in sprint planning
- Use test cases as communication tool in Three Amigos

### Time Management
- Write test cases during story grooming
- Don't over-detail low-priority tests
- Use test case templates to speed writing
- Estimate: ~15-30 minutes per detailed test case

### Warning: Over-Engineering
Not every test needs exhaustive documentation. Exploratory testing uses light charters, not heavy test cases. Match documentation to context.

---

## Modern Practice: Test Cases in Agile

```
Agile Test Case Patterns:
├── ACCEPTANCE CRITERIA as Test Cases:
│   └── Given-When-Then format
│
├── EXAMPLE MAPPING:
│   └── Story → Rules → Examples → Questions
│
├── BEHAVIOR-DRIVEN:
│   └── Feature files with scenarios
│
└── LIGHTWEIGHT CHECKLISTS:
    └── For exploratory testing
```

### Given-When-Then Format

```
Feature: User Login

Scenario: Successful login with valid credentials
  Given the user is on the login page
  And a valid user account exists
  When the user enters valid username and password
  And clicks the login button
  Then the user is redirected to the dashboard
  And a welcome message displays
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  TEST CASE ANATOMY QUICK REFERENCE                          │
├─────────────────────────────────────────────────────────────┤
│  REQUIRED COMPONENTS                                        │
│  • ID: Unique identifier (TC-MODULE-001)                    │
│  • Title: [Action] [Object] [Result]                        │
│  • Priority: P1 (critical) → P4 (low)                       │
│  • Test Basis: Requirement/Story link                       │
│  • Oracle: How you know it's correct                        │
│  • Preconditions: Setup before testing                      │
│  • Test Data: Specific values                               │
│  • Steps: Numbered actions                                  │
│  • Expected Result: Measurable outcome                      │
├─────────────────────────────────────────────────────────────┤
│  STEP WRITING                                               │
│  • Start with action verb                                   │
│  • One action per step                                      │
│  • Be specific (Click 'Submit' not Click button)            │
├─────────────────────────────────────────────────────────────┤
│  ACTION VERBS                                               │
│  Navigate, Click, Enter, Select, Verify, Check, Upload      │
├─────────────────────────────────────────────────────────────┤
│  QUALITY CHECK                                              │
│  Can another tester execute without asking questions?       │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can write a complete test case with all components
- [ ] You can write clear, specific preconditions
- [ ] You can write steps using proper action verbs
- [ ] You can define measurable expected results
- [ ] You include oracle documentation in test cases
- [ ] Another tester could execute your test cases without questions

---

## Mini-Project: Write a Test Suite

**Scenario:** Write test cases for a "User Registration" feature.

**Requirements:**
- User provides: email, password, confirm password, name
- Email must be valid format
- Password must be 8+ characters with 1 uppercase, 1 number
- Password and confirm password must match
- Email must not already be registered
- Successful registration sends confirmation email

**Task:**
Write 5 test cases covering:
1. Successful registration (happy path)
2. Invalid email format
3. Password too short
4. Password mismatch
5. Email already registered

**For each test case, include:**
- All required components from the template
- Explicit oracle reference
- Specific test data
- Clear expected results

**Deliverable:** 5 complete test cases

**Time:** 35 minutes

---

## Next Lesson Preview

**Lesson 7: Equivalence Partitioning: Grouping Inputs**

You'll learn a fundamental test design technique:
- What is equivalence partitioning?
- How to identify valid and invalid partitions
- Efficient test coverage through partitioning
- Common partitioning mistakes

---

*Module F2: Test Case Design | Lesson 6 of 5 | Foundations Level*
