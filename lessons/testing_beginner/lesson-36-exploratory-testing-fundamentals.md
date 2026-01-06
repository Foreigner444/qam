# Lesson 36: Exploratory Testing Fundamentals

## Module 4: Exploratory Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Define exploratory testing and distinguish it from scripted testing
- Understand the simultaneous learning, design, and execution approach
- Apply exploratory testing when it's most valuable
- Balance exploration with coverage goals
- Document findings during exploratory sessions

---

## Pattern: The Exploratory Testing Framework

```
Exploratory Testing Pattern:
├── MINDSET
│   ├── Curiosity-driven investigation
│   ├── Question everything
│   ├── Follow interesting paths
│   └── Learn while testing
├── APPROACH
│   ├── Simultaneous: Learning + Designing + Executing
│   ├── Adaptive: Adjust based on findings
│   ├── Investigative: Dig deeper into anomalies
│   └── Time-boxed: Focused sessions
├── TECHNIQUES
│   ├── Tours: Systematic exploration strategies
│   ├── Personas: Testing as different user types
│   ├── Scenarios: "What if" questions
│   └── Heuristics: Testing shortcuts/patterns
└── DOCUMENTATION
    ├── Note observations in real-time
    ├── Capture bugs immediately
    ├── Record questions for follow-up
    └── Summarize session learnings
```

---

## Core Concepts

### What is Exploratory Testing?

Exploratory testing is a **simultaneous** process of learning about the software, designing tests, and executing them — all at the same time.

> **Key Definition:** "Exploratory testing is simultaneous learning, test design, and test execution." — Cem Kaner

Unlike scripted testing where tests are pre-written, exploratory testing allows testers to **adapt and investigate** based on what they discover during the session.

### Exploratory vs. Scripted Testing

| Aspect | Exploratory Testing | Scripted Testing |
|--------|---------------------|------------------|
| **Design** | During execution | Before execution |
| **Flexibility** | High—adapt to findings | Low—follow script |
| **Documentation** | Notes during/after | Pre-written test cases |
| **Coverage** | Risk-based, discovery | Requirement-based |
| **Best for** | New features, unknowns | Regression, compliance |
| **Skill required** | Higher domain knowledge | Can be delegated |

### The Three Simultaneous Activities

```
Exploratory Testing Loop:
┌─────────────────────────────────────────────────┐
│                                                 │
│  LEARN ←───────── DESIGN ←───────── EXECUTE    │
│    │                 │                  │       │
│    │   "What does    │  "What should    │       │
│    │   this do?"     │   I test next?"  │       │
│    │                 │                  │       │
│    └─────────────────┴──────────────────┘       │
│                                                 │
│  Each informs and refines the others            │
└─────────────────────────────────────────────────┘

Learn: Understand behavior, discover features
Design: Decide what to test based on learning
Execute: Run tests, observe results
Repeat: Use results to learn more, design more tests
```

---

## Analytical Thinking Framework

### When to Use Exploratory Testing

```
Exploratory Testing is Best For:
├── NEW features (unknown behavior)
├── COMPLEX interactions (hard to script)
├── USER experience (subjective quality)
├── TIME-CONSTRAINED testing (quick feedback)
├── RISK discovery (find the unknowns)
├── AFTER scripted tests (find what scripts missed)
└── INVESTIGATING bugs (understanding root cause)

Scripted Testing is Better For:
├── REGRESSION (protecting known behavior)
├── COMPLIANCE (audit requirements)
├── AUTOMATION candidates (repeatable)
├── HANDOFF to others (clear instructions)
└── COVERAGE tracking (measurable progress)
```

### Oracle Application in Exploratory Testing

In exploratory testing, you often rely on multiple oracles:

| Oracle Type | Exploratory Application |
|-------------|------------------------|
| **User Expectation** | "Would a user expect this?" |
| **Consistency** | "Does this behave consistently?" |
| **Comparable** | "How do other apps handle this?" |
| **Heuristic** | "Does this follow good design principles?" |
| **Specification** | "Does this match requirements?" (if known) |

---

## Micro-Execution Drills

### Drill 1: Exploratory Mindset Shift (3 minutes)

You're testing a new "Share to Social Media" feature. 

**Scripted approach:** "Click Share, select Twitter, verify post created"

**Write 5 exploratory questions to investigate:**

**Model Solution:**
1. "What happens if I try to share without being logged into Twitter?"
2. "Can I share content that's too long for Twitter's character limit?"
3. "What if I share the same thing multiple times rapidly?"
4. "Does the preview match what actually posts?"
5. "What happens if I lose network connection mid-share?"
6. "Can I share private/restricted content?"
7. "What if the content contains special characters or emoji?"

---

### Drill 2: Learning While Testing (4 minutes)

You're exploring a photo editing app for the first time.

**Document what you would:**
- Learn (understand)
- Design (test ideas)
- Execute (actions)

**Model Solution:**
```
EXPLORE: Photo Editing App

LEARN (first 5 minutes):
├── What file formats are supported?
├── What editing tools are available?
├── How does undo/redo work?
├── How are edits saved? Auto-save?
└── What export options exist?

DESIGN (based on learning):
├── Test each editing tool with extreme values
├── Test undo after multiple edits
├── Test with very large/small images
├── Test export in each format
└── Test what happens with unsaved edits

EXECUTE (ongoing):
├── Import different file types
├── Apply filters, check quality
├── Edit, undo, redo, compare
├── Try to break auto-save
└── Export and verify quality
```

---

### Drill 3: Follow the Thread (4 minutes)

You found something odd: clicking "Delete" shows a confirmation, but clicking "Remove" doesn't.

**How would you explore this further?**

**Model Solution:**
```
INVESTIGATION PATH: Inconsistent Delete Confirmation

Observation: "Delete" has confirmation, "Remove" doesn't

Questions to Explore:
├── Are these supposed to be different?
├── Is "Remove" always without confirmation?
├── What's the actual difference in behavior?
├── Are there other similar inconsistencies?
└── Is this by design or a bug?

Exploration Steps:
1. Find all places with "Delete" → Note confirmation behavior
2. Find all places with "Remove" → Note confirmation behavior
3. Find all destructive actions → Check for consistency
4. Test different contexts (logged in, guest, admin)
5. Check if terminology is documented anywhere

Document Findings:
├── Delete with confirmation: [list locations]
├── Delete without confirmation: [list locations]
├── Remove with confirmation: [list locations]
├── Remove without confirmation: [list locations]
└── Conclusion: [Pattern or inconsistency?]

This is Exploratory Testing: One finding leads to deeper investigation
```

---

### Drill 4: Compare Exploratory Notes (4 minutes)

Two testers explored the same search feature. Compare their notes:

**Tester A:** "Searched for products. Found 10 results. Looks fine."

**Tester B:** "Searched 'laptop' - 47 results. Searched 'Laptop' - 47 results (good, case-insensitive). Searched 'lap' - 0 results? Expected partial match. Searched 'laptops' (plural) - 47 results. Searched with typo 'latpop' - 0 results, no suggestions. Q: Should there be typo tolerance?"

**Which is better and why?**

**Model Solution:**
**Tester B's notes are much better because:**

1. **Specific inputs documented:** Exact search terms recorded
2. **Variations tested:** Case, partial, plural, typo
3. **Results noted:** Specific counts, not just "found results"
4. **Surprises flagged:** Partial match expectation not met
5. **Questions raised:** Is typo tolerance expected?
6. **Thinking shown:** Oracle (user expectation) visible

**Tester A's notes are insufficient because:**
- No specific inputs
- No variations explored
- "Looks fine" is not useful—fine by what standard?
- No questions or deeper investigation

---

## Deep Dive

### How Exploratory Testing Works

```
Exploratory Session Flow:
[Start with Goal] → [Initial Exploration]
         │                    │
         │              [Notice something]
         │                    │
         │              [Follow up]
         │                    │
         │         [Bug? Question? Deeper test?]
         │                    │
         └────────[Continue or pivot]───────────→ [End session]
                                                        │
                                                [Document findings]
```

### Mental Model: Detective Investigation

Think of exploratory testing like a **detective investigating**:
- Start with leads (test ideas)
- Follow evidence (observations)
- Ask questions constantly
- Document everything
- Connect the dots
- Report findings

### The Exploration Balancing Act

```
Balance These Tensions:
├── DEPTH vs BREADTH
│   ├── Deep: Thoroughly test one area
│   └── Broad: Cover many areas lightly
├── FREEDOM vs FOCUS
│   ├── Free: Go where curiosity leads
│   └── Focused: Stay on assigned area
├── SPEED vs THOROUGHNESS
│   ├── Quick: Find obvious issues fast
│   └── Thorough: Find subtle issues
└── NOTES vs TESTING
    ├── Notes: Document everything
    └── Testing: Keep exploring
```

### Common Exploratory Testing Mistakes

| Mistake | Problem | Better Approach |
|---------|---------|-----------------|
| No notes | Can't remember findings | Note continuously |
| No structure | Random wandering | Use charters (next lesson) |
| Too shallow | Miss important issues | Follow interesting paths |
| Too deep | Miss other areas | Time-box investigations |
| No bugs filed | Findings lost | File bugs as you go |
| No questions | Assumptions unchallenged | Question everything |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Feature inventory | List all features first | Starting exploration | Coverage planning |
| Question brainstorm | Write 10 "what if" questions | Before exploring | Test ideas |
| Note taking | Real-time documentation | During exploration | Observations, bugs |
| Screenshot capture | Capture interesting states | When anomalies found | Evidence |
| Console monitoring | Keep DevTools open | Web apps | Errors, warnings |
| State tracking | Note application state | Complex features | State-related bugs |
| Comparison testing | Compare versions/competitors | UX exploration | Expectations |
| Persona adoption | Test as different user types | User-focused exploration | Usability issues |

---

## Bug Triage for Exploratory Testing

### Documenting Exploratory Findings

When you find something during exploration:

```
Quick Bug Capture Template:
├── What I was doing: [exploration context]
├── What I observed: [the anomaly]
├── What I expected: [based on oracle]
├── Evidence: [screenshot/video captured immediately]
├── Reproducible?: [tried X times, succeeded Y]
└── Questions: [things to clarify]
```

### Severity Assessment During Exploration

```
Quick Severity Check:
├── Critical: Data loss, security issue, crash
├── High: Feature broken, no workaround
├── Medium: Feature impaired, has workaround
├── Low: Minor issue, cosmetic, edge case
└── Question: Not sure if bug—needs clarification
```

---

## Professional Habits

### Documentation Habit
- **Do:** Take notes continuously (not after)
- **Do:** Capture screenshots of anything unusual
- **Do:** Record exact steps when you find a bug
- **Warning:** Don't rely on memory—document in real-time

### Communication Habit
- **Do:** Share interesting findings with team (even if not bugs)
- **Do:** Ask questions when you see something unclear
- **Do:** Summarize session learnings

### Time Management Habit
- **Do:** Time-box exploration sessions (30-90 minutes)
- **Do:** Set focus areas before starting
- **Warning:** Don't spend all day on one small area

### Warning Signs
- No bugs found in exploration → Might not be exploring deeply enough
- No questions raised → Assumptions not challenged
- Can't remember what you tested → Notes insufficient
- Session feels random → Need more structure (charters)

---

## Modern Practice

### Exploratory Testing in Agile

```
Sprint Exploratory Testing:
├── After feature development → Explore new code
├── Before sprint demo → Find surprises
├── Bug hunting sessions → Dedicated exploration time
├── Pair exploration → Two testers, two perspectives
└── Mob exploration → Whole team explores together
```

### AI-Assisted Exploratory Testing

Use AI to enhance exploration:
- "What edge cases should I test for this feature?"
- "Generate test ideas for a file upload feature"
- "What could go wrong with this user flow?"

### Exploratory Testing and Observability

Modern exploration includes checking:
- Console errors during exploration
- Network failures
- Error tracking dashboards
- Performance degradation

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│         EXPLORATORY TESTING QUICK REFERENCE                 │
├─────────────────────────────────────────────────────────────┤
│  DEFINITION:                                                │
│  Simultaneous learning, test design, and execution          │
│                                                             │
│  THE LOOP:                                                  │
│  LEARN (understand) → DESIGN (plan) → EXECUTE (test) →      │
│  → Repeat based on findings                                 │
│                                                             │
│  BEST FOR:                                                  │
│  • New features          • Complex interactions             │
│  • User experience       • Time-constrained testing         │
│  • Risk discovery        • Bug investigation                │
│                                                             │
│  MINDSET:                                                   │
│  • Be curious: "What happens if...?"                        │
│  • Follow threads: Investigate anomalies                    │
│  • Question everything: Challenge assumptions               │
│  • Document as you go: Notes are evidence                   │
│                                                             │
│  COMMON ORACLES:                                            │
│  • User Expectation: "Would a user expect this?"            │
│  • Consistency: "Is behavior consistent?"                   │
│  • Comparable: "How do others do it?"                       │
│                                                             │
│  SESSION STRUCTURE:                                         │
│  1. Set focus/goal                                          │
│  2. Time-box (30-90 min)                                    │
│  3. Explore and document                                    │
│  4. Summarize findings                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Define exploratory testing and its three simultaneous activities
- [ ] Distinguish when to use exploratory vs. scripted testing
- [ ] Generate exploratory questions for a new feature
- [ ] Document findings during an exploratory session
- [ ] Identify which oracles to use in exploration
- [ ] Balance depth and breadth in exploration

---

## Mini-Project: First Exploratory Session (35 minutes)

### Scenario
Conduct your first structured exploratory testing session.

### Target
Use any web application you're unfamiliar with (e.g., a demo e-commerce site, a new tool, a competitor's product).

### Assignment

**Part 1: Preparation (5 minutes)**
- Choose a target application
- Write 5 initial questions you want to answer
- Set up note-taking (document or tool)

**Part 2: Exploration (20 minutes)**
- Explore freely but document continuously
- Follow interesting paths
- Note at least:
  - 5 things you learned
  - 3 questions that arose
  - Any bugs or issues found

**Part 3: Summary (10 minutes)**
- Write a session summary
- List key findings
- Rate areas by risk (what needs more testing?)

### Template

```
EXPLORATORY SESSION NOTES

Target: [Application name]
Date: [Date]
Duration: [Time]

Initial Questions:
1. 
2. 
3. 
4. 
5. 

Things I Learned:
1. 
2. 
3. 
4. 
5. 

Questions That Arose:
1. 
2. 
3. 

Bugs/Issues Found:
1. [Description, severity, evidence]

Session Summary:
[Overall findings, risks identified, recommendations]
```

### Evaluation Criteria
- [ ] Explored multiple areas (not just one feature)
- [ ] Documentation is continuous and specific
- [ ] Learning is evident in notes
- [ ] Questions show curiosity and investigation
- [ ] Summary provides actionable insights

---

## Next Lesson Preview

In **Lesson 37: Test Charters: Focused Exploration**, you'll learn how to structure exploratory testing sessions with charters — giving exploration focus without losing flexibility.
