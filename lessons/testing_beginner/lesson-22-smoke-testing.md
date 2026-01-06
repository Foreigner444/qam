# Lesson 22: Smoke Testing: Quick Health Checks

## Module 1: Test Execution | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Define smoke testing and explain its purpose in the testing process
- Design smoke test suites that cover critical functionality
- Execute smoke tests quickly and efficiently
- Make go/no-go decisions based on smoke test results
- Communicate smoke test outcomes effectively

---

## Pattern: The Smoke Test Framework

```
Smoke Test Pattern:
├── PURPOSE: "Does the build breathe?"
│   └── Quick validation before deeper testing
├── SCOPE: Critical paths only
│   ├── Core user journeys
│   ├── Authentication/access
│   ├── Key integrations
│   └── Must-work features
├── TIMING: Fast execution
│   ├── Minutes, not hours
│   ├── First test after deployment
│   └── Gate before regression
└── DECISION: Go/No-Go
    ├── Pass → Proceed to full testing
    └── Fail → Stop, investigate, report
```

---

## Core Concepts

### What is Smoke Testing?

Smoke testing is a **shallow but wide** testing approach that verifies the most critical functionality works before investing time in comprehensive testing.

> **Origin:** The term comes from hardware testing — if you turn on a new circuit and smoke comes out, stop testing immediately. The build is fundamentally broken.

### Smoke Testing Characteristics

| Characteristic | Description | Example |
|----------------|-------------|---------|
| **Breadth over depth** | Cover many areas lightly | Test login works, not all login scenarios |
| **Critical paths** | Focus on must-work features | Payment flow, not color preferences |
| **Fast execution** | Minutes, not hours | 15-30 minutes typical |
| **Binary outcome** | Go/No-Go decision | Proceed to regression or stop |
| **First line of defense** | Run before other tests | After every deployment |

### Smoke vs. Sanity vs. Regression

```
Testing Scope Comparison:
├── Smoke Testing:
│   ├── When: After every build/deployment
│   ├── Scope: Critical paths only
│   ├── Time: 15-30 minutes
│   └── Question: "Is it testable at all?"
│
├── Sanity Testing:
│   ├── When: After specific changes
│   ├── Scope: Changed areas + related features
│   ├── Time: 30-60 minutes
│   └── Question: "Does the fix/change work?"
│
└── Regression Testing:
    ├── When: Before releases
    ├── Scope: Full test suite
    ├── Time: Hours to days
    └── Question: "Is everything still working?"
```

---

## Analytical Thinking Framework

### Identifying Critical Paths for Smoke Tests

**Decision Framework:**

```
Should this be in smoke test?
├── Is it a core user journey?
│   ├── YES → Include
│   └── NO → Consider excluding
├── Would failure block all users?
│   ├── YES → Include (Critical)
│   └── NO → Lower priority
├── Is it a revenue-generating feature?
│   ├── YES → Include
│   └── NO → Consider excluding
└── Does it verify key integrations?
    ├── YES → Include
    └── NO → Regression only
```

### Risk-Based Smoke Test Design

| Risk Level | Include in Smoke? | Examples |
|------------|-------------------|----------|
| Critical | Always | Login, checkout, core data display |
| High | Usually | Search, navigation, notifications |
| Medium | Selectively | Preferences, history, reporting |
| Low | Never | Cosmetic features, edge cases |

### Oracle Selection for Smoke Tests

Smoke tests typically use these oracles:

| Oracle Type | Smoke Test Application |
|-------------|------------------------|
| **Specification** | Core functionality matches requirements |
| **Consistency** | Behaves same as previous known-good build |
| **User Expectation** | Basic user journeys complete successfully |

---

## Micro-Execution Drills

### Drill 1: Smoke Test Selection (3 minutes)

An e-commerce site has these features. Mark which belong in smoke test:

| Feature | Smoke Test? |
|---------|-------------|
| Browse product catalog | ? |
| Change password | ? |
| Add item to cart | ? |
| View order history | ? |
| Complete checkout | ? |
| Update profile photo | ? |

**Model Solution:**
| Feature | Smoke Test? | Reasoning |
|---------|-------------|-----------|
| Browse product catalog | ✓ YES | Core functionality, all users need it |
| Change password | ✗ NO | Important but not critical path |
| Add item to cart | ✓ YES | Core purchase journey |
| View order history | ✗ NO | Secondary feature |
| Complete checkout | ✓ YES | Revenue-critical, must-work |
| Update profile photo | ✗ NO | Non-critical feature |

---

### Drill 2: Smoke Test Timing (2 minutes)

A deployment to staging happens at 2:00 PM. Full regression takes 4 hours. Release is at 6:00 PM.

**When should smoke test run, and how long should it take?**

**Model Solution:**
- **Start smoke test:** 2:05 PM (immediately after deployment)
- **Maximum duration:** 20-30 minutes
- **Why:** 
  - Smoke at 2:05, complete by 2:30
  - If PASS → Start regression at 2:30, complete by 6:30 (might be tight)
  - If FAIL → 3.5 hours to fix and redeploy before trying again
  - Fast smoke gives maximum time for either regression or fixes

---

### Drill 3: Go/No-Go Decision (4 minutes)

Smoke test results for a banking app:

| Test | Result |
|------|--------|
| User can log in | PASS |
| Account balance displays | PASS |
| Transfer between accounts | FAIL - Error 500 |
| Bill pay | PASS |
| Logout | PASS |

**What is your recommendation and why?**

**Model Solution:**
**Recommendation: NO-GO — Do not proceed with testing**

**Reasoning:**
1. Transfer between accounts is a **critical banking function**
2. Error 500 indicates a **server-side failure**, not minor UI issue
3. Even though 4/5 passed, the failure is in a **core transaction feature**
4. Users will encounter this in normal usage

**Communication:**
"Smoke test failed. Account transfers returning Error 500. Recommend stopping deployment investigation before proceeding. 4/5 smoke tests passed but transfer failure is blocking."

---

### Drill 4: Design Smoke Suite (5 minutes)

Design a 5-test smoke suite for a task management app (like Trello/Asana).

**Consider:** What are the critical paths users must complete?

**Model Solution:**

```
Task Manager Smoke Test Suite (5 tests, ~15 min)

SM-001: User Authentication
├── Login with valid credentials
├── Oracle: Specification (users must be able to access)
└── Pass criteria: Dashboard loads after login

SM-002: Create Task
├── Create a new task with title
├── Oracle: User Expectation (core functionality)
└── Pass criteria: Task appears in task list

SM-003: View Tasks
├── Navigate to task list, verify tasks display
├── Oracle: Consistency (data persists)
└── Pass criteria: Previously created tasks visible

SM-004: Update Task
├── Change task status (e.g., to "Done")
├── Oracle: Specification (task management requires state changes)
└── Pass criteria: Status change persists

SM-005: Core Navigation
├── Navigate between main sections (tasks, projects, settings)
├── Oracle: User Expectation (navigation must work)
└── Pass criteria: All main sections accessible
```

---

## Deep Dive

### How Smoke Testing Works in the SDLC

```
Build Pipeline with Smoke Testing:
[Code Commit] → [Build] → [Deploy to Test] → [SMOKE TEST] → Gate
                                                    │
                                    ┌───────────────┴───────────────┐
                                    ↓                               ↓
                               [PASS]                           [FAIL]
                                    ↓                               ↓
                          [Regression Tests]              [Stop & Investigate]
                                    ↓                               ↓
                              [Release]                    [Fix & Redeploy]
```

### Mental Model: The Bouncer Analogy

Smoke testing is like a **bouncer at a club**:
- Quick check: "Are you on the list?" (Does it basically work?)
- Doesn't inspect every detail (not checking outfit, behavior)
- Binary decision: You're in or you're out
- Catches obvious problems before they waste everyone's time

### When Smoke Testing Isn't Enough

| Situation | Why Smoke Insufficient | What to Add |
|-----------|----------------------|-------------|
| Major feature release | Core paths may miss new functionality | Sanity tests for new features |
| Performance changes | Smoke doesn't measure performance | Performance spot-checks |
| Security patches | Functional tests miss security | Security verification |
| Data migration | Smoke doesn't validate data integrity | Data validation tests |

### Efficiency Considerations

**Optimizing Smoke Test Suites:**
- **Too few tests:** Miss critical failures
- **Too many tests:** Takes too long, loses "quick check" benefit
- **Sweet spot:** 5-15 tests, 15-30 minutes

**Anti-patterns:**
- Including edge cases (that's for regression)
- Testing non-critical features
- Comprehensive scenario coverage
- Multiple variations of same test

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Health check endpoints | GET /health or /status | First thing after deploy | Service availability |
| Error tracking dashboard | Check Sentry/Rollbar | Before starting tests | New errors since deployment |
| Deployment logs | Check CI/CD output | Smoke failure investigation | Deployment errors |
| Environment comparison | Compare with last known-good | When smoke suddenly fails | Configuration drift |
| Quick console check | F12 → Console | During smoke execution | JavaScript errors |
| Network tab monitoring | F12 → Network | During critical paths | Failed API calls |
| Database connectivity | Quick DB query | Integration failures | Database availability |
| Feature flag status | Check flag dashboard | Feature not appearing | Flag configuration |

---

## Bug Triage for Smoke Testing

### Smoke Test Failure Classification

| Failure Type | Action | Priority |
|--------------|--------|----------|
| **Core function broken** | Stop testing, alert team | P1 - Immediate |
| **Integration failure** | Investigate dependency | P1 - Block deployment |
| **Authentication broken** | Stop testing, critical bug | P1 - Immediate |
| **Environment issue** | Report to DevOps | P2 - Investigate |
| **Flaky test** | Note and proceed, investigate later | P3 - Don't block |

### Communicating Smoke Results

**Pass Communication:**
```
Smoke Test: PASS ✓
Build: v2.3.1 | Environment: Staging | Time: 18 minutes
5/5 tests passed. Proceeding to regression.
```

**Fail Communication:**
```
Smoke Test: FAIL ✗
Build: v2.3.1 | Environment: Staging
FAILED: User login (Error 500)
PASSED: 4/5 tests
Recommendation: Do not proceed. Investigate auth service.
```

---

## Professional Habits

### Documentation Habit
- **Do:** Keep smoke test results visible to whole team (Slack, dashboard)
- **Do:** Timestamp smoke runs for correlation with deployments
- **Do:** Track smoke test pass rate over time
- **Warning:** Don't over-document smoke tests — keep results simple

### Communication Habit
- **Do:** Announce smoke results immediately after completion
- **Do:** Include clear go/no-go recommendation
- **Do:** Tag relevant people when smoke fails
- **Warning:** Don't wait to report failures — time is critical

### Time Management Habit
- **Do:** Set strict time limit for smoke execution
- **Do:** Run smoke automatically on every deployment if possible
- **Warning:** Don't expand smoke scope to cover "just one more thing"

### Warning Signs
- Smoke tests taking over an hour → Suite is too large
- Frequent smoke failures on same test → Test may be flaky or area is unstable
- Smoke passing but regression failing immediately → Smoke coverage insufficient

---

## Modern Practice

### Smoke Testing in CI/CD

```
Modern Pipeline Smoke Integration:
[Commit] → [Build] → [Unit Tests] → [Deploy] → [Automated Smoke] → [Gate]
                                                       │
                                              [Pass/Fail Webhook]
                                                       │
                                              [Notify + Manual Tests]
```

**Automated vs. Manual Smoke:**
| Type | When to Use | Advantages |
|------|-------------|------------|
| Automated | Every deployment | Fast, consistent, always runs |
| Manual | Complex UI, first deploy to new env | Human judgment, visual verification |
| Hybrid | Best practice | Automated basics + manual critical paths |

### Feature Flags and Smoke Testing

When features are behind flags:
- **Include flag-on tests** for features being released
- **Verify flag-off** still shows correct default behavior
- **Test flag toggle** if rolling out gradually

### Observability-Assisted Smoke Testing

Modern smoke testing uses observability:
1. **Check error rates** before and after deployment
2. **Monitor latency metrics** for degradation
3. **Verify logs** show expected activity patterns

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│                SMOKE TESTING QUICK REFERENCE                │
├─────────────────────────────────────────────────────────────┤
│  WHAT IS SMOKE TESTING?                                     │
│  • Quick health check after deployment                      │
│  • Critical paths only (5-15 tests)                         │
│  • Fast execution (15-30 minutes)                           │
│  • Go/No-Go gate before deeper testing                      │
│                                                             │
│  WHAT TO INCLUDE:                                           │
│  ✓ Core user journeys                                       │
│  ✓ Authentication/login                                     │
│  ✓ Revenue-critical features                                │
│  ✓ Key integrations                                         │
│                                                             │
│  WHAT TO EXCLUDE:                                           │
│  ✗ Edge cases                                               │
│  ✗ Non-critical features                                    │
│  ✗ Performance testing                                      │
│  ✗ Comprehensive scenarios                                  │
│                                                             │
│  DECISION MATRIX:                                           │
│  • All tests pass → Proceed to regression                   │
│  • Critical test fails → Stop, investigate                  │
│  • Minor test fails → Judgment call, document               │
│                                                             │
│  TIMING:                                                    │
│  • Run: Immediately after every deployment                  │
│  • Duration: Maximum 30 minutes                             │
│  • Report: Immediately after completion                     │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Explain the purpose of smoke testing
- [ ] Distinguish smoke testing from sanity and regression testing
- [ ] Identify which features belong in a smoke test suite
- [ ] Make a go/no-go decision based on smoke test results
- [ ] Design a smoke test suite for a given application
- [ ] Communicate smoke test results effectively

---

## Mini-Project: Design and Execute Smoke Suite (30 minutes)

### Scenario
You've been asked to create a smoke test suite for a new deployment of a social media application (like Twitter/X).

### Application Features
- User registration and login
- Create/read/delete posts
- Follow/unfollow users
- Like posts
- Search for users/posts
- Edit profile
- Direct messages
- Notifications

### Deliverables

**Part 1: Design (15 minutes)**
1. Select 7-10 tests for your smoke suite
2. Justify each inclusion
3. Order tests by priority

**Part 2: Execute (15 minutes)**
Using a real social media site (or test.io, practicetestautomation.com):
1. Execute your smoke suite
2. Document results
3. Make go/no-go recommendation

### Evaluation Criteria
- [ ] Smoke suite covers critical paths
- [ ] Non-critical features excluded
- [ ] Suite is executable in 15-20 minutes
- [ ] Clear go/no-go recommendation provided
- [ ] Results communicated clearly

---

## Next Lesson Preview

In **Lesson 23: Regression Testing: Protecting What Works**, you'll learn how to verify that new changes haven't broken existing functionality — the guardian of software stability.
