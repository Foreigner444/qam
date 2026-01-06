# Lesson 12: Specification & Consistency Oracles

## Module F3: Test Oracles | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Apply the specification oracle for requirements-based testing
- Apply the consistency oracle for regression and data integrity testing
- Identify when each oracle type is appropriate
- Recognize limitations of each oracle type

---

## Pattern: Specification Oracle

```
Specification Oracle:
├── DEFINITION: Compare actual behavior to documented requirements
│
├── SOURCE: Requirements docs, user stories, acceptance criteria,
│           design specs, API contracts
│
├── USAGE: "The specification says X, but the system does Y"
│
├── STRENGTH: Explicit, verifiable, objective
│
└── LIMITATION: Only as good as the specification itself
```

---

## Core Concepts

### Specification Oracle Deep Dive

**When to use:** Whenever documented requirements exist

```
Specification Sources:
├── REQUIREMENTS DOCUMENTS
│   └── "REQ-001: User must provide email to register"
│
├── USER STORIES
│   └── "As a user, I can reset my password via email"
│
├── ACCEPTANCE CRITERIA
│   └── "Given valid credentials, user is logged in within 3 seconds"
│
├── DESIGN SPECIFICATIONS
│   └── "Button color: #007AFF (primary blue)"
│
├── API CONTRACTS
│   └── "POST /users returns 201 with user object"
│
└── REGULATORY REQUIREMENTS
    └── "WCAG 2.1 AA: Color contrast ratio 4.5:1"
```

**Bug report using specification oracle:**
> "Per acceptance criteria AC-5, the system should display 'Password changed successfully' message after password update. Actual behavior: No message displayed."

### Consistency Oracle Deep Dive

**When to use:** When expecting repeatable, predictable behavior

```
Consistency Oracle:
├── DEFINITION: Same input should produce same output
│
├── COMPARISON: Current vs. previous, Environment A vs. B
│
├── USAGE: "This worked before but now it's different"
│
├── STRENGTH: Catches regressions, data corruption
│
└── LIMITATION: Previous behavior might have been wrong
```

**Consistency oracle scenarios:**

| Scenario | Comparison |
|----------|------------|
| Regression testing | Current version vs. previous version |
| Multi-environment | Staging vs. production |
| Data integrity | Before and after operation |
| Cross-browser | Chrome vs. Firefox |
| Re-execution | Test run 1 vs. test run 2 |

**Bug report using consistency oracle:**
> "Searching for 'blue widget' returned 15 results on Monday but only 3 results today. No data changes occurred. Expected: Consistent results for identical query."

---

## Analytical Thinking Framework

### Choosing Between Specification and Consistency

```
Decision Tree:
│
├── Is there a documented requirement?
│   ├── YES → Use Specification Oracle
│   └── NO ↓
│
├── Did this work correctly before?
│   ├── YES → Use Consistency Oracle (previous as baseline)
│   └── NO ↓
│
├── Is there another environment/system to compare?
│   ├── YES → Use Consistency Oracle (comparative)
│   └── NO ↓
│
└── Consider other oracle types (next lessons)
```

### Combining Oracles

Often you'll use both together:

```
Combined Oracle Example:
├── Test: Verify order total calculation
│
├── Specification Oracle:
│   └── "Per spec 3.2: Total = Subtotal + Tax + Shipping"
│
└── Consistency Oracle:
    └── "Same order should produce same total every time"
```

### Oracle Strength Assessment

| Oracle Type | Objective? | Verifiable? | Documented? | Complete? |
|-------------|------------|-------------|-------------|-----------|
| Specification | ✅ High | ✅ High | ✅ Yes | ❌ Often incomplete |
| Consistency | ✅ High | ✅ High | ⚠️ Implicit | ⚠️ Assumes baseline correct |

---

## Micro-Execution Drills

### Drill 1: Identify the Appropriate Oracle (3 minutes)

For each scenario, choose Specification or Consistency oracle:

| Scenario | Oracle |
|----------|--------|
| Testing a new feature against user story | ? |
| Checking login works after code refactoring | ? |
| Verifying API matches OpenAPI schema | ? |
| Comparing search results between staging and production | ? |
| Testing password validation rules | ? |

**Model Solution:**
| Scenario | Oracle | Reasoning |
|----------|--------|-----------|
| Testing new feature against user story | Specification | Documented requirements |
| Checking login after refactoring | Consistency | Should work same as before |
| Verifying API matches OpenAPI schema | Specification | API contract is the spec |
| Comparing staging vs production | Consistency | Cross-environment comparison |
| Testing password validation rules | Specification | Validation rules are documented |

### Drill 2: Write Oracle Statements (4 minutes)

Write explicit oracle statements for these tests:

**Test 1:** Verify user profile displays email
**Test 2:** Verify sorting order unchanged after deployment

**Model Solution:**
```
Test 1: Verify user profile displays email
├── Oracle Type: Specification
├── Oracle Source: User Profile spec v2.1, Section 3
├── Oracle Statement: "The user profile page shall display 
│                      the user's email address in the 
│                      'Contact Information' section"
└── Verification: Check for email presence and correct value

Test 2: Verify sorting order unchanged after deployment
├── Oracle Type: Consistency
├── Oracle Source: Previous production behavior
├── Oracle Statement: "Product listing sorted by 'Price: Low to High'
│                      should return identical order before and after
│                      deployment for the same product set"
└── Verification: Compare result sets item by item
```

### Drill 3: Identify Oracle Limitations (3 minutes)

What could go wrong with these oracle applications?

| Oracle Application | Potential Problem |
|--------------------|-------------------|
| "Spec says button should be blue" | ? |
| "It worked this way in v1.0" | ? |
| "Same data in staging and production" | ? |

**Model Solution:**
| Oracle Application | Potential Problem |
|--------------------|-------------------|
| "Spec says button should be blue" | Spec might be outdated, color might be wrong in spec |
| "It worked this way in v1.0" | v1.0 behavior might have been a bug |
| "Same data in staging and production" | Data might have drifted, environments might have config differences |

### Drill 4: Bug Report with Oracle (4 minutes)

Write a bug report using specification oracle:

**Requirement:** "Password must be 8-20 characters with at least one uppercase letter and one number."
**Observed:** Password "ABCDEFGH" (all uppercase, no number) is accepted.

**Model Solution:**
```
Title: Password validation accepts password without number

Oracle Type: Specification
Oracle Source: Security Requirements v1.3, Section 2.1
Oracle Statement: "Password must be 8-20 characters with at least 
                   one uppercase letter and one number"

Test Data: "ABCDEFGH" (8 chars, all uppercase, no numbers)

Expected Result (per spec): 
├── Password rejected
└── Error: "Password must contain at least one number"

Actual Result:
├── Password accepted
└── Account created successfully

Evidence: [Screenshot of successful account creation]

Impact: Security vulnerability - weak passwords allowed
```

---

## Deep Dive: Specification Oracle Challenges

### Incomplete Specifications

```
What specs often miss:
├── Error handling: What happens when things go wrong?
├── Edge cases: What about empty, null, max values?
├── Concurrent operations: What if two users act simultaneously?
├── Performance: How fast should it be?
└── Negative cases: What should NOT be allowed?
```

**Strategy:** When spec is incomplete, document your assumption and seek clarification.

### Outdated Specifications

```
Signs of outdated spec:
├── Describes features that no longer exist
├── UI elements mentioned don't match current design
├── Business rules have changed
└── Technology stack has changed
```

**Strategy:** Always verify spec is current before using as oracle.

### Ambiguous Specifications

```
Ambiguous spec examples:
├── "System should respond quickly" ← How quickly?
├── "Display appropriate error message" ← What message?
├── "Handle invalid input gracefully" ← What does graceful mean?
└── "Support all major browsers" ← Which browsers?
```

**Strategy:** Flag ambiguity, get clarification, document interpretation.

---

## Deep Dive: Consistency Oracle Challenges

### The "Bug as Baseline" Problem

```
Dangerous assumption:
├── Previous behavior was correct
├── BUT: Previous behavior might have been a bug
└── RESULT: You treat correct behavior as a regression

Example:
├── v1.0: Displayed wrong date format (MM/DD/YYYY)
├── v1.1: Fixed to correct format (DD/MM/YYYY for UK)
├── Tester using consistency oracle: "REGRESSION!"
└── Reality: v1.1 is correct, v1.0 was the bug
```

**Strategy:** Validate baseline correctness before using as oracle.

### Environmental Differences

```
Factors that legitimately cause differences:
├── Configuration differences
├── Time zones
├── Data differences
├── Feature flags
├── User permissions
└── Cache state
```

**Strategy:** Understand what SHOULD be consistent vs. what might legitimately differ.

### Data-Dependent Consistency

```
Some outputs legitimately change:
├── Timestamps
├── Random IDs
├── User-generated content
├── Live data (stock prices, weather)
└── Cached values with TTL
```

**Strategy:** Identify stable vs. volatile data in comparisons.

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Spec diff | Compare old spec to new | Before testing | Spec changes |
| Version comparison | Run same test on two versions | Regression | Behavioral changes |
| Environment diff | Compare configs between envs | Consistency fails | Config differences |
| Data snapshot | Capture data before/after | Data integrity | Unexpected changes |
| Baseline validation | Verify baseline is correct | Before consistency testing | Baseline bugs |

---

## Bug Triage: Oracle-Based Classification

### Specification Bug vs. Code Bug

```
When behavior doesn't match spec:
├── OPTION A: Code is wrong (fix code)
├── OPTION B: Spec is wrong (fix spec)
└── How to determine?
    ├── Consult product owner
    ├── Check user expectation
    └── Review business intent
```

### Consistency Bug Classification

| Consistency Failure | Likely Cause | Action |
|---------------------|--------------|--------|
| Version to version | Regression | Report as bug |
| Environment to environment | Config issue | Investigate environment |
| Execution to execution | Flaky behavior | Document as intermittent |
| Browser to browser | Compatibility | Report with browser matrix |

---

## Professional Habits

### Documentation
- Always cite spec section in bug reports
- Document which version is the baseline for consistency
- Note any known spec ambiguities or gaps

### Communication
- Flag spec issues immediately
- Report consistency failures with comparison data
- Clarify whether you're testing spec vs. consistency

### Time Management
- Review specs before testing (not during)
- Automate consistency checks where possible
- Prioritize spec testing for new features, consistency for regression

### Warning: Oracle Overconfidence
Both specification and consistency oracles can be wrong:
- Specs can be outdated, incomplete, or incorrect
- Previous behavior can be buggy
- Always apply critical thinking

---

## Modern Practice: Automated Oracles

```
Specification Oracle Automation:
├── CONTRACT TESTING:
│   └── Automatically verify API responses match OpenAPI schema
│
├── SCHEMA VALIDATION:
│   └── Validate data structures against JSON Schema
│
└── ACCESSIBILITY TESTING:
    └── Automated WCAG compliance checking

Consistency Oracle Automation:
├── SNAPSHOT TESTING:
│   └── Compare current output to stored "golden" snapshot
│
├── VISUAL REGRESSION:
│   └── Compare screenshots between versions
│
└── DATABASE DIFFING:
    └── Compare table contents before/after
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  SPECIFICATION & CONSISTENCY ORACLES REFERENCE              │
├─────────────────────────────────────────────────────────────┤
│  SPECIFICATION ORACLE                                       │
│  • Use: When documented requirements exist                  │
│  • Source: Specs, user stories, API contracts              │
│  • Statement: "Per [source], the system should..."         │
│  • Pitfall: Spec may be outdated or incomplete             │
├─────────────────────────────────────────────────────────────┤
│  CONSISTENCY ORACLE                                         │
│  • Use: Regression, cross-environment, data integrity       │
│  • Source: Previous version, other environment             │
│  • Statement: "This previously did X, now it does Y"       │
│  • Pitfall: Previous behavior may have been wrong          │
├─────────────────────────────────────────────────────────────┤
│  DECISION GUIDE                                             │
│  • Documented requirement? → Specification                  │
│  • Checking for regression? → Consistency                   │
│  • Comparing environments? → Consistency                    │
│  • New feature testing? → Specification                     │
├─────────────────────────────────────────────────────────────┤
│  COMBINATION                                                │
│  Often use both: "Spec says X" AND "Should be consistent"  │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can apply the specification oracle with source references
- [ ] You can apply the consistency oracle for regression testing
- [ ] You can identify when each oracle is appropriate
- [ ] You understand the limitations of each oracle type
- [ ] You can write bug reports with explicit oracle documentation
- [ ] You know how to handle spec ambiguity or outdated baseline

---

## Mini-Project: Dual Oracle Testing

**Scenario:** You're testing a shopping cart calculation feature.

**Requirements:**
- Subtotal = Sum of (price × quantity) for all items
- Tax = Subtotal × 0.08 (8%)
- Shipping = $5.99 for orders under $50, FREE for $50+
- Total = Subtotal + Tax + Shipping

**Task:**
1. Write 3 test cases using specification oracle
2. Write 2 test cases using consistency oracle
3. Identify what could go wrong with each oracle
4. Create a combined oracle test that uses both
5. Document how you'd handle a conflict between the two oracles

**Deliverable:** Dual oracle test documentation

**Time:** 25 minutes

---

## Next Lesson Preview

**Lesson 13: Comparable Product & Historical Oracles**

You'll learn two more powerful oracle types:
- Comparable Product: Using similar software as reference
- Historical: Using previous versions as baseline
- When these oracles are your best option
- Pitfalls and best practices

---

*Module F3: Test Oracles | Lesson 12 of 5 | Foundations Level*
