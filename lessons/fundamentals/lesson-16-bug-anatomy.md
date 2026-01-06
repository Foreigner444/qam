# Lesson 16: Bug Anatomy: Components of a Good Report

## Module F4: Bug Fundamentals | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Identify all essential components of a professional bug report
- Write clear, actionable bug descriptions
- Capture and attach effective evidence
- Avoid common bug report mistakes

---

## Pattern: Bug Report Template

```
Bug Report Template:
├── ID: Auto-generated unique identifier
├── Title: [Component] - [Behavior] when [Action/Condition]
├── Severity: Critical/High/Medium/Low
├── Priority: P1/P2/P3/P4
├── Status: New/Open/In Progress/Fixed/Verified/Closed
├── Environment:
│   ├── Browser/Device
│   ├── OS
│   ├── App Version
│   └── URL/Environment
├── Steps to Reproduce (STR):
│   1. [Precondition/Setup]
│   2. [Action]
│   3. [Observation]
├── Expected Result: [Per oracle]
├── Actual Result: [What happened]
├── Oracle Used: [How you know it's a bug]
├── Attachments: [Screenshots, videos, logs]
└── Additional Info: [Workaround, related bugs, notes]
```

---

## Core Concepts

### Why Bug Reports Matter

```
Good Bug Report = Bug Gets Fixed Quickly
Bad Bug Report = Bug Gets Ignored or Delayed

Developer Reading Your Report:
├── "Can I understand what went wrong?" → Clear description
├── "Can I reproduce it?" → Steps to reproduce
├── "How bad is it?" → Severity and priority
├── "Where do I look?" → Environment, logs
└── "What should happen?" → Expected result
```

### The Six Essential Components

#### 1. Title
The first thing anyone sees—make it count.

```
Title Formula: [Component] - [Behavior] when [Condition]

Good Titles:
├── "Login - Error 500 when submitting valid credentials"
├── "Cart - Quantity resets to 1 after page refresh"
├── "Search - Returns 0 results for exact product name"
├── "Checkout - PayPal button unresponsive on mobile"

Bad Titles:
├── "Login doesn't work" (vague)
├── "BUG!!!" (useless)
├── "Error message" (which error?)
├── "Please fix" (no information)
```

#### 2. Environment
Where and how the bug occurs.

```
Environment Details:
├── Browser: Chrome 120.0.6099.109 (64-bit)
├── OS: Windows 11 Pro
├── Device: Desktop / iPhone 14 Pro
├── App Version: 2.4.1 (build 4521)
├── URL: https://staging.example.com/checkout
├── User Account: testuser@example.com (role: customer)
└── Test Data: Order #12345, Product SKU: ABC-123
```

#### 3. Steps to Reproduce (STR)
How to make the bug happen again.

```
STR Rules:
├── Start from a known state (logged out, clean browser)
├── Number each step
├── One action per step
├── Include specific test data
├── Mark the step where bug appears
└── Be precise enough that anyone can follow

Example:
1. Open browser in incognito mode
2. Navigate to https://staging.example.com/login
3. Enter email: testuser@example.com
4. Enter password: Test@123!
5. Click "Sign In" button
6. **BUG**: Page shows error 500 instead of dashboard
```

#### 4. Expected vs. Actual Result

```
Expected Result (per oracle):
├── State what SHOULD happen
├── Reference your oracle source
└── Be specific and measurable

Actual Result:
├── State what DID happen
├── Include error messages verbatim
└── Describe the observable behavior

Example:
Expected: User is redirected to dashboard with welcome message
          (per User Story US-123, AC-3)
Actual: Page displays "500 Internal Server Error" with no 
        additional details. User remains on login page.
```

#### 5. Evidence
Proof that the bug exists.

```
Evidence Types:
├── SCREENSHOTS: Visual bugs, error messages, UI states
├── VIDEOS: Complex workflows, intermittent issues, timing
├── LOGS: Console errors, network requests, server logs
├── HAR FILES: Network traffic capture
├── DATABASE STATE: Before/after data
└── TRACE IDs: For distributed systems
```

#### 6. Oracle Documentation
How you know it's a bug.

```
Oracle in Bug Report:
├── Oracle Type: Specification
├── Oracle Source: Requirements Doc v2.1, Section 4.3
├── Oracle Statement: "Valid login shall redirect to dashboard"
└── Why This Is Wrong: System shows error instead of redirect
```

---

## Analytical Thinking Framework

### Before You Write: Bug Verification

```
Bug Verification Checklist:
├── [ ] Can I reproduce it? (Not a one-time glitch)
├── [ ] Is it a bug? (Not expected behavior)
├── [ ] Is it new? (Not already reported)
├── [ ] Is it in scope? (Not a known limitation)
├── [ ] Do I have evidence? (Not just my word)
└── [ ] Do I know the oracle? (Not just a feeling)
```

### Writing Process

```
Bug Report Writing Steps:
├── 1. VERIFY: Reproduce the bug 2-3 times
├── 2. ISOLATE: Find minimum steps to reproduce
├── 3. DOCUMENT: Capture evidence (screenshots, logs)
├── 4. RESEARCH: Check if already reported
├── 5. DRAFT: Write initial report
├── 6. REVIEW: Proofread for clarity
└── 7. SUBMIT: File in bug tracker
```

---

## Micro-Execution Drills

### Drill 1: Write a Title (2 minutes)

Improve these bug titles:

| Bad Title | Good Title |
|-----------|------------|
| "Broken" | ? |
| "Button problem" | ? |
| "Can't do it" | ? |

**Model Solution:**
| Bad Title | Good Title |
|-----------|------------|
| "Broken" | "Checkout - Submit button disabled after form validation" |
| "Button problem" | "Profile - Save button overlaps cancel button on mobile" |
| "Can't do it" | "Report - Export fails with timeout for reports > 1000 rows" |

### Drill 2: Write Steps to Reproduce (4 minutes)

Write STR for: "Search doesn't find products with special characters"

**Model Solution:**
```
Steps to Reproduce:
1. Navigate to https://example.com/products
2. Click on search bar
3. Enter product name: "Widget™ Pro"
4. Click Search button (or press Enter)
5. Observe search results

**BUG at step 5**: Results show "0 products found"

Note: Product "Widget™ Pro" exists in database (SKU: WTP-001)
Same search without ™ ("Widget Pro") returns the product correctly.
```

### Drill 3: Complete Bug Report (6 minutes)

Complete this bug report:

**Scenario:** Adding item to cart works, but cart shows wrong total.

**Model Solution:**
```
Title: Cart - Total incorrect after adding multiple items

Severity: High
Priority: P2
Status: New

Environment:
├── Browser: Firefox 122.0
├── OS: macOS Sonoma 14.2
├── App Version: 3.1.0
├── URL: https://staging.example.com/cart
└── User: customer@test.com (regular customer)

Steps to Reproduce:
1. Log in as customer@test.com
2. Navigate to Products page
3. Add "Blue Widget" ($25.00) to cart - quantity 1
4. Add "Red Widget" ($30.00) to cart - quantity 2
5. Navigate to cart page
6. Observe cart total

Expected Result:
Cart total should be $85.00
Calculation: $25.00 + ($30.00 × 2) = $85.00
(per Pricing Spec 2.3: Total = sum of item prices × quantities)

Actual Result:
Cart total displays $55.00
(Only counting one Red Widget instead of two)

Oracle:
├── Type: Specification + Calculation
├── Source: Pricing Requirements v2.3
└── Statement: Total = Σ(price × quantity)

Evidence:
├── Screenshot: cart-total-bug.png
├── Console: No errors
└── Network: API returns correct quantities, UI displays wrong total

Additional Notes:
├── Individual item prices and quantities display correctly
├── Only the total calculation is wrong
├── Workaround: Refresh page sometimes fixes display
└── Possibly related to CART-234 (fixed in v3.0)
```

### Drill 4: Spot the Bug Report Problems (3 minutes)

What's wrong with this bug report?

```
Title: Error when clicking
Steps: Click the button
Expected: Should work
Actual: Doesn't work
```

**Model Solution:**
```
Problems Identified:

1. TITLE: Too vague
   ├── Which error?
   ├── Which button?
   └── Better: "Checkout - Payment button returns 500 error"

2. NO ENVIRONMENT:
   └── Missing browser, OS, version, URL, user

3. STEPS: Incomplete
   ├── No preconditions
   ├── No specific test data
   ├── No numbered steps
   └── "Click the button" - which button, where?

4. EXPECTED: Vague
   └── "Should work" doesn't describe expected behavior

5. ACTUAL: Vague
   └── "Doesn't work" doesn't describe what actually happens

6. NO EVIDENCE:
   └── No screenshots, logs, or proof

7. NO ORACLE:
   └── No reference to why this is wrong

8. NO SEVERITY/PRIORITY:
   └── Can't triage without impact assessment
```

---

## Deep Dive: Evidence Best Practices

### Screenshot Guidelines

```
Screenshot Best Practices:
├── CAPTURE the whole context (full screen or relevant area)
├── HIGHLIGHT the bug (arrow, circle, box)
├── INCLUDE error messages completely
├── SHOW URL/environment when relevant
├── NAME files descriptively (bug-123-login-error.png)
└── MULTIPLE screenshots for complex issues
```

### Video Recording Tips

```
Video Guidelines:
├── KEEP IT SHORT (< 60 seconds if possible)
├── NARRATE if helpful (explain what you're doing)
├── SLOW DOWN on the bug moment
├── SHOW preconditions (starting state)
├── CAPTURE the exact failure
└── FORMAT: MP4 preferred for compatibility
```

### Log Capture

```
Useful Logs to Include:
├── CONSOLE: Browser console errors (F12 → Console)
├── NETWORK: Failed requests, error responses (F12 → Network)
├── SERVER: Application logs, stack traces (if accessible)
├── HAR FILE: Full network capture for complex issues
└── TRACE ID: For distributed tracing
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Minimum repro | Remove unnecessary steps | Before reporting | Simplest reproduction |
| Environment variation | Test in other environments | Isolation | Is it env-specific? |
| Duplicate search | Search existing bugs | Before filing | Existing reports |
| Root cause hints | Check console/network | Investigation | Error source clues |
| Reproduction count | Track success rate | Intermittent bugs | Reproduction rate |

---

## Bug Triage: Self-Review Checklist

### Before Submitting

```
Self-Review Checklist:
├── [ ] Title clearly describes the issue
├── [ ] Environment is completely documented
├── [ ] Steps are numbered and specific
├── [ ] Expected result cites oracle
├── [ ] Actual result is specific (error messages, behavior)
├── [ ] Evidence is attached
├── [ ] Severity and priority are set
├── [ ] Bug is reproducible (verified 2+ times)
├── [ ] Not a duplicate (searched existing bugs)
└── [ ] Spell-checked and proofread
```

---

## Professional Habits

### Documentation
- Use bug report templates consistently
- Name attachments descriptively
- Include all relevant context

### Communication
- Be factual, not emotional ("X doesn't work" not "X is terrible")
- Avoid blame ("bug in code" not "developer broke it")
- Be responsive to follow-up questions

### Time Management
- Don't over-investigate—report what you know
- Set time limit for minimum repro (15-30 min)
- Batch similar bugs for efficient reporting

### Warning: Common Mistakes
- **Assuming cause:** "The database is broken" (stick to symptoms)
- **Multiple bugs in one report:** One bug per report
- **Waiting for more info:** Report now, update later
- **Skipping evidence:** Always capture proof

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  BUG REPORT ANATOMY QUICK REFERENCE                         │
├─────────────────────────────────────────────────────────────┤
│  TITLE                                                      │
│  [Component] - [Behavior] when [Condition]                  │
├─────────────────────────────────────────────────────────────┤
│  ENVIRONMENT                                                │
│  Browser, OS, App Version, URL, User Account                │
├─────────────────────────────────────────────────────────────┤
│  STEPS TO REPRODUCE                                         │
│  1. Numbered steps                                          │
│  2. One action per step                                     │
│  3. Specific test data                                      │
│  4. **BUG** marker at failure point                         │
├─────────────────────────────────────────────────────────────┤
│  EXPECTED vs ACTUAL                                         │
│  Expected: Per [oracle] - specific outcome                  │
│  Actual: What happened - specific observation               │
├─────────────────────────────────────────────────────────────┤
│  EVIDENCE                                                   │
│  Screenshots, videos, logs, trace IDs                       │
├─────────────────────────────────────────────────────────────┤
│  SELF-CHECK                                                 │
│  Can a developer reproduce this without asking questions?   │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can identify all six essential bug report components
- [ ] You can write clear, specific titles
- [ ] You can write reproducible steps
- [ ] You know what evidence to capture
- [ ] You can self-review your bug reports
- [ ] You avoid common bug report mistakes

---

## Mini-Project: Bug Report Writing

**Scenario:** You found three bugs while testing a todo app:
1. Adding a task with only spaces creates an empty task
2. Delete confirmation doesn't appear (task deletes immediately)
3. Due date picker allows past dates

**Task:**
1. Write a complete bug report for each bug
2. Include all six essential components
3. Create mock evidence descriptions
4. Identify the oracle for each bug
5. Self-review using the checklist

**Deliverable:** Three complete bug reports

**Time:** 30 minutes

---

## Next Lesson Preview

**Lesson 17: Severity vs Priority: Classification Systems**

You'll learn to classify bugs effectively:
- Severity: How bad is the impact?
- Priority: How urgently should it be fixed?
- Why they're different (and often confused)
- Classification matrices and guidelines

---

*Module F4: Bug Fundamentals | Lesson 16 of 5 | Foundations Level*
