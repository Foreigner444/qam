# Lesson 39: Heuristics: Guiding Your Exploration

## Module 4: Exploratory Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Define testing heuristics and their role in exploration
- Apply common testing heuristics systematically
- Use heuristics to generate test ideas quickly
- Know when heuristics apply and when they don't
- Create your own heuristics from testing experience

---

## Pattern: The Heuristics Framework

```
Testing Heuristics Pattern:
├── DEFINITION
│   └── A mental shortcut or rule of thumb for testing
├── PURPOSE
│   ├── Generate test ideas quickly
│   ├── Remember what to test
│   └── Guide exploration systematically
├── APPLICATION
│   ├── Use as checklist/reminder
│   ├── Adapt to context
│   └── Combine multiple heuristics
└── LIMITATION
    ├── Fallible (not always right)
    ├── Context-dependent
    └── Requires judgment
```

---

## Core Concepts

### What is a Heuristic?

A heuristic is a **fallible method for finding bugs** — a mental shortcut that helps you know what to test. It's not a guarantee, but a useful guide.

> **Key Insight:** Heuristics are "usually right" guides, not "always right" rules. They help you test smarter, not replace thinking.

### Famous Testing Heuristics

**SFDPOT (San Francisco Depot)** - James Bach:
```
SFDPOT Mnemonic:
├── Structure: What the product IS
├── Function: What the product DOES
├── Data: What the product PROCESSES
├── Platform: What the product DEPENDS ON
├── Operations: How the product is USED
└── Time: How the product CHANGES OVER TIME
```

**FEW HICCUPS** - James Lyndsay:
```
FEW HICCUPS for Variable States:
├── Few: Small numbers (0, 1, 2)
├── Empty/None: Null, empty, missing
├── Whitespace: Spaces, tabs, returns
├── Huge: Very large values
├── Invalid: Wrong type/format
├── Combinations: Multiple inputs together
├── Contentious: Controversial values
├── Unclean: Malformed, corrupt
├── Proportional: Scaling issues
└── Stress: Under load/pressure
```

**CRUD** (already learned):
```
CRUD Heuristic:
├── Create: Add new things
├── Read: View things
├── Update: Change things
└── Delete: Remove things
```

---

## Analytical Thinking Framework

### Heuristic as Oracle

Heuristics can serve as test oracles:

| Heuristic | Oracle Question |
|-----------|-----------------|
| Consistency | "Does it behave the same way each time?" |
| User expectation | "Would a user expect this?" |
| Comparable product | "How do other apps do this?" |
| Error recovery | "Can users recover from mistakes?" |

### Choosing Heuristics

```
Heuristic Selection by Context:
├── Testing a FORM → FEW HICCUPS (input variations)
├── Testing a WORKFLOW → CRUD (data lifecycle)
├── Testing NEW FEATURE → SFDPOT (comprehensive view)
├── Testing INTEGRATION → Platform considerations
├── Testing under PRESSURE → Time and stress heuristics
└── Testing for USABILITY → User expectation heuristics
```

### Combining Heuristics

Heuristics are most powerful when combined:
```
Example: Testing Search Feature
├── CRUD: Search creates results, reads them
├── FEW HICCUPS: Empty search, huge queries, special chars
├── Time: Search during high load
├── Platform: Search on mobile vs desktop
└── User Expectation: Results should be relevant
```

---

## Micro-Execution Drills

### Drill 1: Apply SFDPOT (4 minutes)

Apply SFDPOT to a music streaming app:

**Model Solution:**
```
SFDPOT - Music Streaming App

STRUCTURE (What it IS):
├── Library of songs, albums, playlists
├── User profiles and preferences
├── Search and browse interface
└── Player controls

FUNCTION (What it DOES):
├── Plays audio files
├── Searches catalog
├── Creates playlists
├── Recommends music
└── Downloads for offline

DATA (What it PROCESSES):
├── Audio files (various formats)
├── User listening history
├── Playlist data
├── Album artwork
└── Lyrics and metadata

PLATFORM (What it DEPENDS ON):
├── Internet connectivity
├── Mobile OS (iOS/Android)
├── Audio hardware
├── CDN for streaming
└── Payment processors

OPERATIONS (How it's USED):
├── Background listening while doing other things
├── Creating and sharing playlists
├── Discovering new music
├── Offline mode on commute
└── Multi-device sync

TIME (How it CHANGES):
├── New releases added
├── Licensing changes (songs removed)
├── User preference evolution
├── Subscription status changes
└── Cache expiration
```

---

### Drill 2: Apply FEW HICCUPS (4 minutes)

Apply FEW HICCUPS to a "Username" field:

**Model Solution:**
```
FEW HICCUPS - Username Field

FEW (Small numbers):
├── Username: "" (empty)
├── Username: "a" (single char)
└── Username: "ab" (minimum if 3 required)

EMPTY/NONE:
├── Leave blank and submit
├── Just whitespace: "   "
└── Clear after entering

WHITESPACE:
├── Leading spaces: " john"
├── Trailing spaces: "john "
├── Spaces in middle: "john doe"
└── Tabs: "john\tdoe"

HUGE:
├── Very long: 1000+ characters
├── At max limit: if max is 50, try 50
└── Just over max: 51 if max is 50

INVALID:
├── Numbers only: "12345"
├── Special chars: "john@#$!"
├── Unicode: "用户名"
├── Emoji: "john🎉"
└── HTML/Scripts: "<script>alert(1)</script>"

COMBINATIONS:
├── Spaces + special chars + numbers
├── Very long with unicode
└── Empty with whitespace only

CONTENTIOUS:
├── Reserved words: "admin", "null", "undefined"
├── Profanity (if filtered)
└── Similar to existing: "john" vs "j0hn"

UNCLEAN:
├── Null bytes: "john\0doe"
├── Control characters
└── Broken UTF-8

PROPORTIONAL:
├── Exactly at limits
└── Display/storage differences

STRESS:
├── Rapid repeated submission
└── Submit while loading
```

---

### Drill 3: Heuristic for Bug Finding (3 minutes)

You found a bug: "App crashes when entering negative numbers in quantity field"

**What heuristic revealed this? What other tests does that heuristic suggest?**

**Model Solution:**
```
Heuristic Used: FEW HICCUPS - "Invalid" inputs

The heuristic suggests testing values that are:
├── Wrong type (negative number is invalid for quantity)
├── Out of expected range
└── Not what the system was designed for

Follow-up tests from same heuristic:
├── Zero quantity (boundary)
├── Decimal quantity: 2.5
├── Very large quantity: 9999999
├── Non-numeric: "abc"
├── Mixed: "5abc"
├── Negative zero: -0
├── Leading zeros: 007
└── Scientific notation: 1e5

Additional heuristics to apply:
├── Boundary: What are min/max values?
├── Consistency: Do all quantity fields handle negatives same way?
├── Error handling: What error message should appear?
└── User expectation: Should there even be a way to enter negatives?
```

---

### Drill 4: Create Custom Heuristic (4 minutes)

Based on your testing experience, create a heuristic for "Session Management":

**Model Solution:**
```
CUSTOM HEURISTIC: SESSION - Session Testing

S - Start: How does session begin?
├── Login creates session?
├── Anonymous session?
├── "Remember me" option?
└── Multi-factor auth required?

E - Expiration: How/when does session end?
├── Timeout after inactivity?
├── Fixed lifetime?
├── Logout clears session?
└── Browser close ends session?

S - Storage: Where is session stored?
├── Cookie-based?
├── Server-side?
├── Token (JWT)?
└── Secure (HTTPS only)?

S - Sharing: Session across contexts?
├── Multiple tabs?
├── Multiple browsers?
├── Multiple devices?
└── Incognito windows?

I - Identity: Session and user identity
├── Session hijacking protection?
├── Session fixation protection?
├── Identity switch handling?
└── Elevation of privilege?

O - Operations: What can happen during session?
├── Session extend on activity?
├── Forced logout capability?
├── Session info accessible to user?
└── Concurrent session limits?

N - Notification: Session status communication
├── Warning before expiry?
├── Expired session message?
├── Auto-logout notification?
└── Data loss prevention?
```

---

## Deep Dive

### How Heuristics Work

```
Heuristic Application Flow:
[Situation] → [Recall relevant heuristic] → [Generate test ideas]
                                                    │
                                           [Execute tests]
                                                    │
                                    ┌───────────────┴───────────────┐
                                    ↓                               ↓
                              [Bug found]                     [No bug]
                                    │                               │
                          [Heuristic worked]              [Move to next]
```

### Mental Model: Checklist for the Mind

Think of heuristics like a **pilot's checklist**:
- Pilots use checklists because they can't remember everything
- Testers use heuristics because there's always more to test
- Neither replaces thinking — they prompt it
- Customize for your context

### When Heuristics Fail

| Situation | Why Heuristic May Fail |
|-----------|----------------------|
| Unique domain | Standard heuristics don't cover it |
| New technology | Historical patterns don't apply |
| Over-application | Testing everything, missing priorities |
| Rigid use | Not adapting to context |

### Building Your Own Heuristics

```
Creating Personal Heuristics:
├── Document bugs you've found
├── Look for patterns (what tests found them?)
├── Create memorable mnemonics
├── Test and refine the heuristic
└── Share with team for feedback
```

---

## Investigation Toolkit

| Heuristic | Best For | Key Questions |
|-----------|----------|---------------|
| SFDPOT | Comprehensive exploration | Structure, Function, Data, Platform, Operations, Time |
| FEW HICCUPS | Input testing | Edge cases for any input field |
| CRUD | Data entities | Create, Read, Update, Delete coverage |
| Boundaries | Numeric fields | Min, max, at, just below, just above |
| Consistency | Multi-area features | Same behavior everywhere? |
| Error Handling | Negative testing | What happens when things go wrong? |
| Performance | Load testing | How does it behave under stress? |
| Security | Vulnerability finding | What could an attacker do? |

---

## Bug Triage for Heuristic-Found Bugs

### Documenting Heuristic Application

When filing bugs found via heuristics:
```
Bug Found via Heuristic:
├── Bug: [Description]
├── Heuristic Used: FEW HICCUPS - Invalid input
├── Test: Entered negative value (-5) in quantity
├── Oracle: User Expectation (quantities should be positive)
└── Suggests: Test all numeric fields for negative handling
```

### Heuristic-Based Risk Assessment

```
If heuristic reveals bug, check:
├── Is this pattern elsewhere in the app?
├── What other heuristics apply to this area?
├── Should this become a standard test case?
└── What regression tests are needed?
```

---

## Professional Habits

### Documentation Habit
- **Do:** Note which heuristics you applied
- **Do:** Document new heuristics that work for you
- **Do:** Share effective heuristics with team
- **Warning:** Don't just use heuristics mechanically

### Communication Habit
- **Do:** Explain heuristic-based findings
- **Do:** Teach heuristics to junior testers
- **Do:** Reference heuristics in test plans

### Time Management Habit
- **Do:** Choose relevant heuristics for context
- **Do:** Apply heuristics systematically
- **Warning:** Don't try to apply every heuristic to everything

### Warning Signs
- Applying heuristics mechanically without thinking
- Using only one heuristic repeatedly
- Not adapting heuristics to context
- Missing obvious bugs despite heuristics

---

## Modern Practice

### Heuristic Cheat Sheets

Keep reference cards:
- SFDPOT card at desk
- FEW HICCUPS for input testing
- Domain-specific heuristics

### AI-Assisted Heuristic Application

Use AI to expand heuristics:
- "Apply SFDPOT to [feature]"
- "What FEW HICCUPS tests should I run for [field]?"
- "What testing heuristics apply to [scenario]?"

### Team Heuristic Library

Build team knowledge:
- Document heuristics that find bugs
- Create domain-specific heuristics
- Review and update regularly

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│            TESTING HEURISTICS QUICK REFERENCE               │
├─────────────────────────────────────────────────────────────┤
│  SFDPOT (Comprehensive):                                    │
│  Structure, Function, Data, Platform, Operations, Time      │
│                                                             │
│  FEW HICCUPS (Input Testing):                               │
│  Few, Empty, Whitespace, Huge, Invalid, Combinations,       │
│  Contentious, Unclean, Proportional, Stress                 │
│                                                             │
│  CRUD (Data Lifecycle):                                     │
│  Create, Read, Update, Delete                               │
│                                                             │
│  BOUNDARY:                                                  │
│  At min, below min, at max, above max, zero, negative       │
│                                                             │
│  CONSISTENCY:                                               │
│  Same input → same output everywhere?                       │
│                                                             │
│  USING HEURISTICS:                                          │
│  1. Choose heuristic relevant to context                    │
│  2. Generate test ideas systematically                      │
│  3. Execute tests, note results                             │
│  4. Adapt based on findings                                 │
│  5. Combine heuristics for coverage                         │
│                                                             │
│  REMEMBER:                                                  │
│  • Heuristics are fallible guides, not rules                │
│  • Adapt to your context                                    │
│  • Create your own from experience                          │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Define what a testing heuristic is
- [ ] Apply SFDPOT to a product or feature
- [ ] Apply FEW HICCUPS to an input field
- [ ] Choose appropriate heuristics for different contexts
- [ ] Combine multiple heuristics in exploration
- [ ] Create a custom heuristic from experience

---

## Mini-Project: Heuristic Exploration (30 minutes)

### Scenario
Apply multiple heuristics to explore a feature systematically.

### Target
Choose a complex feature (e.g., user profile, shopping cart, document editor).

### Assignment

**Part 1: Apply SFDPOT (10 minutes)**
Walk through all 6 aspects of SFDPOT for your chosen feature.

**Part 2: Apply FEW HICCUPS (10 minutes)**
For one input field in that feature, apply all FEW HICCUPS tests.

**Part 3: Custom Heuristic (10 minutes)**
Create a custom heuristic specific to the feature you tested.

### Template

```
HEURISTIC EXPLORATION

Feature: [Name]

SFDPOT ANALYSIS:
├── Structure: 
├── Function: 
├── Data: 
├── Platform: 
├── Operations: 
└── Time: 

FEW HICCUPS for [Field Name]:
├── Few: 
├── Empty: 
├── Whitespace: 
├── Huge: 
├── Invalid: 
├── Combinations: 
├── Contentious: 
├── Unclean: 
├── Proportional: 
└── Stress: 

CUSTOM HEURISTIC:
[Name]: [Mnemonic]
├── [Letter 1]: [Meaning]
├── [Letter 2]: [Meaning]
[etc.]
```

### Evaluation Criteria
- [ ] SFDPOT covers all six aspects with relevant ideas
- [ ] FEW HICCUPS generates specific test cases
- [ ] Custom heuristic is memorable and applicable
- [ ] Test ideas are realistic and testable
- [ ] Heuristics adapted to feature context

---

## Next Lesson Preview

In **Lesson 40: Exploratory Testing Notes & Reporting**, you'll learn how to capture and communicate exploratory testing findings effectively — turning exploration into actionable insights.
