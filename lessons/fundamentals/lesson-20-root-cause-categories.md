# Lesson 20: Root Cause Categories: Why Bugs Happen

## Module F4: Bug Fundamentals | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Categorize bugs by root cause
- Distinguish requirements bugs from implementation bugs
- Use root cause analysis to improve testing
- Apply defect clustering to prioritize testing

---

## Pattern: Root Cause Categories

```
Root Cause Categories:
├── REQUIREMENTS: Bug in what we were asked to build
│   ├── Missing requirement
│   ├── Ambiguous requirement
│   └── Wrong requirement
│
├── DESIGN: Bug in how we planned to build it
│   ├── Architecture flaw
│   ├── Algorithm error
│   └── Interface mismatch
│
├── IMPLEMENTATION: Bug in the code
│   ├── Logic error
│   ├── Syntax error
│   └── Integration error
│
├── CONFIGURATION: Bug in setup/settings
│   ├── Environment config
│   ├── Deployment config
│   └── Feature flags
│
└── EXTERNAL: Bug from outside our control
    ├── Third-party service
    ├── Browser/OS issue
    └── Network/infrastructure
```

---

## Core Concepts

### Why Root Cause Matters

```
Root Cause Analysis Benefits:
├── PREVENTION: Fix the source, not symptoms
├── TESTING: Know where to focus testing
├── PROCESS: Improve to prevent recurrence
└── METRICS: Track patterns over time
```

### Root Cause Categories Explained

| Category | Description | Example | Prevention |
|----------|-------------|---------|------------|
| **Requirements** | Spec was wrong/missing | Feature missing edge case | Better requirements review |
| **Design** | Architecture/approach flawed | Race condition | Design review |
| **Implementation** | Code error | Off-by-one bug | Code review, unit tests |
| **Configuration** | Settings/environment | Wrong API endpoint | Config validation |
| **External** | Third-party/dependency | API vendor changed format | Dependency monitoring |

### Defect Clustering Principle

> **"80% of bugs are found in 20% of modules"** (Pareto Principle)

```
Defect Clustering:
├── After finding a bug, explore nearby code intensively
├── Track which modules produce the most bugs
├── Prioritize testing in historically buggy areas
├── Use defect density metrics to guide planning
└── Ask: "What else could be wrong here?"
```

---

## Analytical Thinking Framework

### Root Cause Classification

```
Bug Classification Decision Tree:
│
├── Was the requirement complete and clear?
│   └── NO → Requirements Bug
│
├── Was the design approach correct?
│   └── NO → Design Bug
│
├── Was the code implemented correctly per design?
│   └── NO → Implementation Bug
│
├── Was the environment/config correct?
│   └── NO → Configuration Bug
│
└── Was it caused by external dependency?
    └── YES → External Bug
```

### Root Cause in Bug Reports

```
Root Cause Section:
├── CATEGORY: [Requirements | Design | Implementation | Config | External]
├── SUBCATEGORY: [Specific type]
├── ANALYSIS: How we determined root cause
├── PREVENTION: How to prevent similar bugs
└── RELATED: Other bugs with same root cause
```

---

## Micro-Execution Drills

### Drill 1: Classify Root Cause (4 minutes)

Classify each bug's root cause:

| Bug Description | Category |
|-----------------|----------|
| Spec didn't mention what happens when cart is empty | ? |
| Developer used `=` instead of `==` in comparison | ? |
| Staging server had wrong database connection string | ? |
| Payment API changed response format without notice | ? |
| Login flow doesn't handle concurrent requests | ? |

**Model Solution:**
| Bug | Category | Reasoning |
|-----|----------|-----------|
| Empty cart not in spec | Requirements | Missing requirement |
| `=` vs `==` | Implementation | Code logic error |
| Wrong connection string | Configuration | Environment setup |
| API changed format | External | Third-party dependency |
| Concurrent requests | Design | Architecture didn't account for concurrency |

### Drill 2: Apply Defect Clustering (3 minutes)

You found a bug in the user registration form (email validation). Where should you focus next?

**Model Solution:**
```
Defect Clustering Focus Areas:
├── SAME FORM: Test all other fields in registration
│   ├── Password validation
│   ├── Phone number validation
│   ├── Username validation
│   └── Date of birth validation
│
├── SAME PATTERN: Other email fields in system
│   ├── Profile update email
│   ├── Newsletter signup email
│   ├── Contact form email
│   └── Password reset email
│
├── SAME CODE: Other validation logic
│   ├── Search input validation
│   ├── Payment form validation
│   └── Address form validation
│
└── SAME DEVELOPER: Other recent work by same dev
    └── (Check commit history for patterns)
```

### Drill 3: Root Cause Prevention (4 minutes)

For each root cause, suggest prevention:

| Root Cause | Prevention |
|------------|------------|
| Missing edge case in requirements | ? |
| Race condition not considered | ? |
| Typo in environment variable | ? |

**Model Solution:**
| Root Cause | Prevention |
|------------|------------|
| Missing edge case | Requirements review with test scenarios, acceptance criteria checklist |
| Race condition | Design review, concurrency testing added to test plan |
| Environment typo | Infrastructure as code, automated config validation |

### Drill 4: Bug Trend Analysis (3 minutes)

Given this data, what's the main problem?

| Month | Requirements | Design | Implementation | Config |
|-------|--------------|--------|----------------|--------|
| Jan | 5 | 3 | 20 | 2 |
| Feb | 4 | 4 | 18 | 3 |
| Mar | 6 | 2 | 22 | 1 |

**Model Solution:**
```
Analysis:
├── Implementation bugs dominate (60+ over 3 months)
├── ~7x more than any other category
├── This pattern suggests:
│   ├── Code review process needs improvement
│   ├── Unit test coverage likely insufficient
│   └── Developers may need training/support

Recommendations:
├── Implement mandatory code review
├── Add unit test coverage requirements
├── Conduct code quality training
└── Consider pair programming for complex features
```

---

## Deep Dive: Prevention Strategies by Category

### Requirements Bug Prevention

```
Requirements Prevention:
├── Shift-left: QA reviews requirements early
├── Acceptance criteria: Clear, testable criteria
├── Three Amigos: PO, Dev, QA discuss before dev
├── Edge cases: Explicitly document edge cases
└── Examples: Use concrete examples in requirements
```

### Design Bug Prevention

```
Design Prevention:
├── Design review: Include QA in design discussions
├── Threat modeling: Consider failure modes
├── Prototyping: Validate design before full build
├── Patterns: Use proven design patterns
└── NFRs: Address performance, scalability early
```

### Implementation Bug Prevention

```
Implementation Prevention:
├── Code review: Mandatory peer review
├── Unit tests: High coverage, tested edge cases
├── Static analysis: Automated code scanning
├── Pair programming: Two eyes on code
└── Clean code: Follow coding standards
```

### Configuration Bug Prevention

```
Configuration Prevention:
├── Infrastructure as code: Version-controlled config
├── Environment parity: Keep envs identical
├── Config validation: Automated checks on deploy
├── Secret management: Secure credential handling
└── Documentation: Clear config documentation
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| 5 Whys | Ask "why" repeatedly | Any bug | Root cause chain |
| Code review | Examine fix for insights | After fix | What was wrong |
| Module analysis | Review bugs by module | Planning | Clustering patterns |
| Timeline analysis | When was bug introduced | Investigation | Which change caused it |
| Cross-reference | Link related bugs | Pattern finding | Common root causes |

---

## Professional Habits

### Documentation
- Always record root cause in bug reports
- Track root cause categories in metrics
- Link related bugs by root cause

### Communication
- Share root cause analysis with team
- Suggest process improvements
- Report clustering patterns to management

### Time Management
- Do quick root cause analysis (2-5 min) per bug
- Deep analysis only for critical/recurring bugs
- Use clustering to prioritize exploration

### Warning: Blame vs. Root Cause
Root cause analysis is about learning, not blame:
- Focus on process, not people
- Ask "how can we prevent?" not "who made mistake?"
- Create psychologically safe environment

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  ROOT CAUSE CATEGORIES QUICK REFERENCE                      │
├─────────────────────────────────────────────────────────────┤
│  CATEGORIES                                                 │
│  • Requirements: Spec wrong/missing/ambiguous               │
│  • Design: Architecture/approach flawed                     │
│  • Implementation: Code error                               │
│  • Configuration: Settings/environment wrong                │
│  • External: Third-party/dependency issue                   │
├─────────────────────────────────────────────────────────────┤
│  DEFECT CLUSTERING                                          │
│  "80% of bugs in 20% of modules"                           │
│  • Found a bug? Check nearby code                          │
│  • Track bug density by module                             │
│  • Prioritize historically buggy areas                     │
├─────────────────────────────────────────────────────────────┤
│  PREVENTION FOCUS                                           │
│  • Requirements: Early QA review, Three Amigos             │
│  • Design: Design review, threat modeling                  │
│  • Implementation: Code review, unit tests                 │
│  • Configuration: IaC, validation, parity                  │
├─────────────────────────────────────────────────────────────┤
│  5 WHYS TECHNIQUE                                           │
│  Bug: Login fails                                          │
│  Why 1? Auth token invalid                                 │
│  Why 2? Token generation wrong                             │
│  Why 3? Timezone not handled                               │
│  Why 4? Spec didn't mention timezone                       │
│  Why 5? Requirements review incomplete                     │
│  Root Cause: Requirements process                          │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next module when:**
- [ ] You can classify bugs by root cause category
- [ ] You understand defect clustering principle
- [ ] You can suggest prevention for each category
- [ ] You can use 5 Whys technique
- [ ] You focus on process improvement, not blame
- [ ] You apply clustering to guide your testing

---

## Module F4 Complete!

**Congratulations!** You've completed Module F4: Bug Fundamentals.

**What you learned:**
- Writing professional bug reports
- Severity vs Priority classification
- Steps to reproduce mastery
- Bug lifecycle management
- Root cause analysis

---

## FOUNDATIONS LEVEL COMPLETE!

**Congratulations!** You've completed all 20 Foundations lessons.

**Summary of Foundations:**
- Module F1: Testing Basics (Lessons 1-5)
- Module F2: Test Case Design (Lessons 6-10)
- Module F3: Test Oracles (Lessons 11-15)
- Module F4: Bug Fundamentals (Lessons 16-20)

**Next Level: BEGINNER**
- Module 1: Test Execution
- Module 2: Bug Reporting Mastery
- Module 3: CRUD Testing
- Module 4: Exploratory Testing

---

## Checkpoint 1: Foundations Assessment

**Before moving to Beginner, verify:**
- [ ] You can write complete test cases with oracles
- [ ] You can write professional bug reports
- [ ] You can apply test design techniques (EP, BVA, Decision Tables)
- [ ] You understand test levels and the testing pyramid
- [ ] You can select appropriate test oracles

**Skills Test:** Write 5 test cases with explicit oracles and 2 bug reports for a login feature.

**Time Limit:** 35 minutes

---

*Module F4: Bug Fundamentals | Lesson 20 of 5 | Foundations Level*
