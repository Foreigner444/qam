# Lesson 37: Test Charters: Focused Exploration

## Module 4: Exploratory Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Create effective test charters that balance focus and flexibility
- Use the charter components: mission, areas, and time
- Adapt charters based on session findings
- Write charters for different testing goals
- Evaluate charter effectiveness

---

## Pattern: The Test Charter Framework

```
Test Charter Pattern:
├── MISSION (Why)
│   └── "Explore [target] to discover [information/bugs]"
├── AREAS (What)
│   ├── Features to test
│   ├── User flows to follow
│   └── Risks to investigate
├── TIME BOX (How Long)
│   └── Fixed duration (30-90 minutes typical)
├── ORACLES (How to Judge)
│   └── How you'll know if something is wrong
└── NOTES TEMPLATE
    ├── Observations
    ├── Questions
    ├── Bugs found
    └── Areas for follow-up
```

---

## Core Concepts

### What is a Test Charter?

A test charter is a **brief statement that guides an exploratory testing session**. It provides focus without prescribing exact steps.

> **Key Insight:** A charter answers "What should I explore?" without dictating "How should I test it?"

### Charter Format

The most common charter format:

```
"Explore [target area]
 with [resources/techniques]
 to discover [information about risks/quality]"

Examples:
├── "Explore the shopping cart with extreme quantities
│    to discover calculation and display issues"
├── "Explore user registration as a mobile user
│    to discover usability problems"
└── "Explore the search feature with special characters
    to discover input handling vulnerabilities"
```

### Charter vs. Test Case

| Aspect | Test Charter | Test Case |
|--------|--------------|-----------|
| **Specificity** | General direction | Exact steps |
| **Duration** | Time-boxed session | Until steps complete |
| **Flexibility** | Adapt as you learn | Follow as written |
| **Output** | Findings, bugs, insights | Pass/Fail |
| **Coverage** | Risk-based, emergent | Requirement-based |

---

## Analytical Thinking Framework

### Creating Effective Charters

```
Charter Creation Process:
├── Step 1: Identify the Risk
│   └── "What could go wrong in this area?"
├── Step 2: Define the Target
│   └── "What specific feature/flow will I explore?"
├── Step 3: Choose Resources/Techniques
│   └── "What approach will help find issues?"
├── Step 4: Set Time Box
│   └── "How long is appropriate?"
└── Step 5: Identify Oracles
    └── "How will I know if something is wrong?"
```

### Oracle Integration in Charters

Always specify which oracles will guide your judgment:

| Charter Focus | Primary Oracles |
|---------------|-----------------|
| New feature exploration | Specification, User Expectation |
| Regression investigation | Consistency, Historical |
| Usability assessment | User Expectation, Comparable |
| Security exploration | Specification, Heuristic |
| Performance observation | Statistical, Specification |

### Charter Scope Calibration

```
Charter Scope Spectrum:
Too Narrow ←───────── Just Right ─────────→ Too Broad

Too Narrow:
"Explore the submit button on the login page"
→ Not enough to fill a session

Just Right:
"Explore the login feature with invalid inputs
 to discover error handling issues"
→ Clear focus, room to explore

Too Broad:
"Explore the entire application to find bugs"
→ No focus, can't cover meaningfully
```

---

## Micro-Execution Drills

### Drill 1: Write a Charter (3 minutes)

**Context:** New checkout feature just released
**Risk:** Calculation errors could cost money

**Write a charter:**

**Model Solution:**
```
CHARTER: Checkout Calculations

Mission:
Explore the checkout calculation features
with various product combinations and discount codes
to discover pricing, tax, and total calculation errors

Target Areas:
├── Product subtotal calculation
├── Discount code application
├── Tax calculation
├── Shipping cost
└── Final total

Time Box: 45 minutes

Oracles:
├── Specification: Requirements doc for calculation rules
├── Consistency: Same inputs should give same totals
└── Statistical: Percentages should be mathematically correct

Resources:
├── Calculator for manual verification
├── Test discount codes
└── Products at various price points
```

---

### Drill 2: Evaluate Charters (3 minutes)

Rate these charters (Good/Needs Work/Poor):

| Charter | Rating |
|---------|--------|
| "Test the app" | ? |
| "Explore search with SQL injection strings to discover security vulnerabilities" | ? |
| "Explore user profile with slow network to discover timeout and error handling issues" | ? |
| "Click all buttons" | ? |

**Model Solution:**
| Charter | Rating | Reasoning |
|---------|--------|-----------|
| "Test the app" | Poor | Too vague, no focus, no goal |
| "Explore search with SQL injection strings to discover security vulnerabilities" | Good | Clear target, technique, goal |
| "Explore user profile with slow network to discover timeout and error handling issues" | Good | Clear target, condition, risks |
| "Click all buttons" | Needs Work | Has focus but no goal or purpose |

---

### Drill 3: Charter from Risk (4 minutes)

**Risk identified:** "Users complain about losing form data when session expires"

**Write a charter to investigate this:**

**Model Solution:**
```
CHARTER: Session Expiry Form Data

Mission:
Explore long forms during session expiry scenarios
to discover data loss and recovery issues

Target Areas:
├── Multi-step forms (registration, checkout)
├── Long text input fields
├── File upload forms
├── Draft save functionality

Time Box: 60 minutes

Techniques:
├── Start form, wait for session timeout
├── Complete form partially, trigger timeout
├── Check if drafts are saved automatically
├── Test "resume" or "recover" functionality

Oracles:
├── User Expectation: Users expect warning before data loss
├── Comparable: Good apps auto-save or warn
├── Specification: What does the spec say about drafts?

Expected Findings:
├── Where is data lost?
├── Are there warnings?
├── Can users recover?
└── Recommendations for improvement
```

---

### Drill 4: Adapt Charter Mid-Session (4 minutes)

**Original Charter:** "Explore file upload with large files to discover size limit handling"

**Session Finding:** You discovered the upload works for large files, but there's no progress indicator and users don't know if it's working.

**How would you adapt?**

**Model Solution:**
```
CHARTER ADAPTATION

Original Focus: Large file size limits
Discovery: Progress indicator is missing/broken

Options:
1. NOTE the finding, continue with original charter
   - Document progress indicator bug
   - Keep testing file sizes as planned

2. PIVOT to new charter (if more valuable)
   - "Explore file upload UX to discover feedback issues"
   - Investigate: progress bars, completion messages, error states

3. SPLIT remaining time
   - 15 min: Continue size testing
   - 15 min: Explore upload feedback issues

Decision Framework:
├── Is new finding more critical? → Consider pivot
├── Is original charter mostly complete? → Okay to pivot
├── Will team benefit from both findings? → Split time
└── Is new finding just a single bug? → Note and continue

Chosen Approach: SPLIT time
├── Complete one more size test series
├── Document progress indicator bug with evidence
└── Quick exploration of other upload feedback
```

---

## Deep Dive

### How Charters Guide Exploration

```
Charter Guidance Flow:
[Charter Written] → [Session Starts]
        │                  │
        │           [Explore Target]
        │                  │
        │         [Find Something?]
        │                  │
        │        ┌─────────┴─────────┐
        │        ↓                   ↓
        │   [Related to Charter]  [Unrelated]
        │        │                   │
        │   [Explore Deeply]    [Note, Continue]
        │        │                   │
        └────────┴───────────────────┘
                         │
                 [Session Ends]
                         │
                 [Document Results]
```

### Mental Model: Flashlight Exploration

Think of a charter like a **flashlight in a dark room**:
- Without flashlight (charter): Random wandering
- With flashlight: You can focus where you look
- Can still see things at the edge of the light
- Can point flashlight at new areas based on what you see

### Charter Time Box Guidelines

| Session Length | Best For |
|----------------|----------|
| 15-30 min | Quick investigation, known area |
| 45-60 min | Standard exploration session |
| 90 min | Complex feature, multiple scenarios |
| 2+ hours | Consider breaking into multiple charters |

### Charter Templates for Different Goals

**Bug Hunting:**
```
Explore [high-risk area]
with [aggressive/boundary inputs]
to discover [defects/failures]
```

**Usability Assessment:**
```
Explore [user flow]
as [persona/user type]
to discover [friction/confusion points]
```

**Security Exploration:**
```
Explore [attack surface]
with [security techniques/payloads]
to discover [vulnerabilities]
```

**Performance Observation:**
```
Explore [feature]
under [load/stress conditions]
to discover [performance issues]
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Charter review | Read charter before starting | Session start | Focus clarity |
| Time check | Monitor remaining time | During session | Pace adjustment |
| Coverage tracking | Note areas explored | Throughout | Gaps |
| Finding categorization | Tag as bug/question/observation | As you find things | Pattern recognition |
| Charter scoring | Rate charter effectiveness after | Session end | Improvement |
| Pivot decision | Assess if redirect needed | When major finding | Better use of time |
| Note template | Use consistent format | Throughout | Complete documentation |
| Debrief | Review findings | Session end | Synthesis |

---

## Bug Triage for Charter-Based Sessions

### Documenting Findings Against Charter

```
Session Documentation Template:
├── Charter: [paste charter]
├── Session Duration: [actual time]
├── Areas Explored:
│   ├── [area 1] - [coverage level: shallow/medium/deep]
│   ├── [area 2] - [coverage level]
│   └── [area 3] - [coverage level]
├── Bugs Found:
│   ├── BUG-001: [title] - Severity: [H/M/L]
│   └── BUG-002: [title] - Severity: [H/M/L]
├── Questions Raised:
│   ├── Q1: [question]
│   └── Q2: [question]
├── Observations:
│   └── [things noticed but not bugs]
└── Follow-up Charters:
    └── [new charters for future sessions]
```

### When Findings Don't Match Charter

| Situation | Action |
|-----------|--------|
| Found important bug outside charter scope | Document it, file it, continue charter |
| Charter area is clean, other area looks risky | Note charter complete, document new risk |
| Discovered charter was based on wrong assumption | Adapt charter, document the learning |
| Found so many bugs, can't complete charter | Document findings, create follow-up charter |

---

## Professional Habits

### Documentation Habit
- **Do:** Write charter before starting (even if brief)
- **Do:** Track time spent on charter areas
- **Do:** Note coverage depth for each area
- **Warning:** Don't skip charter writing to "save time"

### Communication Habit
- **Do:** Share charters with team for alignment
- **Do:** Report charter completion/findings
- **Do:** Propose follow-up charters from findings

### Time Management Habit
- **Do:** Respect time box (set timer)
- **Do:** Leave 5-10 min at end for documentation
- **Warning:** Don't run over time without conscious decision

### Warning Signs
- Sessions with no charters → Random exploration
- Charters too vague → No meaningful focus
- Never completing charters → Scope too large
- Same charters repeatedly → Not progressing

---

## Modern Practice

### Charters in Test Management

Modern test management includes:
- Charter library (reusable templates)
- Charter assignment tracking
- Charter coverage reporting
- Charter effectiveness metrics

### Team Charter Planning

```
Sprint Charter Planning:
├── Review new features → Charters for exploration
├── Review risk areas → Targeted charters
├── Review bug clusters → Investigation charters
└── Assign charters to testers based on expertise
```

### AI-Assisted Charter Creation

Use AI to generate charter ideas:
- "Generate 5 exploratory test charters for a payment processing feature"
- "What risks should I explore in a user authentication system?"

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│              TEST CHARTER QUICK REFERENCE                   │
├─────────────────────────────────────────────────────────────┤
│  CHARTER FORMAT:                                            │
│  "Explore [target area]                                     │
│   with [resources/techniques]                               │
│   to discover [information about risks/quality]"            │
│                                                             │
│  CHARTER COMPONENTS:                                        │
│  • Mission: What and why                                    │
│  • Target: Specific features/areas                          │
│  • Time Box: Session duration (30-90 min)                   │
│  • Oracles: How to judge right/wrong                        │
│                                                             │
│  GOOD CHARTER CHECKLIST:                                    │
│  □ Clear target area                                        │
│  □ Specific enough to focus                                 │
│  □ Broad enough to explore                                  │
│  □ States what you want to discover                         │
│  □ Achievable in time box                                   │
│                                                             │
│  COMMON CHARTER TYPES:                                      │
│  • Bug hunting: Aggressive inputs, boundaries               │
│  • Usability: User personas, flows                          │
│  • Security: Attack vectors, payloads                       │
│  • Performance: Load, stress conditions                     │
│                                                             │
│  TIME BOXES:                                                │
│  • 15-30 min: Quick investigation                           │
│  • 45-60 min: Standard session                              │
│  • 90 min: Complex exploration                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Write a test charter with clear mission and scope
- [ ] Determine appropriate time box for a charter
- [ ] Include relevant oracles in charter planning
- [ ] Adapt a charter based on session findings
- [ ] Evaluate charter quality (too narrow/broad)
- [ ] Document session results against the charter

---

## Mini-Project: Charter Creation Workshop (35 minutes)

### Scenario
Create a set of test charters for a new feature release.

### New Feature: Team Collaboration Tools
A project management app is releasing:
- Real-time document editing (multiple users)
- Comment threads on documents
- @mentions for team notifications
- File version history

### Assignment

**Part 1: Risk Identification (10 minutes)**
List 5 risks for each feature area (20 risks total).

**Part 2: Charter Creation (15 minutes)**
Write 4 complete charters (one for each feature area):
- Include mission, target areas, time box, oracles
- Ensure appropriate scope

**Part 3: Charter Review (10 minutes)**
- Rate each charter against the checklist
- Identify any charters that need refinement
- Estimate total testing time

### Template

```
FEATURE: [name]

Risks Identified:
1. 
2. 
3. 
4. 
5. 

CHARTER:
Mission:
Explore [target]
with [techniques]
to discover [risks]

Target Areas:
- 
- 
- 

Time Box: [duration]

Oracles:
- 
- 

Self-Review:
□ Clear target   □ Right scope   □ Discoverable goal
```

### Evaluation Criteria
- [ ] Risks identified are realistic and testable
- [ ] Charters are complete with all components
- [ ] Scope is appropriate (not too narrow/broad)
- [ ] Oracles are explicitly stated
- [ ] Time boxes are realistic

---

## Next Lesson Preview

In **Lesson 38: Session-Based Test Management (SBTM)**, you'll learn a formal approach to managing exploratory testing sessions — tracking time, coverage, and findings systematically.
