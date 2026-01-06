# Lesson 26: Writing Clear Bug Titles

## Module 2: Bug Reporting Mastery | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Write bug titles that communicate the issue immediately
- Use a consistent title structure for scannability
- Choose appropriate keywords for searchability
- Distinguish good titles from poor ones
- Adapt titles for different severity levels

---

## Pattern: The Bug Title Formula

```
Bug Title Pattern:
[Component/Area] - [What's Wrong] when [Trigger/Context]

Examples:
├── "Login - Error 500 when submitting valid credentials"
├── "Cart - Total price not updated when quantity changed"
├── "Search - No results returned for exact product name"
└── "Checkout - Payment button unresponsive after address entry"

Title Elements:
├── COMPONENT: Where in the app (Login, Cart, Search, Profile)
├── BEHAVIOR: What's broken (Error, Fails, Missing, Wrong)
├── CONTEXT: When/how it happens (trigger, condition)
└── Optional: Severity indicator for critical issues
```

---

## Core Concepts

### Why Bug Titles Matter

The title is the **first and often only** thing people read:

| Reader | Uses Title To... |
|--------|------------------|
| Developers | Decide if they own the bug |
| Product managers | Prioritize the backlog |
| Other testers | Avoid duplicate reports |
| Future searchers | Find related issues |

> **Key Insight:** A good title saves everyone time. A bad title causes confusion, delays, and duplicate bugs.

### Anatomy of a Good Title

```
Good Title Structure:
├── Specific: Names exact component and behavior
├── Concise: Under 80 characters ideal
├── Searchable: Uses standard terminology
├── Descriptive: Conveys the problem clearly
└── Neutral: Describes, doesn't blame or suggest fixes
```

### Title Anti-Patterns

| Bad Title | Problem | Better Title |
|-----------|---------|--------------|
| "Bug in login" | Too vague | "Login - Password field rejects valid passwords with special characters" |
| "It doesn't work" | No information | "Checkout - Payment fails with error code 503" |
| "FIX ASAP!!!" | Not descriptive | "[CRITICAL] Payment - All transactions failing" |
| "User profile photo upload functionality is not working correctly when a large file is selected" | Too long | "Profile - Photo upload fails for files over 5MB" |
| "John found this issue" | Irrelevant info | "[Issue description]" |

---

## Analytical Thinking Framework

### Title Construction Process

```
Step-by-Step Title Building:
1. Identify the component
   └── "Where did this happen?" → Login, Cart, Search, etc.
   
2. Describe the behavior
   └── "What went wrong?" → Fails, Missing, Wrong, Slow, Error
   
3. Add the context
   └── "When/how does it happen?" → Trigger or condition
   
4. Review and refine
   └── "Is it clear without reading the description?"
```

### Choosing the Right Words

**Behavior Words (What's wrong):**
| Word | Use When |
|------|----------|
| Error | System shows error message |
| Fails | Action doesn't complete |
| Missing | Expected element not present |
| Wrong | Incorrect value/behavior |
| Slow | Performance issue |
| Crashes | App terminates unexpectedly |
| Unresponsive | No reaction to user action |
| Broken | Feature completely unusable |

**Component Words (Where):**
Use the actual product terminology: Login, Dashboard, Cart, Checkout, Profile, Settings, Search, Navigation, etc.

---

## Micro-Execution Drills

### Drill 1: Identify Title Problems (3 minutes)

What's wrong with each title?

| Title | Problem |
|-------|---------|
| "Button issue" | ? |
| "When I click submit nothing happens and then after a while an error appears but sometimes it works" | ? |
| "Order page crashes" | ? |
| "Fix the checkout bug" | ? |

**Model Solution:**
| Title | Problem | Improvement |
|-------|---------|-------------|
| "Button issue" | Too vague—which button? what issue? | "Checkout - Submit button unresponsive on mobile" |
| "When I click submit..." | Too long, narrative style | "Form - Intermittent timeout on submit" |
| "Order page crashes" | Missing trigger/context | "Orders - Page crashes when filtering by date range" |
| "Fix the checkout bug" | Command, not description | "Checkout - Total calculation incorrect for discounts" |

---

### Drill 2: Write Titles from Scenarios (5 minutes)

Write a bug title for each scenario:

**Scenario A:** User clicked "Add to Cart" on a product page. Nothing happened. Console showed JavaScript error.

**Scenario B:** Password reset email takes 45 minutes to arrive (should be instant).

**Scenario C:** On mobile, the navigation menu doesn't open when tapping the hamburger icon.

**Model Solution:**

**Scenario A:**
```
"Product Page - Add to Cart button not responding (JS error)"
```

**Scenario B:**
```
"Password Reset - Email delayed 45+ minutes (expected instant)"
```

**Scenario C:**
```
"Navigation - Mobile menu fails to open on tap"
```

---

### Drill 3: Improve Existing Titles (4 minutes)

Rewrite these titles to be clearer:

1. "Search not working"
2. "Problem with user account"
3. "Error in payment"
4. "Something wrong with images"

**Model Solution:**
1. "Search - Returns no results for valid queries"
2. "Account - Unable to update email address"
3. "Payment - Error 402 when processing credit card"
4. "Gallery - Images fail to load after page refresh"

---

### Drill 4: Title for Different Severities (3 minutes)

Write titles for the same bug at different severity levels:

**Base Issue:** Login doesn't work

| Severity | Title Approach |
|----------|----------------|
| Critical | ? |
| High | ? |
| Medium | ? |

**Model Solution:**
| Severity | Title |
|----------|-------|
| Critical | "[CRITICAL] Login - All users unable to authenticate (production)" |
| High | "Login - Authentication fails for users with SSO accounts" |
| Medium | "Login - Error message unclear when password is expired" |

Note: Title specificity increases as severity decreases (critical bugs tend to be broader impact).

---

## Deep Dive

### How Titles Get Used

```
Bug Title Lifecycle:
[Written by Tester]
        ↓
[Scanned in bug list by PM] ← "Can I understand it without opening?"
        ↓
[Assigned to developer] ← "Is this my component?"
        ↓
[Referenced in standup] ← "Does the team understand from just the title?"
        ↓
[Searched later] ← "Can I find related bugs?"
        ↓
[Release notes] ← "What did we fix?"
```

### Mental Model: Email Subject Line

Think of bug titles like **email subject lines**:
- Recipient decides whether to open based on subject alone
- Must convey the key point immediately
- Too vague → ignored or misrouted
- Too long → gets cut off and loses meaning

### Title Length Guidelines

| Length | Verdict | Example |
|--------|---------|---------|
| <20 chars | Usually too vague | "Login bug" |
| 40-60 chars | Ideal | "Login - Password reset fails for users with SSO" |
| 60-80 chars | Acceptable | "Cart - Total not updating when quantity changed for discounted items" |
| >80 chars | Too long, truncates | Consider what can be moved to description |

### Special Cases

**Intermittent bugs:**
```
"[Intermittent] Cart - Random timeout during checkout (30% repro rate)"
```

**Environment-specific:**
```
"Login - Fails only on Safari 16 (works on Chrome/Firefox)"
```

**Regression:**
```
"[REGRESSION] Search - Filters broken after v2.3 update"
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Search existing bugs | Search tracker before writing | Before new report | Duplicate titles |
| Review component names | Check product terminology | When unsure of area | Consistent naming |
| Console for error codes | F12 → Console | Error-related bugs | Specific error text |
| Network for status codes | F12 → Network | API/server issues | HTTP status codes |
| Check for patterns | Review similar bugs | Writing title | Title conventions |
| User-facing text | Note exact error messages | Error bugs | Precise wording |
| Feature documentation | Check spec terminology | Complex features | Correct naming |
| Ask team | Slack/chat clarification | Uncertain | Standard terms |

---

## Bug Triage for Title Quality

### Title Quality Checklist

Before submitting, verify your title:

| Check | Question |
|-------|----------|
| Specific | Does it name the exact component? |
| Descriptive | Does it describe the actual behavior? |
| Contextual | Does it include when/how it happens? |
| Searchable | Could someone find this by searching? |
| Concise | Is it under 80 characters? |
| Professional | Is it neutral, not emotional or blaming? |

### When to Update Titles

| Situation | Action |
|-----------|--------|
| Investigation reveals different root cause | Update to reflect actual issue |
| Duplicate of existing bug | Close as duplicate, don't change original |
| Scope expanded (more components affected) | Update to reflect broader impact |
| Bug was misunderstood initially | Update for clarity |

---

## Professional Habits

### Documentation Habit
- **Do:** Use consistent terminology across all your bug titles
- **Do:** Include error codes/messages when available
- **Do:** Front-load the most important information
- **Warning:** Don't include suggested fixes in the title

### Communication Habit
- **Do:** Use product terminology, not internal jargon
- **Do:** Make titles readable aloud in standup meetings
- **Do:** Consider non-technical readers (PM, stakeholders)

### Time Management Habit
- **Do:** Spend 30-60 seconds crafting a good title
- **Do:** Search for duplicates using your title keywords
- **Warning:** Don't spend more time on title than description

### Warning Signs
- Developers asking "which button?" → Titles too vague
- Lots of duplicate bugs → Titles not searchable
- Bugs reassigned frequently → Component not clear
- "What does this bug mean?" questions → Titles unclear

---

## Modern Practice

### Titles in Automation-Assisted Workflows

Modern bug tracking systems use titles for:
- **Auto-routing:** Component keywords route to correct team
- **Duplicate detection:** Similarity matching to find duplicates
- **Dashboards:** Aggregating by component/type
- **AI summarization:** Titles feed release note generation

### Title Templates in Tools

Many tools support title templates:
```
JIRA: [Component] - Description | Severity
GitHub: type(scope): description
Linear: Area - What's wrong - Context
```

### Searchability Best Practices

For maximum findability:
- Use official product component names
- Include error codes exactly as shown
- Use standard verbs (fails, crashes, missing)
- Avoid abbreviations unless universal

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│              BUG TITLE QUICK REFERENCE                      │
├─────────────────────────────────────────────────────────────┤
│  FORMULA:                                                   │
│  [Component] - [What's Wrong] when [Context/Trigger]        │
│                                                             │
│  GOOD EXAMPLES:                                             │
│  • Login - Error 500 on valid credential submit             │
│  • Cart - Total not updated when quantity changed           │
│  • Search - No results for exact product name match         │
│  • Profile - Photo upload fails for files over 5MB          │
│                                                             │
│  TITLE CHECKLIST:                                           │
│  □ Names specific component                                 │
│  □ Describes actual behavior                                │
│  □ Includes trigger/context                                 │
│  □ Under 80 characters                                      │
│  □ Uses searchable keywords                                 │
│  □ Professional, neutral tone                               │
│                                                             │
│  AVOID:                                                     │
│  ✗ Vague: "Button doesn't work"                             │
│  ✗ Long narrative style                                     │
│  ✗ Commands: "Fix the login"                                │
│  ✗ Emotional: "URGENT!!! BROKEN!!!"                         │
│  ✗ Internal jargon users won't search                       │
│                                                             │
│  SPECIAL PREFIXES:                                          │
│  • [CRITICAL] for production blockers                       │
│  • [REGRESSION] for features that stopped working           │
│  • [INTERMITTENT] for inconsistent reproduction             │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Write bug titles using the Component-Behavior-Context formula
- [ ] Identify and fix common title problems
- [ ] Choose appropriate behavior words
- [ ] Keep titles concise yet informative
- [ ] Create searchable titles that help find duplicates
- [ ] Adapt title approach for different severity levels

---

## Mini-Project: Title Writing Practice (25 minutes)

### Scenario
Review and write bug titles for a variety of issues.

### Part 1: Fix Bad Titles (10 minutes)

Improve these titles:

1. "Error"
2. "The system is showing an incorrect value in the field where you enter your credit card number"
3. "Please fix ASAP urgent!!!"
4. "As a user I can't do the thing"
5. "Null pointer exception in UserService.java line 234"
6. "Sometimes when you click sometimes it works"

### Part 2: Write New Titles (10 minutes)

Write titles for these scenarios:

1. User tries to download a PDF report. Browser shows download starting but file is empty (0 bytes).

2. On the dashboard, the chart showing "Monthly Revenue" displays data from the wrong month (showing October data labeled as November).

3. When a user with 100+ items in cart tries to checkout, the page loads for 30+ seconds and then times out.

4. The "Forgot Password" link works in English but shows 404 error when the site language is set to Spanish.

5. Mobile app crashes immediately after opening on Android 14 devices.

### Part 3: Evaluate (5 minutes)

Rate your titles against the checklist:
- [ ] Component clear?
- [ ] Behavior described?
- [ ] Context included?
- [ ] Under 80 characters?
- [ ] Searchable?

### Evaluation Criteria
- [ ] Bad titles improved to be clear and specific
- [ ] New titles follow the formula
- [ ] Titles are appropriately concise
- [ ] Severity-appropriate language used
- [ ] Self-evaluation is honest and thorough

---

## Next Lesson Preview

In **Lesson 27: Capturing Evidence: Screenshots & Videos**, you'll learn how to capture and present visual evidence that makes bug reports undeniable and accelerates fixes.
