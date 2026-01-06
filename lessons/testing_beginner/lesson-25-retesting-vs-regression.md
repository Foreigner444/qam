# Lesson 25: Retesting vs Regression: Know the Difference

## Module 1: Test Execution | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Distinguish between retesting and regression testing
- Know when to apply each type of testing
- Execute retesting to verify bug fixes effectively
- Combine retesting and regression in a test strategy
- Communicate the difference to stakeholders

---

## Pattern: Retesting vs. Regression Framework

```
Two Types of "Re-Testing":
├── RETESTING (Confirmation Testing)
│   ├── Focus: Did the specific fix work?
│   ├── Scope: Original bug scenario + variations
│   ├── Trigger: Bug marked as "Fixed"
│   ├── Oracle: Historical (was broken, now works)
│   └── Outcome: Bug Verified Fixed OR Reopened
│
└── REGRESSION Testing
    ├── Focus: Did the fix break anything else?
    ├── Scope: Related features + critical paths
    ├── Trigger: Any code change
    ├── Oracle: Consistency (still works as before)
    └── Outcome: No Regression OR New Bugs Found
```

---

## Core Concepts

### Retesting: Verifying the Fix

Retesting confirms that a **specific reported bug has been fixed**. You use the original bug report as your guide.

**Retesting Process:**
1. Find the original bug report
2. Recreate the original scenario exactly
3. Verify the bug no longer occurs
4. Test variations of the original scenario
5. Mark bug as Verified Fixed or Reopen

### Regression: Protecting Everything Else

Regression testing ensures the fix **didn't break other functionality**. You test areas beyond the specific bug.

**Regression Process:**
1. Identify what code changed
2. Determine affected areas
3. Test related functionality
4. Test critical paths
5. Report any new issues

### Side-by-Side Comparison

| Aspect | Retesting | Regression |
|--------|-----------|------------|
| **Question** | "Is the bug fixed?" | "Did we break anything?" |
| **Scope** | Narrow (specific bug) | Wide (affected areas) |
| **Trigger** | Bug marked "Fixed" | Any code change |
| **Uses original bug?** | Yes, as test case | No, uses test suite |
| **Who does it?** | Often bug reporter | Usually QA team |
| **Outcome** | Verify/Reopen bug | Find new bugs |

---

## Analytical Thinking Framework

### When to Retest vs. Regression Test

```
Decision Tree:
├── Bug was fixed?
│   └── YES → Do BOTH:
│       ├── 1. RETEST the specific bug
│       └── 2. REGRESSION test affected areas
│
├── New feature added?
│   └── Do REGRESSION (no bug to retest)
│
├── Refactoring done?
│   └── Do REGRESSION (behavior should be same)
│
└── Configuration change?
    └── Do REGRESSION (verify nothing broke)
```

### Risk Assessment for Bug Fixes

When a bug is fixed, assess regression risk:

| Fix Characteristic | Regression Risk | Testing Approach |
|--------------------|-----------------|------------------|
| Small, isolated fix | Low | Retest + minimal regression |
| Fix in shared code | High | Retest + broad regression |
| Fix with refactoring | High | Retest + full regression |
| Fix in critical path | High | Retest + targeted critical path |
| Quick hotfix | Variable | Retest + risk-based regression |

### Oracle Application

| Activity | Primary Oracle | Secondary Oracle |
|----------|----------------|------------------|
| Retesting | Historical ("was broken, now works") | Specification ("meets requirement") |
| Regression | Consistency ("behaves same as before") | Specification ("still meets requirements") |

---

## Micro-Execution Drills

### Drill 1: Classify the Activity (2 minutes)

Label each as RETEST or REGRESSION:

| Activity | Type |
|----------|------|
| Verifying login works after login bug was fixed | ? |
| Testing search after unrelated feature added | ? |
| Testing bug reporter's exact steps after fix | ? |
| Running full test suite before release | ? |
| Trying variations of the fixed bug scenario | ? |

**Model Solution:**
| Activity | Type | Reasoning |
|----------|------|-----------|
| Verifying login works after login bug was fixed | RETEST | Specific bug verification |
| Testing search after unrelated feature added | REGRESSION | Protecting existing functionality |
| Testing bug reporter's exact steps after fix | RETEST | Original scenario verification |
| Running full test suite before release | REGRESSION | Comprehensive coverage |
| Trying variations of the fixed bug scenario | RETEST | Bug variations (part of thorough retest) |

---

### Drill 2: Plan Bug Fix Testing (4 minutes)

**Bug:** "Discount code not applied at checkout"
**Fix:** Developer modified the checkout price calculation function

Plan your testing approach:

**Model Solution:**
```
RETESTING PLAN (Specific Bug):
1. Original scenario: Apply valid discount code → verify discount applied
2. Variations:
   - Different discount percentages
   - Different discount types ($ off, % off)
   - Multiple items in cart
   - Discount at limit values

REGRESSION PLAN (Related Areas):
1. Direct: Price calculation without discount
2. Direct: Subtotal calculation
3. Related: Tax calculation
4. Related: Shipping cost calculation
5. Related: Order total display
6. Critical: Complete checkout flow end-to-end
7. Integration: Order confirmation email shows correct prices
```

---

### Drill 3: Retest Execution (5 minutes)

You're retesting bug: "User cannot update profile photo"
Original STR:
1. Go to Profile Settings
2. Click "Change Photo"
3. Select valid JPG file
4. Click Save
5. Error: "Upload failed"

Developer says it's fixed. Write your retest steps:

**Model Solution:**
```
RETEST EXECUTION PLAN
=====================

Step 1: Reproduce Original Scenario
├── Environment: Same as bug report (Chrome, Windows)
├── Steps: Exact original steps
├── Expected: Photo updates successfully
└── Verify: Profile shows new photo

Step 2: Variations of Original
├── Different file types: JPG, PNG, GIF
├── Different file sizes: Small (100KB), Large (5MB)
├── Different dimensions: Square, landscape, portrait
├── Edge cases: 
│   ├── Max allowed size
│   ├── File with spaces in name
│   └── Replace existing photo again

Step 3: Documentation
├── If PASS all: Mark bug Verified Fixed
├── If FAIL any: Reopen bug with new details
└── Note any new issues separately

RESULT TEMPLATE:
Bug ID: BUG-XXX
Retest Date: [date]
Retester: [name]
Build: [version]
Original Scenario: [PASS/FAIL]
Variations Tested: [X of Y passed]
Decision: [VERIFIED FIXED / REOPEN]
Notes: [observations]
```

---

### Drill 4: Identify Missing Testing (3 minutes)

A tester says: "The bug is fixed—I ran the original steps and it works now."

What's missing from their testing?

**Model Solution:**
**Missing from Retesting:**
1. Variations of the bug scenario
2. Edge cases related to the bug
3. Different browsers/environments
4. Multiple attempts to ensure consistency

**Missing from Regression:**
1. Testing related functionality
2. Testing features that share code
3. Testing critical path that includes this feature
4. Integration testing with connected features

**Better Response:**
"Bug fix verified in original scenario. Now running variations and regression testing on [related areas]. Will have full results in [time estimate]."

---

## Deep Dive

### How Fix Verification Works

```
Bug Fix Verification Flow:
[Bug Reported] → [Bug Fixed by Dev] → [Ready for Retest]
                                            │
                    ┌───────────────────────┼───────────────────────┐
                    ↓                       ↓                       ↓
              [Original Steps]    [Bug Variations]         [Regression Suite]
                    │                       │                       │
                    ↓                       ↓                       ↓
              [Still works?]         [All work?]            [Anything break?]
                    │                       │                       │
              ┌─────┴─────┐           ┌─────┴─────┐          ┌──────┴──────┐
              ↓           ↓           ↓           ↓          ↓             ↓
           [YES]        [NO]       [YES]        [NO]      [NO]          [YES]
              │           │           │           │          │             │
              ↓           │           ↓           │          ↓             │
        [Continue]       └────────→[REOPEN BUG]←─┘    [Release OK]        │
              │                                             │              │
              └────────────────────────────────────────────→│              │
                                                            │              ↓
                                                            └─────[NEW BUG]
```

### Mental Model: Doctor Analogy

Think of a bug fix like medical treatment:
- **Retesting** = "Did the specific symptom go away?"
- **Regression** = "Did the treatment cause any side effects?"

You need both—a treatment that cures the symptom but causes worse side effects isn't a good treatment.

### Common Retest Failures

| Failure Type | What Happened | How to Handle |
|--------------|---------------|---------------|
| Original bug still exists | Fix didn't work | Reopen with details |
| Fix works but variation fails | Incomplete fix | Reopen or new bug |
| Different error on same steps | Fix introduced new bug | New bug + reopen |
| Works sometimes | Fix is partial/flaky | Reopen with frequency |

### When to Skip Regression

Rarely, but:
| Situation | Why Skip | Risk Accepted |
|-----------|----------|---------------|
| Typo fix in comment | No code execution | Very low |
| Documentation update | Not code | None |
| Pure config change (tested) | Already verified | Minimal |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Diff review | Read code changes | Before testing | Scope of change |
| Bug history | Check related bugs | Retest planning | Related issues |
| Code blame | See who changed what | After reopen | Pattern of issues |
| Dependency analysis | Trace code dependencies | Regression scope | Affected areas |
| Test history | Previous results for area | Regression selection | Known problem areas |
| Environment comparison | Same env as bug report | Retest execution | Environment factors |
| Timeline correlation | When bug was introduced | Root cause | Causing change |
| Error tracking | Check Sentry/similar | After fix deployed | Error frequency change |

---

## Bug Triage for Retest/Regression

### Retest Outcomes

| Outcome | Bug Status | Action |
|---------|------------|--------|
| Original scenario passes | Proceed to variations | Continue testing |
| All variations pass | Verified Fixed | Close bug |
| Original fails | Reopen | Comment with findings |
| Original passes, variation fails | Judgment | Reopen or new bug |

### When to Reopen vs. New Bug

```
Decision: Reopen or New Bug?
├── Is it the SAME underlying issue?
│   ├── YES → Reopen original bug
│   └── NO → Create new bug
├── Would the original fix address this?
│   ├── YES → Reopen with new info
│   └── NO → New bug, reference original
└── Is it a variation or totally different?
    ├── Variation → Reopen
    └── Different behavior → New bug
```

---

## Professional Habits

### Documentation Habit
- **Do:** Document retest results on the original bug
- **Do:** Link new bugs found to the original fix
- **Do:** Note which variations were tested
- **Warning:** Don't just say "verified"—show what you verified

### Communication Habit
- **Do:** Inform developer before retesting (in case of known issues)
- **Do:** Give detailed reopen reasons (help them fix it right)
- **Do:** Confirm fix is deployed to test environment before retesting

### Time Management Habit
- **Do:** Retest promptly when fixes are ready
- **Do:** Budget time for both retest AND regression
- **Warning:** Don't skip regression "to save time"—it costs more later

### Warning Signs
- Same bug reopened multiple times → Deeper issue, escalate
- Regression bugs after most fixes → Code quality issue
- No regression testing happening → Risk accumulating

---

## Modern Practice

### Retest/Regression in CI/CD

```
CI/CD Integration:
[Fix Merged] → [Auto Build] → [Auto Unit Tests] → [Deploy to Test]
                                                        │
                                      ┌─────────────────┼─────────────────┐
                                      ↓                 ↓                 ↓
                              [Automated Regression] [Auto API Tests] [Manual Retest]
                                      │                 │                 │
                                      └─────────────────┴─────────────────┘
                                                        │
                                                  [All Pass?]
                                                        │
                                              ┌─────────┴─────────┐
                                              ↓                   ↓
                                       [YES → Proceed]     [NO → Block]
```

### Feature Flag Considerations

When fixes involve feature flags:
- Retest with flag **ON** (new code path)
- Retest with flag **OFF** (old code path still works)
- Regression test flag **toggle** behavior

### Observability for Retest Verification

Use observability tools to confirm fixes:
- **Error tracking:** Error rate should drop after fix
- **Logs:** Related errors should disappear
- **Metrics:** Affected metrics should normalize

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│          RETESTING VS REGRESSION QUICK REFERENCE            │
├─────────────────────────────────────────────────────────────┤
│  RETESTING                    │  REGRESSION                 │
│  ────────────────────────────┼────────────────────────────│
│  Q: "Is the bug fixed?"       │  Q: "Did we break anything?"│
│  Scope: Original bug          │  Scope: Related features    │
│  Uses: Bug report as guide    │  Uses: Test suite           │
│  Oracle: Historical           │  Oracle: Consistency        │
│  Result: Verify/Reopen        │  Result: Pass/New bugs      │
│                                                             │
│  AFTER EVERY BUG FIX, DO BOTH:                              │
│  1. RETEST the specific bug (original + variations)         │
│  2. REGRESSION test affected areas                          │
│                                                             │
│  RETEST CHECKLIST:                                          │
│  □ Original scenario (exact steps from bug)                 │
│  □ Variations (different inputs, browsers, etc.)            │
│  □ Edge cases (boundaries, limits)                          │
│  □ Document thoroughly                                      │
│                                                             │
│  REOPEN BUG WHEN:                                           │
│  • Original scenario still fails                            │
│  • Variations still fail (same root cause)                  │
│  • Fix is partial or intermittent                           │
│                                                             │
│  NEW BUG WHEN:                                              │
│  • Different behavior than original                         │
│  • Found during regression (not the original issue)         │
│  • Fix created a new problem                                │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Explain the difference between retesting and regression testing
- [ ] Plan a retest that includes original scenario and variations
- [ ] Determine appropriate regression scope for a bug fix
- [ ] Decide whether to reopen a bug or create a new one
- [ ] Communicate retest/regression results clearly
- [ ] Explain why both are needed after every fix

---

## Mini-Project: Complete Fix Verification (35 minutes)

### Scenario
A bug was fixed and you need to verify it. Plan and simulate the verification.

### The Bug
```
BUG-1234: Shopping Cart - Quantity update fails for items over $100

DESCRIPTION:
When user tries to update quantity for items priced over $100,
the cart shows "Error: Unable to update" and quantity resets to 1.

STEPS TO REPRODUCE:
1. Add item priced $150 to cart
2. Change quantity to 5
3. Click Update
4. Error appears, quantity resets to 1

EXPECTED: Quantity updates to 5, total = $750
ACTUAL: Error message, quantity = 1, total = $150

ENVIRONMENT: Production, Chrome 119, Windows 10
FOUND BY: Customer support
```

### Developer's Fix Note
"Fixed price comparison logic in cart.updateQuantity(). Changed `>` to `>=` for price threshold check. Also added logging for debugging."

### Deliverables

**Part 1: Retest Plan (15 minutes)**
1. Original scenario test steps
2. At least 5 variation scenarios
3. Expected outcomes for each

**Part 2: Regression Plan (10 minutes)**
1. Identify affected areas
2. List regression tests to run
3. Prioritize by risk

**Part 3: Results Documentation (10 minutes)**
Create template for documenting results

### Evaluation Criteria
- [ ] Original scenario clearly defined
- [ ] Variations cover different price points and quantities
- [ ] Regression scope is appropriate (not too narrow or wide)
- [ ] Plan distinguishes retest from regression
- [ ] Documentation template is complete and usable

---

## Next Lesson Preview

In **Lesson 26: Writing Clear Bug Titles**, you'll learn the art of crafting bug titles that communicate the issue at a glance — the first step in getting bugs fixed quickly.
