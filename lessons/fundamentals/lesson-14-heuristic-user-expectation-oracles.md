# Lesson 14: Heuristic & User Expectation Oracles

## Module F3: Test Oracles | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Apply heuristic oracles using testing principles
- Apply user expectation oracle based on reasonable user behavior
- Use these oracles when explicit oracles don't exist
- Balance subjectivity with professional rigor

---

## Pattern: Heuristic Oracle

```
Heuristic Oracle:
├── DEFINITION: Apply testing rules of thumb and principles
│
├── SOURCE: Testing heuristics, principles, experience
│
├── USAGE: "The CRUD heuristic says we should test delete..."
│
├── STRENGTH: Works without documentation, guides exploration
│
└── LIMITATION: Subjective, requires expertise to apply well
```

---

## Core Concepts

### Heuristic Oracle Deep Dive

**When to use:** Exploratory testing, no specification, edge case discovery

```
Common Testing Heuristics:
├── CRUD: Can I Create, Read, Update, Delete?
├── BOUNDARIES: What happens at min, max, edges?
├── ZEROS & NULLS: What about empty, none, nothing?
├── TIMING: What about slow, fast, simultaneous?
├── INTERRUPTION: What if I stop mid-process?
└── FEW HICCUPS: File, Environment, Where, How, Input, Configuration, 
                 Users, Platform, Scenarios
```

**Bug report using heuristic oracle:**
> "Applying the 'interruption' heuristic: Closing the browser during file upload leaves partial file on server that can't be deleted or resumed. A robust system should handle mid-process interruption gracefully."

### User Expectation Oracle Deep Dive

```
User Expectation Oracle:
├── DEFINITION: What would a reasonable user expect?
│
├── SOURCE: Common sense, UX principles, human behavior
│
├── USAGE: "Users expect confirmation before destructive action"
│
├── STRENGTH: Catches usability issues, fills spec gaps
│
└── LIMITATION: "Reasonable" is subjective, varies by user
```

**When to use:** Usability testing, UX validation, common sense checks

**Bug report using user expectation oracle:**
> "Users reasonably expect that clicking 'Save' actually saves their work. Current behavior: Clicking 'Save' shows success message, but data is lost on page refresh. This violates fundamental user expectations for save functionality."

---

## Analytical Thinking Framework

### Key Testing Heuristics Reference

| Heuristic | Full Name | What to Test |
|-----------|-----------|--------------|
| **CRUD** | Create, Read, Update, Delete | Data lifecycle operations |
| **BVA** | Boundary Value Analysis | Edges, limits, boundaries |
| **SFDIPOT** | Structure, Function, Data, Interface, Platform, Operations, Time | System aspects |
| **FEW HICCUPS** | File, Environment, Where, How, Input, Config, Users, Platform, Scenarios | Testing dimensions |
| **RCRCRC** | Recent, Core, Risk, Configuration, Repaired, Chronic | Regression focus areas |

### User Expectation Principles

```
User Expectations by Category:

FEEDBACK:
├── System should respond to every action
├── Progress indicators for long operations
├── Confirmation of successful actions
└── Clear error messages when things fail

CONTROL:
├── User can cancel operations
├── User can undo mistakes
├── User controls their data
└── User can go back

SAFETY:
├── Confirmation before destructive actions
├── No data loss without warning
├── Secure handling of sensitive data
└── Clear consequences before action

CONSISTENCY:
├── Same action → same result
├── Similar features work similarly
├── Terminology is consistent
└── Visual patterns are consistent
```

### Combining Heuristics with User Expectation

```
Combined Approach:
├── HEURISTIC: Test the delete function (CRUD)
│
├── USER EXPECTATION: 
│   ├── Confirmation dialog before delete
│   ├── Success message after delete
│   ├── Option to undo (if possible)
│   └── Related data handled appropriately
│
└── TEST CASES:
    ├── TC1: Delete with confirmation (CRUD + UX)
    ├── TC2: Cancel delete operation (UX control)
    ├── TC3: Delete cascade warning (UX safety)
    └── TC4: Undo delete if supported (UX forgiveness)
```

---

## Micro-Execution Drills

### Drill 1: Apply CRUD Heuristic (3 minutes)

For a "Comment" feature on a blog, apply CRUD heuristic:

| Operation | Test Considerations |
|-----------|---------------------|
| Create | ? |
| Read | ? |
| Update | ? |
| Delete | ? |

**Model Solution:**
| Operation | Test Considerations |
|-----------|---------------------|
| Create | Add comment: valid text, empty text, max length, special chars, as logged-in user, as anonymous |
| Read | View single comment, view all comments, sort by date, pagination, nested replies |
| Update | Edit own comment, edit time limit, edit others' comments (should fail), preserve formatting |
| Delete | Delete own comment, delete others' (should fail), cascade to replies, soft vs hard delete |

### Drill 2: Apply User Expectation Oracle (3 minutes)

**Feature:** Form with unsaved changes
**Question:** What would users expect when navigating away?

**Model Solution:**
```
User Expectations for Unsaved Form Changes:

EXPECTATION 1: Warning before losing data
└── "You have unsaved changes. Are you sure you want to leave?"

EXPECTATION 2: Options to save or discard
├── "Save" - Save changes and navigate
├── "Don't Save" - Discard and navigate
└── "Cancel" - Stay on page

EXPECTATION 3: Works across navigation types
├── Browser back button
├── Clicking a link
├── Closing tab/window
└── Refreshing page

EXPECTATION 4: No false positives
└── Don't warn if nothing actually changed
```

### Drill 3: Heuristic Bug Report (4 minutes)

**Observation:** Uploading a 0-byte file causes a server error.

Write a bug report using heuristic oracle:

**Model Solution:**
```
Title: File upload crashes with empty (0-byte) file

Oracle Type: Heuristic
Oracle Source: Zero/Empty heuristic (from FEW HICCUPS - Input)

Heuristic Applied: "What happens with nothing/empty/zero?"

Test Case:
├── Action: Upload a 0-byte file
├── Expected: Graceful handling (error message or acceptance)
└── Actual: Server error 500

Oracle Statement:
"The zeros/empty heuristic says systems should handle empty inputs
gracefully. A 0-byte file is a valid edge case that users might 
encounter (empty placeholder files, failed downloads). The system
should either accept it or provide a clear error message, not crash."

Impact: Poor user experience, potential security concern (crash)

Related Tests (same heuristic):
├── Empty text field → Works (validation message)
├── Empty dropdown selection → Works (required field error)
└── Empty file upload → CRASH ← This bug
```

### Drill 4: User Expectation vs Specification Conflict (3 minutes)

**Specification:** "Session expires after 15 minutes of inactivity."
**User Expectation:** "Don't lose my work when session expires."

How would you handle this?

**Model Solution:**
```
Conflict Analysis:
├── Spec says: Expire session after 15 minutes
├── Users expect: Don't lose their work
└── Both are valid concerns

Resolution Approaches:
├── OPTION 1: Warn before expiry
│   └── "Your session will expire in 2 minutes. Click to extend."
│
├── OPTION 2: Auto-save draft
│   └── Save work locally, restore after re-login
│
├── OPTION 3: Grace period with prompt
│   └── After 15 min, prompt to continue (not immediate logout)
│
└── OPTION 4: Report as UX issue
    └── "Spec meets security requirement but conflicts with UX.
         Recommend adding session warning feature."

Test Both:
├── Test that session DOES expire (per spec)
└── Report that user experience is poor (per user expectation)
```

---

## Deep Dive: Heuristic Frameworks

### The FEW HICCUPS Heuristic

```
FEW HICCUPS (Things to Test):
├── F - Files: What files does it use, create, modify?
├── E - Environment: OS, hardware, network conditions
├── W - Where: Location, region, time zones
│
├── H - How: Different ways to perform same action
├── I - Input: All types of input data
├── C - Configuration: Settings, preferences, modes
├── C - Communication: APIs, integrations, messages
├── U - Users: Different user types, permissions
├── P - Platform: Browsers, devices, OS versions
├── S - Scenarios: User journeys, workflows
```

### The RCRCRC Heuristic (Regression Focus)

```
RCRCRC (Where to Focus Regression Testing):
├── Recent: Newly added or changed features
├── Core: Critical functionality used by most users
├── Risk: Features with high business/user impact
├── Configuration: Features affected by settings
├── Repaired: Recently fixed bugs (verify fix holds)
└── Chronic: Areas that frequently have problems
```

### Nielsen's Usability Heuristics (User Expectation)

```
10 Usability Heuristics:
├── 1. Visibility of system status
├── 2. Match between system and real world
├── 3. User control and freedom
├── 4. Consistency and standards
├── 5. Error prevention
├── 6. Recognition rather than recall
├── 7. Flexibility and efficiency of use
├── 8. Aesthetic and minimalist design
├── 9. Help users recognize, diagnose, recover from errors
└── 10. Help and documentation
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Heuristic checklist | Run through heuristic list | Exploratory testing | Uncovered test areas |
| User journey mapping | Walk through as user | UX validation | Friction points |
| Think-aloud testing | Narrate expectations | Understanding UX | Violated expectations |
| Persona testing | Test as different user types | Diverse expectations | User type-specific issues |
| Common sense check | "What would I expect?" | Gap analysis | Obvious missing functionality |

---

## Bug Triage: Subjective Oracle Handling

### Strengthening Subjective Findings

When using heuristic or user expectation oracles, strengthen your case:

```
Weak: "This doesn't feel right"
Strong: "This violates the 'user control' heuristic—users can't cancel 
        this operation once started. Per Nielsen's heuristic #3, users 
        should always have an exit path."

Weak: "Users won't like this"
Strong: "Testing with 5 colleagues, 4/5 expected a confirmation dialog 
        before delete. This matches the common UX pattern seen in 
        [3 comparable products]."
```

### When Subjective Findings Are Valid Bugs

| Subjective Finding | Valid Bug If... |
|--------------------|-----------------|
| "This is confusing" | Multiple users are confused; there's a clearer alternative |
| "This is unexpected" | Violates established patterns; causes user errors |
| "This feels slow" | Measurably slower than threshold or competitors |
| "This seems wrong" | Contradicts domain knowledge or common sense |

---

## Professional Habits

### Documentation
- Name the heuristic you're applying
- Explain WHY the expectation exists
- Provide evidence beyond personal opinion

### Communication
- Distinguish between spec bugs and UX concerns
- Frame user expectations with evidence
- Suggest solutions, not just problems

### Time Management
- Use heuristics to guide exploratory sessions
- Don't over-document every heuristic application
- Focus on findings, not process

### Warning: Subjectivity Trap
These oracles are powerful but subjective:
- Your expectation may not match users'
- Cultural differences affect expectations
- Support your claims with evidence
- Be open to "it's intentional, not a bug"

---

## Modern Practice: User Research Integration

```
Validating User Expectations:
├── USER INTERVIEWS: What do users actually expect?
├── USABILITY STUDIES: Watch users encounter issues
├── ANALYTICS: Where do users struggle?
├── A/B TESTING: Which approach do users prefer?
└── FEEDBACK ANALYSIS: What do users complain about?

QA can leverage this data as oracle:
"User research shows 72% of users expect email confirmation. 
Current implementation provides no confirmation."
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  HEURISTIC & USER EXPECTATION ORACLES REFERENCE             │
├─────────────────────────────────────────────────────────────┤
│  HEURISTIC ORACLE                                           │
│  • Use: Exploratory testing, no spec, edge cases           │
│  • Source: Testing principles (CRUD, FEW HICCUPS, etc.)    │
│  • Statement: "The [heuristic] suggests testing X"         │
│  • Pitfall: Subjective; name your heuristic               │
├─────────────────────────────────────────────────────────────┤
│  USER EXPECTATION ORACLE                                    │
│  • Use: UX validation, common sense, spec gaps             │
│  • Source: Reasonable user behavior, UX principles          │
│  • Statement: "Users would reasonably expect X"            │
│  • Pitfall: "Reasonable" varies; gather evidence           │
├─────────────────────────────────────────────────────────────┤
│  KEY HEURISTICS                                             │
│  • CRUD: Create, Read, Update, Delete                      │
│  • FEW HICCUPS: File, Environment, Where, How, Input,      │
│    Configuration, Communication, Users, Platform, Scenarios│
│  • RCRCRC: Recent, Core, Risk, Config, Repaired, Chronic   │
├─────────────────────────────────────────────────────────────┤
│  STRENGTHENING SUBJECTIVE FINDINGS                         │
│  • Name your heuristic/principle                           │
│  • Cite UX research or guidelines                          │
│  • Provide evidence (other users, comparables)             │
│  • Suggest solutions                                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can apply common testing heuristics (CRUD, FEW HICCUPS)
- [ ] You can articulate user expectations with principles
- [ ] You can document subjective findings professionally
- [ ] You understand the limitations of subjective oracles
- [ ] You can strengthen subjective claims with evidence
- [ ] You can distinguish UX concerns from spec bugs

---

## Mini-Project: Heuristic Exploration

**Scenario:** Explore a "Task Management" feature using heuristics.

**Feature Description:**
- Create tasks with title, description, due date
- Assign tasks to team members
- Mark tasks complete
- Filter and search tasks
- Delete tasks

**Task:**
1. Apply CRUD heuristic—list all test considerations
2. Apply FEW HICCUPS heuristic—identify 5 additional test areas
3. Apply user expectation oracle—list 5 expectations
4. Write 5 bug reports using heuristic or user expectation oracles
5. For each finding, explain how you'd strengthen the case

**Deliverable:** Heuristic exploration report with bug reports

**Time:** 40 minutes

---

## Next Lesson Preview

**Lesson 15: Oracle Selection: Matching Oracle to Context**

You'll learn to choose the right oracle for any situation:
- Decision framework for oracle selection
- Combining multiple oracles
- Oracle strength assessment
- When no oracle seems to fit

---

*Module F3: Test Oracles | Lesson 14 of 5 | Foundations Level*
