# Lesson 38: Session-Based Test Management (SBTM)

## Module 4: Exploratory Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Explain Session-Based Test Management principles
- Structure testing sessions with proper documentation
- Track testing effort and coverage using SBTM metrics
- Create session sheets that capture valuable information
- Use SBTM to make exploratory testing visible to stakeholders

---

## Pattern: The SBTM Framework

```
SBTM Pattern:
├── SESSION (Unit of Work)
│   ├── Charter: What to explore
│   ├── Time Box: Uninterrupted period
│   ├── Tester: Who executed
│   └── Output: Session sheet
├── METRICS
│   ├── Session time: Duration
│   ├── Test design & execution: Actual testing time
│   ├── Bug investigation: Time on found bugs
│   ├── Setup/Opportunity: Non-testing time
│   └── Charter vs Opportunity: On/off charter ratio
├── DEBRIEF
│   ├── Review session with lead
│   ├── Discuss findings
│   └── Plan follow-up
└── TRACKING
    ├── Coverage areas tested
    ├── Risk areas addressed
    └── Testing progress visibility
```

---

## Core Concepts

### What is SBTM?

Session-Based Test Management is a **method for organizing and measuring exploratory testing**. Created by James and Jonathan Bach, it makes exploratory testing accountable and visible.

> **Key Insight:** SBTM brings structure to exploration without eliminating flexibility. You can measure what was done without scripting what to do.

### The Session

A session is an **uninterrupted block of testing time** (typically 60-120 minutes):

| Session Element | Description |
|-----------------|-------------|
| **Charter** | Mission for the session |
| **Time box** | Duration (usually 90 min) |
| **Single tester** | One person, full focus |
| **No interruptions** | Dedicated time |
| **Session sheet** | Documentation output |

### SBTM Time Categories

```
Time Breakdown in a Session:
├── TEST DESIGN & EXECUTION (TDE)
│   └── Actually testing the product
├── BUG INVESTIGATION & REPORTING (BIR)
│   └── Writing bugs, investigating findings
├── SESSION SETUP (SS)
│   └── Preparation, environment setup
└── NON-TEST OPPORTUNITY (NTO)
    └── Interruptions, meetings, unrelated work

Example Session (90 minutes):
├── TDE: 65 min (testing)
├── BIR: 15 min (filing 2 bugs)
├── SS: 5 min (setup)
└── NTO: 5 min (answered question)
```

---

## Analytical Thinking Framework

### Session Planning

```
Session Planning Checklist:
├── Charter written and clear
├── Time block reserved (no meetings)
├── Environment ready
├── Test data available
├── Note-taking setup ready
├── Bug tracker accessible
└── Session sheet template ready
```

### Coverage Tracking with SBTM

```
Coverage Areas Matrix:
                    |  Session 1  |  Session 2  |  Session 3  |
Feature A           |     ✓✓      |      -      |      ✓      |
Feature B           |      ✓      |     ✓✓      |      -      |
Feature C           |      -      |      ✓      |     ✓✓      |
Feature D           |      -      |      -      |      ✓      |

Legend: ✓ = touched, ✓✓ = deep testing, - = not tested
```

### Session Effectiveness Metrics

| Metric | Calculation | What It Shows |
|--------|-------------|---------------|
| **Test Focus** | TDE / Total Time | % time actually testing |
| **Bug Yield** | Bugs / Session | Productivity |
| **Charter Completion** | Areas covered / Planned | Focus adherence |
| **On-Charter** | Charter work / Total | Discipline |

---

## Micro-Execution Drills

### Drill 1: Session Time Categorization (3 minutes)

Categorize each activity (TDE, BIR, SS, NTO):

| Activity | Category |
|----------|----------|
| Testing login with invalid passwords | ? |
| Writing bug report for crashed page | ? |
| Installing browser update | ? |
| Answering Slack message about other project | ? |
| Reproducing a bug 5 more times | ? |

**Model Solution:**
| Activity | Category | Reasoning |
|----------|----------|-----------|
| Testing login with invalid passwords | TDE | Active testing |
| Writing bug report for crashed page | BIR | Bug documentation |
| Installing browser update | SS | Session setup |
| Answering Slack message about other project | NTO | Interruption |
| Reproducing a bug 5 more times | BIR | Bug investigation |

---

### Drill 2: Session Sheet Creation (5 minutes)

Complete this session sheet:

**Context:** 60-minute session testing search functionality. Found 2 bugs. Had 10 minutes of environment issues.

**Model Solution:**
```
SESSION SHEET

Charter: Explore search feature with various query types 
         to discover accuracy and performance issues

Tester: [Your name]
Date: [Today]
Duration: 60 minutes
Environment: Staging, Chrome 121, Windows 11

TIME BREAKDOWN:
├── Test Design & Execution (TDE): 40 min
├── Bug Investigation & Reporting (BIR): 10 min
├── Session Setup (SS): 10 min (environment issues)
└── Non-Test Opportunity (NTO): 0 min

AREAS COVERED:
├── Text search: Deep
├── Filter combinations: Medium
├── Sort with search: Light
├── Empty search: Light
└── Special characters: Medium

BUGS FOUND:
1. BUG-101: Search returns 0 results for exact matches (High)
2. BUG-102: Sort dropdown resets after search (Medium)

QUESTIONS/OBSERVATIONS:
├── Q: Is partial matching expected?
├── Q: Why is search slow (3+ seconds)?
└── Observation: Pagination seems to break with filters

FOLLOW-UP CHARTERS:
├── Explore search performance with large datasets
└── Explore pagination with various filters

TEST FOCUS: 40/60 = 67%
```

---

### Drill 3: Debrief Preparation (4 minutes)

Prepare debrief talking points for this session:
- Charter: Checkout flow
- Time: 90 min
- Found: 1 critical bug (payment fails), 2 medium bugs
- Coverage: 4 of 6 planned areas

**Model Solution:**
```
DEBRIEF TALKING POINTS

Summary:
"Explored checkout flow for 90 minutes. Found 1 critical 
and 2 medium severity bugs. Covered 4 of 6 areas."

Key Findings:
1. CRITICAL: Payment processing fails intermittently
   - ~30% failure rate
   - No error message to user
   - Recommend blocking release

2. MEDIUM: Shipping address not validating zip codes
3. MEDIUM: Discount code field accepts expired codes

Coverage Gaps:
├── Not tested: Gift cards
├── Not tested: International shipping
└── Reason: Focused on critical payment issue

Recommendations:
├── Fix payment bug before release
├── Schedule follow-up session for gift cards
└── Need clarification on discount code rules

Questions for Lead:
├── Is 30% payment failure our system or gateway?
├── Who owns discount code business rules?
└── Should I pair with dev to investigate payment?

Proposed Next Session:
"Explore gift card and international shipping in checkout"
```

---

### Drill 4: Calculate Session Metrics (3 minutes)

Given these 5 sessions, calculate metrics:

| Session | Duration | TDE | Bugs |
|---------|----------|-----|------|
| 1 | 90 min | 70 min | 3 |
| 2 | 60 min | 45 min | 1 |
| 3 | 90 min | 55 min | 4 |
| 4 | 60 min | 50 min | 2 |
| 5 | 90 min | 75 min | 2 |

**Model Solution:**
```
SBTM METRICS CALCULATION

Total Sessions: 5
Total Time: 90+60+90+60+90 = 390 min
Total TDE: 70+45+55+50+75 = 295 min
Total Bugs: 3+1+4+2+2 = 12 bugs

Metrics:
├── Average Session: 390/5 = 78 min
├── Average TDE: 295/5 = 59 min
├── Test Focus: 295/390 = 76%
├── Bug Yield: 12/5 = 2.4 bugs/session
└── Bug Rate: 12/295 = 1 bug per 24.6 min TDE

Observations:
├── Session 3 had lowest TDE% (61%) but most bugs
├── Session 1 had highest TDE% (78%) and 3 bugs
└── Overall 76% test focus is good (target: 70%+)
```

---

## Deep Dive

### How SBTM Makes Testing Visible

```
Without SBTM:
"I tested the app for a while and found some bugs"

With SBTM:
"I completed 5 sessions (6.5 hours) covering:
- Login: 2 sessions, deep coverage, 3 bugs found
- Search: 2 sessions, medium coverage, 5 bugs found  
- Checkout: 1 session, light coverage, 4 bugs found
76% time was active testing, 12 bugs total"
```

### Mental Model: Timesheet for Testing

Think of SBTM like a **detailed timesheet**:
- You're accounting for how time was spent
- Breaking down productive vs. overhead time
- Creating a paper trail of what was tested
- Enabling management to see testing effort

### The Debrief Meeting

```
Debrief Structure (15-20 min):
├── Charter reviewed (what was planned)
├── Coverage discussed (what was tested)
├── Findings shared (bugs, questions)
├── Blockers identified (what prevented testing)
├── Next steps agreed (follow-up charters)
└── Feedback given (coaching if needed)
```

### Session Sheet Components

| Component | Purpose | Content |
|-----------|---------|---------|
| **Header** | Identification | Tester, date, charter, environment |
| **Time breakdown** | Accountability | TDE, BIR, SS, NTO |
| **Coverage** | Progress tracking | Areas and depth |
| **Bugs** | Deliverables | Issues found |
| **Notes** | Knowledge capture | Questions, observations |
| **Follow-up** | Continuity | Next charters |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Time tracking | Log start/end, interruptions | Throughout session | Accurate accounting |
| Area marking | Note coverage depth | As you test | Gaps |
| Bug tagging | Categorize bugs found | When filing | Patterns |
| Question logging | Write down questions | As they arise | Follow-up needs |
| Screenshot timing | Note time of captures | Evidence | Reproduction timing |
| Interruption log | Note what interrupted | When it happens | NTO accuracy |
| Coverage heatmap | Visualize tested areas | End of session | Overall coverage |
| Metric calculation | Compute at session end | Debrief prep | Performance insight |

---

## Bug Triage for SBTM

### Bugs During Sessions

**Quick Bug Capture (during session):**
```
Bug: [One-line description]
Severity: [H/M/L]
Time spent: [X min]
Filed as: [Bug ID]
```

**Full documentation comes from session notes, not interrupting flow.**

### Bug Investigation vs. Testing Time

```
Balance BIR:
├── Quick bug (<5 min): Note and continue
├── Complex bug (>10 min): Note details, investigate later
├── Critical bug: Stop session, escalate immediately
└── Target: BIR < 25% of session time
```

---

## Professional Habits

### Documentation Habit
- **Do:** Fill session sheet during session, not after
- **Do:** Be honest about NTO time
- **Do:** Keep session sheets in consistent format
- **Warning:** Don't inflate TDE numbers

### Communication Habit
- **Do:** Schedule debriefs (don't skip them)
- **Do:** Share session sheets with team
- **Do:** Report blockers from sessions promptly

### Time Management Habit
- **Do:** Honor the time box
- **Do:** Minimize interruptions during sessions
- **Warning:** Don't extend sessions without noting it

### Warning Signs
- TDE consistently < 50% → Too many interruptions
- Never completing charters → Sessions too short or scope too large
- No bugs found ever → May not be testing effectively
- Sessions never debriefed → Losing accountability benefit

---

## Modern Practice

### SBTM Tools

| Tool | How Used |
|------|----------|
| Excel/Sheets | Session sheet templates |
| TestRail | Session tracking |
| Notion/Confluence | Session documentation |
| Rapid Reporter | Real-time session notes |
| Slack | Debrief summaries |

### SBTM Metrics Dashboard

Track over time:
- Sessions per sprint
- Total testing hours
- Bug yield trends
- Coverage progression
- Test focus percentage

### SBTM in Agile Teams

```
Sprint SBTM Integration:
├── Sprint Planning: Identify charter needs
├── Daily: Execute 1-2 sessions
├── Daily Standup: Report session progress
├── Sprint Review: Present session metrics
└── Retrospective: Improve SBTM process
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│                    SBTM QUICK REFERENCE                     │
├─────────────────────────────────────────────────────────────┤
│  SESSION COMPONENTS:                                        │
│  • Charter (mission)                                        │
│  • Time box (60-120 min)                                    │
│  • Single tester (uninterrupted)                            │
│  • Session sheet (documentation)                            │
│                                                             │
│  TIME CATEGORIES:                                           │
│  TDE = Test Design & Execution (actual testing)             │
│  BIR = Bug Investigation & Reporting                        │
│  SS = Session Setup                                         │
│  NTO = Non-Test Opportunity (interruptions)                 │
│                                                             │
│  KEY METRICS:                                               │
│  • Test Focus = TDE / Total Time (target: 70%+)             │
│  • Bug Yield = Bugs / Session                               │
│  • Charter Completion = Areas covered / Planned             │
│                                                             │
│  SESSION SHEET MUST INCLUDE:                                │
│  □ Charter and tester info                                  │
│  □ Time breakdown (TDE/BIR/SS/NTO)                          │
│  □ Areas covered (with depth)                               │
│  □ Bugs found (with severity)                               │
│  □ Questions and observations                               │
│  □ Follow-up charters                                       │
│                                                             │
│  DEBRIEF:                                                   │
│  • Review with lead (15-20 min)                             │
│  • Share findings and blockers                              │
│  • Plan next sessions                                       │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Explain SBTM and its benefits
- [ ] Categorize session time into TDE, BIR, SS, NTO
- [ ] Create a complete session sheet
- [ ] Calculate SBTM metrics
- [ ] Prepare for and conduct a session debrief
- [ ] Use SBTM to track coverage and progress

---

## Mini-Project: Full SBTM Session (50 minutes)

### Scenario
Execute a complete SBTM session with proper documentation.

### Assignment

**Part 1: Planning (5 minutes)**
- Write charter for exploring any web application
- Prepare session sheet template
- Set 30-minute timer

**Part 2: Execution (30 minutes)**
- Execute session per charter
- Track time categories
- Document findings in real-time

**Part 3: Documentation (10 minutes)**
- Complete session sheet
- Calculate metrics
- Write debrief summary

**Part 4: Reflection (5 minutes)**
- Evaluate session effectiveness
- Identify what you'd do differently

### Session Sheet Template

```
SESSION SHEET

Charter: 
Tester:
Date:
Duration: 30 min

TIME BREAKDOWN:
├── TDE: ___ min
├── BIR: ___ min
├── SS: ___ min
└── NTO: ___ min

AREAS COVERED:
├── [area]: [depth]

BUGS FOUND:
├── BUG-001: [title] - [severity]

QUESTIONS:
├── 

OBSERVATIONS:
├── 

FOLLOW-UP CHARTERS:
├── 

METRICS:
├── Test Focus: TDE/30 = ___%
└── Bug Yield: ___ bugs
```

### Evaluation Criteria
- [ ] Charter is complete and focused
- [ ] Time breakdown adds to total
- [ ] Coverage areas documented with depth
- [ ] Bugs properly captured
- [ ] Metrics calculated correctly
- [ ] Debrief summary is actionable

---

## Next Lesson Preview

In **Lesson 39: Heuristics: Guiding Your Exploration**, you'll learn powerful testing heuristics — mental shortcuts that help you know what to test and where bugs hide.
