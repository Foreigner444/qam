# Lesson 21: Test Execution Basics: Setup, Run, Verify

## Module 1: Test Execution | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Execute tests following a structured Setup → Run → Verify workflow
- Prepare test environments and preconditions properly
- Run tests systematically and capture results accurately
- Verify expected outcomes against actual results
- Document execution status with appropriate detail

---

## Pattern: The Test Execution Flow

```
Test Execution Pattern:
├── SETUP: Prepare environment and preconditions
│   ├── Environment ready (correct URL, credentials)
│   ├── Test data created or loaded
│   ├── Preconditions satisfied
│   └── Dependencies available
├── RUN: Execute test steps precisely
│   ├── Follow steps exactly as written
│   ├── Note any deviations
│   ├── Capture evidence during execution
│   └── Record timing observations
├── VERIFY: Compare actual vs expected
│   ├── Check all verification points
│   ├── Apply appropriate oracle
│   ├── Document pass/fail/blocked
│   └── Note any anomalies
└── DOCUMENT: Record results and observations
    ├── Update test status
    ├── Attach evidence
    ├── Log blockers/issues
    └── Note next actions
```

---

## Core Concepts

### The Setup Phase

Setup is the foundation of reliable test execution. A test that starts from an unknown state produces unreliable results.

**Setup Checklist:**
| Category | Verification | Example |
|----------|--------------|---------|
| Environment | Correct target system | Staging URL, not production |
| Authentication | Valid test credentials | Test user logged in |
| Test Data | Required data exists | Product catalog loaded |
| Dependencies | External systems available | Payment gateway accessible |
| State | Clean starting state | Cart is empty |
| Tools | Capture tools ready | Screenshot tool open |

### The Run Phase

Execution requires precision and discipline. Small deviations can invalidate results.

**Run Principles:**
1. **Follow steps exactly** — Don't skip steps, even if you think they're unnecessary
2. **One test at a time** — Don't run multiple tests simultaneously unless designed for it
3. **Capture in real-time** — Take screenshots/notes AS you execute, not after
4. **Note deviations** — If you couldn't follow a step exactly, document why

### The Verify Phase

Verification is where you apply test oracles to determine if the test passed.

```
Verification Decision Tree:
├── Did the actual result match expected?
│   ├── YES → Pass (but check all verification points)
│   ├── NO → Fail (document the difference)
│   └── COULDN'T VERIFY → Blocked (document why)
│
└── Which oracle applies?
    ├── Specification Oracle: "Spec says X, system shows X"
    ├── Consistency Oracle: "Behaves same as before"
    └── User Expectation Oracle: "Reasonable user would expect this"
```

---

## Analytical Thinking Framework

### Risk Assessment for Execution

Before executing tests, assess risks:

| Risk | Impact | Mitigation |
|------|--------|------------|
| Wrong environment | Test results invalid | Verify URL/environment indicator |
| Stale test data | False failures | Refresh data before suite |
| Missing preconditions | Blocked tests | Run setup verification first |
| Shared test environment | Interference | Coordinate with team |

### Oracle Integration for Verification

When verifying results, explicitly identify your oracle:

```
Verification with Oracle:
├── Expected Result: "User sees confirmation message"
├── Actual Result: "Confirmation message displayed"
├── Oracle Used: Specification Oracle (AC-123)
├── Oracle Source: User story acceptance criteria
└── Verdict: PASS
```

---

## Micro-Execution Drills

### Drill 1: Setup Verification (3 minutes)

You're about to test a shopping cart feature. Identify what's missing in this setup:
- Browser: Chrome
- URL: https://staging.store.com
- Logged in: No

**What's needed before you can test "Add to Cart"?**

**Model Solution:**
Missing setup items:
1. **Authentication** — Need to log in as test user (some carts require auth)
2. **Test data verification** — Confirm products exist in catalog
3. **Cart state** — Verify cart is empty (clean state)
4. **Environment confirmation** — Verify staging badge/indicator visible
5. **Dependencies** — Check inventory service is responding

---

### Drill 2: Step Execution Analysis (3 minutes)

A test step says: "Click the Submit button"
You notice two Submit buttons on the page.

**What should you do?**

A) Click the first one you see
B) Click both and see what happens
C) Stop and report a test case defect
D) Make an assumption and document it

**Model Solution:**
**C) Stop and report a test case defect**

The test case is ambiguous. You should:
1. Stop execution for this test
2. Mark test as "Blocked - Ambiguous Step"
3. Report to test case author for clarification
4. Document which Submit buttons exist (with screenshot)

Never guess — ambiguous tests produce unreliable results.

---

### Drill 3: Verification Classification (4 minutes)

Classify each scenario as PASS, FAIL, or BLOCKED:

| Scenario | Status |
|----------|--------|
| Expected: "Success message appears" / Actual: "Success message appears" | ? |
| Expected: "Page loads in <2s" / Actual: "Page loads in 2.3s" | ? |
| Expected: "User redirected to dashboard" / Actual: Server error 500 | ? |
| Expected: "Email sent to user" / Actual: Can't access email server | ? |

**Model Solution:**
| Scenario | Status | Reasoning |
|----------|--------|-----------|
| Success message appears | PASS | Actual matches expected |
| Page loads in 2.3s | FAIL | 2.3s > 2s threshold exceeded |
| Server error 500 | FAIL | Error instead of expected redirect |
| Can't access email server | BLOCKED | Cannot verify outcome (not FAIL) |

---

### Drill 4: Document Results (5 minutes)

You executed a test and observed:
- Expected: "Price updates when quantity changes"
- Actual: Price didn't update until page refresh

Write a proper test result entry.

**Model Solution:**
```
Test ID: TC-CART-042
Title: Cart price updates on quantity change
Status: FAIL
Executed By: [Your name]
Executed On: [Date/Time]
Environment: Staging (Chrome 120, Windows 11)

Steps Executed:
1. ✓ Navigate to cart with 1 item ($25.00)
2. ✓ Change quantity from 1 to 3
3. ✗ Verify total updates to $75.00

Expected Result: Total price updates immediately to $75.00
Actual Result: Total remained $25.00 until manual page refresh
Oracle Used: Specification Oracle (FR-CART-12: "Real-time price updates")

Evidence: Screenshot attached showing quantity=3, price=$25.00
Notes: Manual refresh did show correct $75.00 total

Linked Bug: BUG-2847 (created)
```

---

## Deep Dive

### How Test Execution Works

Test execution is a **controlled experiment**:
1. **Control variables** (environment, data, preconditions)
2. **Apply treatment** (execute test steps)
3. **Measure outcomes** (actual results)
4. **Compare to hypothesis** (expected results)

Poor control of variables leads to unreliable results — you won't know if a failure is a real bug or a test problem.

### Mental Model: The Test Execution State Machine

```
Test States:
[Not Run] → [In Progress] → [Pass]
                         → [Fail]
                         → [Blocked]
                         
Blocked ≠ Fail:
- Blocked: Couldn't complete execution (external issue)
- Fail: Completed execution, result wrong (potential bug)
```

### When This Pattern Doesn't Apply

- **Exploratory testing** — You're discovering tests, not executing pre-written ones
- **Ad-hoc investigation** — You're debugging, not verifying
- **Automation** — Scripts handle setup/run/verify differently

### Efficiency Considerations

**Speed vs. Thoroughness Trade-offs:**
| Situation | Approach |
|-----------|----------|
| Smoke test | Fast execution, basic verification |
| Regression test | Thorough execution, full verification |
| Critical path | Extra evidence, detailed documentation |
| Time-constrained | Focus on highest-risk areas |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Environment verification | Check URL, version indicators | Before any execution | Correct target system |
| Network tab | F12 → Network | During execution | Failed requests, slow responses |
| Console log | F12 → Console | When behavior seems wrong | JavaScript errors, warnings |
| State inspection | Check localStorage, cookies | When state seems inconsistent | Stale or missing data |
| Screenshot capture | Before/during/after steps | Evidence collection | Visual proof of state |
| Timestamp logging | Note time of actions | Performance issues | Timing correlations |
| Video recording | Record entire session | Complex/intermittent issues | Full execution context |
| Database queries | Direct DB access (if available) | Data verification | Backend state confirmation |

---

## Bug Triage for Test Execution

### Execution-Related Issues

| Issue | Is It a Bug? | Action |
|-------|--------------|--------|
| Test can't start due to missing data | Test issue | Fix test data/preconditions |
| Step is ambiguous | Test issue | Clarify test case |
| Feature behaves differently than expected | Likely bug | Investigate and report |
| Environment is unstable | Environment issue | Report to DevOps |
| Unexpected error message | Likely bug | Capture and report |
| Different behavior in different browsers | Likely bug | Test cross-browser, report |

### Severity Assessment During Execution

```
Quick Severity Check:
├── Does it block critical user flow? → High/Critical
├── Is there a workaround? → Medium if yes
├── Is it visual-only? → Low
└── Does it cause data loss? → Critical
```

---

## Professional Habits

### Documentation Habit
- **Do:** Record actual time spent per test for estimation improvement
- **Do:** Capture screenshots at key verification points
- **Do:** Note environment details on first test of session
- **Warning:** Don't over-document passing tests; focus detail on failures

### Communication Habit
- **Do:** Report blockers immediately — don't wait until end of day
- **Do:** Update test status in real-time in test management tool
- **Do:** Flag tests that reveal new information about requirements

### Time Management Habit
- **Do:** Set time limits for blocked tests — don't spend hours on setup
- **Do:** Execute critical path tests first in time-constrained situations
- **Warning:** Don't rush through setup to "save time" — setup errors waste more time

### Warning Signs
- Finding yourself "interpreting" test steps → Test case needs revision
- Marking tests as "Passed with notes" frequently → Tests may be poorly designed
- Tests failing due to environment issues → Report infrastructure problems

---

## Modern Practice

### Test Execution in CI/CD Context

Even manual tests exist in automated pipelines:
- **Know your pipeline stage:** When do manual tests run in release process?
- **Understand automation coverage:** Which tests are automated vs manual?
- **Coordinate timing:** Manual tests shouldn't block pipeline unnecessarily

### Shift-Left Execution

```
Traditional: Code → Build → Test → Release
Shift-Left: Test ideas during design → Test during development → Test at build
```

Early execution feedback catches issues when they're cheapest to fix.

### Observability During Execution

Modern testers use observability tools during execution:
- **Error tracking (Sentry):** Check for backend errors during your tests
- **Logs:** Correlate your test actions with server logs
- **Metrics:** Note response times, resource usage

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│              TEST EXECUTION QUICK REFERENCE                 │
├─────────────────────────────────────────────────────────────┤
│  SETUP (Before Running):                                    │
│  □ Environment verified (URL, version)                      │
│  □ Credentials ready and working                            │
│  □ Test data exists and is correct                          │
│  □ Preconditions satisfied                                  │
│  □ Capture tools ready                                      │
│                                                             │
│  RUN (During Execution):                                    │
│  □ Follow steps EXACTLY as written                          │
│  □ Capture evidence in real-time                            │
│  □ Note any deviations or observations                      │
│  □ One test at a time                                       │
│                                                             │
│  VERIFY (After Steps):                                      │
│  □ Check ALL verification points                            │
│  □ Identify oracle used                                     │
│  □ Document PASS / FAIL / BLOCKED                           │
│  □ Attach evidence to failures                              │
│                                                             │
│  BLOCKED vs FAIL:                                           │
│  • BLOCKED = Couldn't complete (external issue)             │
│  • FAIL = Completed, result wrong (potential bug)           │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Explain the three phases of test execution (Setup, Run, Verify)
- [ ] Create a setup checklist for a given feature
- [ ] Distinguish between PASS, FAIL, and BLOCKED status
- [ ] Document a test result with appropriate detail
- [ ] Identify which oracle you're using for verification
- [ ] Recognize when a test case is ambiguous and needs revision

---

## Mini-Project: Execute a Login Test Suite (25 minutes)

### Scenario
Execute this 3-test suite for a login feature. Document your results.

### Test Environment
Use any public demo site with login (e.g., saucedemo.com, practicetestautomation.com)

### Test Cases to Execute

**TC-LOGIN-001: Valid Login**
- Precondition: Valid test account exists
- Steps: Navigate to login → Enter valid credentials → Click Login
- Expected: User is logged in and sees dashboard/home

**TC-LOGIN-002: Invalid Password**
- Precondition: Valid username known
- Steps: Navigate to login → Enter valid user, wrong password → Click Login
- Expected: Error message displayed, user not logged in

**TC-LOGIN-003: Empty Fields**
- Precondition: None
- Steps: Navigate to login → Leave fields empty → Click Login
- Expected: Validation message appears

### Deliverables
1. **Setup documentation** — Environment, credentials, tools used
2. **Execution log** — For each test: status, actual result, oracle used
3. **Evidence** — At least one screenshot per test
4. **Issues found** — Any bugs or test case problems

### Evaluation Criteria
- [ ] Setup clearly documented before execution started
- [ ] Each test has clear PASS/FAIL/BLOCKED status
- [ ] Oracle identified for each verification
- [ ] Evidence attached for all tests
- [ ] Any issues properly categorized (bug vs test issue)

---

## Next Lesson Preview

In **Lesson 22: Smoke Testing: Quick Health Checks**, you'll learn how to rapidly verify that critical functionality works before deeper testing begins — the first line of defense against broken builds.
