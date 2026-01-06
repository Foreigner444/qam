# Lesson 18: Steps to Reproduce: The STR Format

## Module F4: Bug Fundamentals | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Write clear, numbered steps to reproduce bugs
- Handle intermittent bugs with proper documentation
- Create minimum reproducible examples
- Avoid common STR mistakes

---

## Pattern: STR Format

```
STR (Steps to Reproduce) Format:
├── PRECONDITIONS: Starting state requirements
├── NUMBERED STEPS: Sequential actions
│   ├── Step 1: [Action]
│   ├── Step 2: [Action]
│   └── Step N: [Action with BUG marker]
├── EXPECTED: What should happen
├── ACTUAL: What does happen
└── TEST DATA: Specific values used
```

---

## Core Concepts

### Why STR Matters

```
Good STR:
├── Developer can reproduce in first attempt
├── Bug gets fixed quickly
├── No back-and-forth questions
└── Verification is straightforward

Bad STR:
├── Developer can't reproduce
├── Bug marked "Cannot Reproduce"
├── Hours wasted on clarification
└── Bug remains unfixed
```

### STR Writing Rules

```
Rule 1: Start from Known State
├── "Starting from logged out state..."
├── "With empty cart..."
└── "As a new user with no data..."

Rule 2: One Action Per Step
├── Bad: "Log in and navigate to settings"
├── Good: "1. Log in  2. Click Settings"

Rule 3: Be Specific
├── Bad: "Enter some text"
├── Good: "Enter 'test@example.com' in email field"

Rule 4: Include All Context
├── Environment, test data, user type
├── Anything that might affect reproduction

Rule 5: Mark the Bug Point
├── "**BUG at Step 5**"
└── Clear where failure occurs
```

### Complete STR Example

```
Bug: Cart total doesn't update when quantity changes

PRECONDITIONS:
- User logged in as customer@test.com
- Cart is empty
- Product "Blue Widget" ($25.00) exists in catalog
- Browser: Chrome 120

STEPS:
1. Navigate to https://example.com/products
2. Search for "Blue Widget"
3. Click "Add to Cart" button
4. Navigate to cart page (https://example.com/cart)
5. Verify cart shows: Blue Widget, Qty: 1, Total: $25.00
6. Change quantity to 3 using quantity dropdown
7. Click "Update Cart" button

**BUG at Step 7**: Total still shows $25.00 (should be $75.00)

EXPECTED RESULT:
Total updates to $75.00 ($25.00 × 3)

ACTUAL RESULT:
Total remains $25.00, quantity shows 3

TEST DATA:
- Product: Blue Widget (SKU: BW-001, Price: $25.00)
- User: customer@test.com (regular customer role)
```

---

## Micro-Execution Drills

### Drill 1: Fix Bad STR (3 minutes)

Rewrite this STR properly:

```
Bad STR:
Click around and try to buy something. It breaks.
```

**Model Solution:**
```
Improved STR:

PRECONDITIONS:
- Logged in as customer@example.com
- Cart contains at least 1 item

STEPS:
1. Navigate to cart page
2. Click "Proceed to Checkout" button
3. Enter shipping address (123 Main St, City, 12345)
4. Select "Credit Card" payment method
5. Enter card number: 4111-1111-1111-1111
6. Enter expiry: 12/25, CVV: 123
7. Click "Place Order" button

**BUG**: Page shows error "Payment failed" despite valid test card

EXPECTED: Order confirmation page
ACTUAL: Error message, order not placed
```

### Drill 2: Minimum Reproduction (4 minutes)

Original report has 15 steps. Simplify to minimum:

```
Original: User went through full registration, verified email,
set up profile, browsed 5 products, added 3 to wishlist, 
removed 2, added 1 to cart, then cart was empty.
```

**Model Solution:**
```
Minimum Reproduction (4 steps):

PRECONDITIONS:
- Logged in user with empty cart

STEPS:
1. Navigate to any product page
2. Click "Add to Cart"
3. Navigate to cart page

**BUG**: Cart shows empty despite adding product

Note: Reproduction does not require registration flow,
wishlist, or multiple products. Bug occurs with single
add-to-cart action.
```

### Drill 3: Intermittent Bug STR (4 minutes)

Bug happens "sometimes" - write proper STR:

**Model Solution:**
```
Title: Search results randomly show 0 results (INTERMITTENT)

REPRODUCTION RATE: 3 out of 10 attempts (30%)

PRECONDITIONS:
- Logged in as any user
- Products exist in database

STEPS:
1. Navigate to search page
2. Enter "widget" in search box
3. Click Search button
4. Note result count
5. Repeat steps 2-4 multiple times

INTERMITTENT BUG: Sometimes returns 0 results when 15 exist

SUCCESSFUL CASE: Shows "15 results found"
FAILURE CASE: Shows "0 results found"

CONDITIONS TESTED:
- [x] Different browsers: Same behavior
- [x] Different times: Happens at any time
- [x] Cache cleared: Still occurs
- [x] Different users: Still occurs
- [x] Different search terms: Happens with any term

PATTERN OBSERVED:
- Fails more often after rapid repeated searches
- May be related to search rate limiting or caching

HYPOTHESIS: Race condition or cache invalidation issue
```

### Drill 4: Identify STR Problems (3 minutes)

What's wrong with each STR?

| STR | Problem |
|-----|---------|
| "1. Open app 2. It crashes" | ? |
| "Follow the previous bug's steps then do this" | ? |
| "Login as admin, go to users, change something, it breaks" | ? |

**Model Solution:**
| STR | Problem |
|-----|---------|
| "1. Open app 2. It crashes" | Missing preconditions, device/OS, what "crashes" means |
| "Follow the previous bug's steps" | Dependencies on other bugs, steps not self-contained |
| "Login as admin... change something" | Too vague - which user, what change, what breaks |

---

## Deep Dive: Special STR Scenarios

### Handling Intermittent Bugs

```
Intermittent Bug Documentation:
├── REPRODUCTION RATE: X out of Y attempts
├── CONDITIONS TESTED: What you've ruled out
├── PATTERN: Any observable pattern
├── HYPOTHESIS: Your best guess
├── EVIDENCE: Screenshots/logs from success AND failure
└── TIMING: How long between attempts
```

### Environment-Specific Bugs

```
Environment Documentation:
├── WORKS IN: [List environments where it works]
├── FAILS IN: [List environments where it fails]
├── DIFFERENCE: [What's different between them]
└── ISOLATION: [Steps to narrow down cause]

Example:
Works in: Chrome, Firefox, Edge
Fails in: Safari 17.0
Difference: Safari-specific CSS rendering issue
```

### Data-Dependent Bugs

```
Data Dependency:
├── WORKS WITH: [Data that works]
├── FAILS WITH: [Data that fails]
├── PATTERN: [What's different about failing data]
└── SAMPLE DATA: [Exact data to reproduce]

Example:
Works with: "John Smith"
Fails with: "José García"
Pattern: Names with accents/special characters
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Binary search | Halve steps until minimal | Long STR | Essential vs non-essential steps |
| Environment isolation | Test in different environments | Unclear scope | Environment specificity |
| Data variation | Try different inputs | Data-related | Data patterns |
| Timing variation | Slow down or speed up | Intermittent | Race conditions |
| Fresh start | Clear state, new session | Unclear reproduction | State dependencies |

---

## Professional Habits

### Documentation
- Always include full environment details
- Attach test data or describe how to create it
- Number steps consistently

### Communication
- Ask devs if reproduction works
- Update STR if clarification needed
- Note reproduction rate for intermittent bugs

### Time Management
- Set time limit for minimum reproduction (15-30 min)
- Don't over-minimize—usable steps matter
- Report with best STR you have, refine later

### Warning: STR Assumptions
Don't assume the reader knows:
- Which environment to use
- Which test account to use
- What state to start in
- What "normal" behavior is

Be explicit about everything.

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  STR FORMAT QUICK REFERENCE                                 │
├─────────────────────────────────────────────────────────────┤
│  STRUCTURE                                                  │
│  1. Preconditions: Starting state                           │
│  2. Numbered Steps: One action each                         │
│  3. BUG Marker: Where failure occurs                        │
│  4. Expected: What should happen                            │
│  5. Actual: What does happen                                │
│  6. Test Data: Specific values                              │
├─────────────────────────────────────────────────────────────┤
│  STEP WRITING                                               │
│  • One action per step                                      │
│  • Specific values, not "enter some text"                   │
│  • Start from known state                                   │
│  • Mark bug occurrence point                                │
├─────────────────────────────────────────────────────────────┤
│  INTERMITTENT BUGS                                          │
│  • Reproduction rate: X out of Y                            │
│  • Conditions tested                                        │
│  • Pattern observed                                         │
│  • Evidence from success AND failure                        │
├─────────────────────────────────────────────────────────────┤
│  QUALITY CHECK                                              │
│  "Can a developer reproduce this on first attempt?"         │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can write clear, numbered STR
- [ ] You can create minimum reproducible examples
- [ ] You can document intermittent bugs properly
- [ ] You know what preconditions to include
- [ ] You avoid common STR mistakes
- [ ] Developers can reproduce your bugs without questions

---

## Next Lesson Preview

**Lesson 19: Bug Lifecycle: From Discovery to Closure**

You'll learn the complete bug journey:
- Bug states and transitions
- Verification and closure
- Reopening bugs
- Bug metrics

---

*Module F4: Bug Fundamentals | Lesson 18 of 5 | Foundations Level*
