# Lesson 23: Regression Testing: Protecting What Works

## Module 1: Test Execution | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Define regression testing and explain its critical importance
- Select tests for regression suites based on risk and coverage
- Execute regression tests efficiently within time constraints
- Identify regression bugs and distinguish them from new bugs
- Maintain regression test suites over time

---

## Pattern: The Regression Testing Framework

```
Regression Testing Pattern:
├── PURPOSE: "Did we break anything that used to work?"
│   └── Verify existing functionality after changes
├── TRIGGER: Any code change
│   ├── New features
│   ├── Bug fixes
│   ├── Refactoring
│   ├── Dependency updates
│   └── Configuration changes
├── SCOPE: Previously working features
│   ├── Direct: Areas changed
│   ├── Related: Connected features
│   └── Core: Always-test critical paths
└── STRATEGY: Risk-based selection
    ├── Full regression (releases)
    ├── Partial regression (daily)
    └── Targeted regression (hotfixes)
```

---

## Core Concepts

### What is Regression Testing?

Regression testing verifies that **previously working functionality still works** after code changes. The term "regression" means going backward — features that once worked now fail.

> **Key Insight:** Every code change can potentially break something, even changes unrelated to the broken area. Software is interconnected.

### Why Regression Happens

| Cause | Example | How to Catch |
|-------|---------|--------------|
| Code side effects | Fixing A breaks B | Test related features |
| Shared dependencies | Updated library breaks features using it | Dependency impact analysis |
| Database changes | Schema change breaks queries | Data layer tests |
| Configuration drift | Environment variable change | Configuration tests |
| Merge conflicts | Incorrectly resolved merge | Integration tests |

### Types of Regression Testing

```
Regression Testing Types:
├── Full Regression
│   ├── When: Major releases, significant changes
│   ├── Scope: Entire test suite
│   └── Time: Hours to days
│
├── Partial Regression
│   ├── When: Sprint releases, medium changes
│   ├── Scope: Critical + affected areas
│   └── Time: 2-4 hours
│
├── Targeted Regression
│   ├── When: Hotfixes, small changes
│   ├── Scope: Changed area + immediate dependencies
│   └── Time: 30 min - 2 hours
│
└── Automated Regression
    ├── When: Every build (CI/CD)
    ├── Scope: Automatable test cases
    └── Time: Minutes (parallel execution)
```

---

## Analytical Thinking Framework

### Regression Risk Assessment

When changes occur, assess regression risk:

```
Change Impact Analysis:
├── What was changed?
│   ├── Code files modified
│   ├── Database changes
│   └── Configuration changes
├── What does it affect?
│   ├── Direct dependencies
│   ├── Shared components
│   └── Integration points
├── What's the blast radius?
│   ├── Single feature
│   ├── Multiple features
│   └── System-wide
└── Historical bugs?
    ├── Has this area regressed before?
    └── What caught it last time?
```

### Test Selection Matrix

| Change Type | Regression Scope | Priority Areas |
|-------------|------------------|----------------|
| New feature | Feature + integrations + core paths | New feature, connected features |
| Bug fix | Fixed area + reporter's scenario + related | Specific fix, similar scenarios |
| Refactoring | All areas using refactored code | Performance, correctness |
| Library update | All features using library | Breaking changes documented |
| Performance fix | Performance + functionality | Ensure functionality preserved |

### Oracle Application for Regression

Regression testing primarily uses these oracles:

| Oracle | Application | Question |
|--------|-------------|----------|
| **Historical** | Compare to previous version | "Did it work before?" |
| **Consistency** | Same input, same output | "Does it behave the same?" |
| **Specification** | Requirements still met | "Does it still meet specs?" |

---

## Micro-Execution Drills

### Drill 1: Identify Regression Risk (3 minutes)

A developer fixed a bug in the password reset email feature. What should you regression test?

**List at least 5 areas to test:**

**Model Solution:**
1. **Password reset flow** — The fixed feature (direct)
2. **Login with reset password** — User journey completion
3. **Other emails** — Registration, notifications (shared email service)
4. **Forgot password link** — Related feature
5. **Password change from profile** — Related password functionality
6. **Email templates** — If changed, all email appearance
7. **Rate limiting** — If touched, verify still working

**Risk reasoning:** Email services are often shared — changing one email could affect all emails.

---

### Drill 2: Regression vs. New Bug (3 minutes)

Classify each scenario as REGRESSION or NEW BUG:

| Scenario | Classification |
|----------|----------------|
| Login stopped working after security update | ? |
| New search feature doesn't handle special characters | ? |
| Checkout page broken after unrelated UI change | ? |
| Export feature fails after being added | ? |

**Model Solution:**
| Scenario | Classification | Reasoning |
|----------|----------------|-----------|
| Login stopped working after security update | REGRESSION | Was working, now broken |
| New search feature doesn't handle special characters | NEW BUG | Never worked, new feature |
| Checkout page broken after unrelated UI change | REGRESSION | Previously working feature broke |
| Export feature fails after being added | NEW BUG | Brand new feature, not regression |

---

### Drill 3: Prioritize Regression Suite (4 minutes)

Time constraint: 2 hours. Full regression takes 6 hours. 
Recent change: Updated payment gateway integration.

**Prioritize these tests (1=must run, 2=should run, 3=if time permits):**

| Test Area | Priority |
|-----------|----------|
| Payment processing | ? |
| User registration | ? |
| Product browsing | ? |
| Order history | ? |
| Shopping cart | ? |
| Admin reports | ? |
| Email notifications | ? |

**Model Solution:**
| Test Area | Priority | Reasoning |
|-----------|----------|-----------|
| Payment processing | 1 | Directly affected by change |
| Shopping cart | 1 | Feeds into payment, high integration |
| Order history | 2 | Uses payment data |
| Email notifications | 2 | Triggered by payments (receipts) |
| User registration | 3 | Unrelated to payment |
| Product browsing | 3 | Unrelated to payment |
| Admin reports | 3 | May use payment data but lower risk |

---

### Drill 4: Write Regression Bug Report (5 minutes)

You're testing after a CSS update. The "Add to Cart" button works but now the "Checkout" button doesn't respond to clicks.

Write a regression-specific bug report:

**Model Solution:**
```
Title: [REGRESSION] Checkout - Button unresponsive after CSS update

Severity: Critical (blocks purchases)
Priority: P1 (revenue impact)
Type: REGRESSION

Last Known Good: Build 2.3.0 (March 1)
Broken Since: Build 2.3.1 (March 2 - CSS update)

Environment: 
- Staging: staging.store.com
- Chrome 120, Windows 11
- Build: 2.3.1

Steps to Reproduce:
1. Add any item to cart
2. Navigate to cart page
3. Click "Checkout" button
4. Observe button does not respond

Expected: Checkout flow begins
Actual: Button appears clickable but click has no effect

Evidence:
- Screenshot: Button appears normal
- Console: No JavaScript errors
- Network: No request sent on click
- Element inspector: Button missing click handler (see attached)

Previous Behavior:
- Verified working on Build 2.3.0 yesterday
- Same test user, same browser

Regression Likely Caused By:
- CSS update in build 2.3.1 may have affected button z-index or event handling
- Commit: [link to CSS commit if known]

Oracle: Historical Oracle - feature worked in previous build
```

---

## Deep Dive

### How Regression Occurs

```
Regression Mechanisms:
├── Direct Regression
│   └── Change in A breaks A
│       Example: Bug fix introduces new bug in same function
│
├── Indirect Regression  
│   └── Change in A breaks B
│       Example: Shared utility modified, multiple features break
│
├── Configuration Regression
│   └── Settings change breaks features
│       Example: Timeout reduced, slow operations fail
│
└── Dependency Regression
    └── External change breaks internal
        Example: API version upgrade changes response format
```

### Mental Model: The Domino Effect

Software is like a **network of dominoes**:
- Each piece (feature) connects to others
- Touching one piece can topple unexpected others
- The further away the domino, the harder to predict the fall
- Regression testing is checking if any dominoes fell

### When Full Regression is Mandatory

| Situation | Why Full Regression |
|-----------|---------------------|
| Major release | Comprehensive quality gate |
| Database migration | Data changes affect everything |
| Framework upgrade | Unknown breaking changes |
| Architecture change | All integrations potentially affected |
| After production incident | Confidence restoration |

### Regression Test Suite Maintenance

**Keeping suites healthy:**

| Activity | Frequency | Purpose |
|----------|-----------|---------|
| Remove obsolete tests | Each sprint | Tests for removed features |
| Update for changes | With each change | Keep tests accurate |
| Archive flaky tests | When identified | Don't block false positives |
| Add new tests | After bugs found | Cover gaps |
| Review prioritization | Quarterly | Ensure risk alignment |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Git diff analysis | Compare changed files | Before testing | What code was modified |
| Dependency graph | Trace component dependencies | Impact analysis | Connected features |
| Recent builds comparison | Test same scenario on old build | Confirming regression | When it stopped working |
| Change log review | Read commit messages | Root cause investigation | What was intended |
| Feature flag check | Verify flag states | If behavior seems random | Unintended flag changes |
| Configuration diff | Compare env configs | After deployment issues | Changed settings |
| Error tracking timeline | Check error spike timing | Correlating changes to failures | When errors started |
| Database migration logs | Review schema changes | Data-related issues | Breaking schema changes |

---

## Bug Triage for Regression Testing

### Regression Bug Severity

```
Regression Severity Assessment:
├── What was the original feature's criticality?
│   ├── Critical feature → Critical regression
│   └── Minor feature → Regression is lower severity
├── How many users affected?
│   ├── All users → Higher severity
│   └── Edge case → Lower severity
├── Is there a workaround?
│   ├── No → Higher severity
│   └── Yes → Can be lower priority
└── Data integrity impact?
    ├── Data loss/corruption → Critical
    └── Display only → Lower severity
```

### Regression Bug Report Essentials

**Always include for regression bugs:**
1. **Last known good version/date** — When did it work?
2. **First known broken version/date** — When did it break?
3. **Change correlation** — What changed between them?
4. **Comparison evidence** — Screenshots/logs from both versions

---

## Professional Habits

### Documentation Habit
- **Do:** Link regression bugs to the causing change/commit
- **Do:** Document which changes triggered which regression tests
- **Do:** Keep a "regression-prone areas" list for prioritization
- **Warning:** Don't skip documenting "obvious" regressions — patterns inform prevention

### Communication Habit
- **Do:** Alert developers immediately when regression found
- **Do:** Frame as "this change may have caused..." not "you broke..."
- **Do:** Share regression patterns with team for awareness

### Time Management Habit
- **Do:** Use risk-based selection when time-constrained
- **Do:** Run critical path tests first, expand if time allows
- **Warning:** Don't skip regression testing to meet deadlines — the bugs will be worse

### Warning Signs
- Same area regressing repeatedly → Architecture or code quality issue
- Regression suite growing unbounded → Need to optimize/automate
- Finding regressions in production → Regression coverage insufficient

---

## Modern Practice

### Regression in CI/CD

```
Automated Regression Pipeline:
[Code Push] → [Unit Tests] → [Integration Tests] → [Automated Regression]
                                                          │
                                                    [Gate: Pass?]
                                                          │
                                            ┌─────────────┴─────────────┐
                                            ↓                           ↓
                                      [Pass → Deploy]           [Fail → Block]
                                            ↓                           ↓
                                   [Manual Regression]          [Fix Required]
```

### Shift-Left Regression Prevention

```
Traditional: Code → Build → Test → Find Regression → Fix
Shift-Left: Review Change → Assess Risk → Target Tests → Code → Verify
```

**Preventing regression before it happens:**
- Review changes for side effect risks
- Require regression tests for risky changes
- Add tests for any bug found (prevent re-regression)

### Test Debt and Regression

Test debt affects regression coverage:

| Debt Type | Regression Impact | Action |
|-----------|-------------------|--------|
| Missing tests | Gaps in coverage | Add tests for uncovered areas |
| Flaky tests | False positives, ignored results | Fix or quarantine |
| Slow tests | Not run frequently | Optimize or parallelize |
| Outdated tests | False failures | Update or remove |

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│             REGRESSION TESTING QUICK REFERENCE              │
├─────────────────────────────────────────────────────────────┤
│  WHAT IS REGRESSION?                                        │
│  Previously working feature now broken after changes        │
│                                                             │
│  WHEN TO REGRESSION TEST:                                   │
│  • After any code change                                    │
│  • After bug fixes (verify fix + no new breaks)             │
│  • After dependency updates                                 │
│  • Before every release                                     │
│                                                             │
│  TEST SELECTION BY TIME:                                    │
│  • < 1 hour: Critical paths only                            │
│  • 1-2 hours: Critical + changed areas                      │
│  • 2-4 hours: Critical + changed + related                  │
│  • 4+ hours: Full regression                                │
│                                                             │
│  REGRESSION BUG REPORT MUST INCLUDE:                        │
│  • Last known good version                                  │
│  • First known broken version                               │
│  • What changed between them                                │
│  • Comparison evidence                                      │
│                                                             │
│  ORACLE: Historical + Consistency                           │
│  "It worked before, now it doesn't"                         │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Define regression testing and explain why it's essential
- [ ] Distinguish regression bugs from new feature bugs
- [ ] Select tests for a regression suite based on changes made
- [ ] Prioritize regression tests under time constraints
- [ ] Write a regression bug report with proper historical context
- [ ] Explain how regression testing fits in CI/CD pipelines

---

## Mini-Project: Regression Impact Analysis (30 minutes)

### Scenario
Your team is releasing a feature update. You need to plan regression testing.

### The Change
A developer modified the **user authentication system** to add two-factor authentication (2FA). Changes include:
- New 2FA code entry screen
- Modified login flow
- Changes to session management
- New user settings for 2FA preferences

### Deliverables

**Part 1: Impact Analysis (15 minutes)**
1. List all features that might be affected
2. Categorize by risk level (High/Medium/Low)
3. Justify your risk assessment

**Part 2: Regression Test Plan (15 minutes)**
1. Create prioritized list of regression tests
2. Estimate time for full vs. partial regression
3. Define which tests are critical path (must run)

### Template

```
IMPACT ANALYSIS
---------------
Directly Affected:
1. [Feature] - Risk: [H/M/L] - Why: [reason]

Indirectly Affected:
1. [Feature] - Risk: [H/M/L] - Why: [reason]

Unlikely but Possible:
1. [Feature] - Risk: [H/M/L] - Why: [reason]

REGRESSION TEST PLAN
--------------------
Time Available: [your estimate]

Critical Path (Must Run):
1. [Test area] - [Time estimate]

Should Run:
1. [Test area] - [Time estimate]

If Time Permits:
1. [Test area] - [Time estimate]
```

### Evaluation Criteria
- [ ] Impact analysis covers direct and indirect effects
- [ ] Risk levels justified with reasoning
- [ ] Regression tests prioritized by risk
- [ ] Time estimates are realistic
- [ ] Critical path tests would catch major regressions

---

## Next Lesson Preview

In **Lesson 24: Test Logging: Documenting Results**, you'll learn how to document test execution effectively — creating records that are useful for decision-making, not just compliance.
