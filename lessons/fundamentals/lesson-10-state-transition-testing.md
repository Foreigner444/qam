# Lesson 10: State Transition Testing: Workflow Validation

## Module F2: Test Case Design | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Identify states, events, and transitions in a system
- Create state transition diagrams and tables
- Design test cases for state coverage and transition coverage
- Test both valid and invalid state transitions

---

## Pattern: State Transition Framework

```
State Transition Components:
├── STATES: Conditions the system can be in
│   └── "Logged Out", "Logged In", "Locked"
│
├── EVENTS: Actions that cause state changes
│   └── "Enter credentials", "Click logout", "3 failed attempts"
│
├── TRANSITIONS: Movement from one state to another
│   └── "Logged Out" --[valid login]--> "Logged In"
│
├── GUARDS: Conditions that must be true for transition
│   └── "Password correct" enables transition
│
└── ACTIONS: Operations performed during transition
    └── "Create session", "Log event"
```

---

## Core Concepts

### What is State Transition Testing?

Systems with distinct states that change based on events are best tested using state transition analysis.

```
State-Based System Examples:
├── User account: Active → Suspended → Closed
├── Order: Pending → Processing → Shipped → Delivered
├── Login: Logged Out → Logged In → Locked
├── Document: Draft → Review → Published → Archived
└── ATM: Idle → Card Inserted → PIN Entry → Transaction
```

### State Transition Diagram

Visual representation of states and transitions:

```
Login State Diagram:

         ┌─────────────────────────────────────────┐
         │                                         │
         ▼                                         │
    ┌─────────┐  valid login   ┌──────────┐       │
    │ Logged  │ ─────────────► │ Logged   │       │
    │   Out   │                │   In     │       │
    └─────────┘                └──────────┘       │
         ▲                          │             │
         │                          │ logout      │
         │      invalid login       │             │
         │      (attempts < 3)      │             │
         └──────────────────────────┘             │
         │                                        │
         │ 3 failed attempts                      │
         ▼                                        │
    ┌─────────┐                                   │
    │ Locked  │ ────────── admin unlock ──────────┘
    └─────────┘
```

### State Transition Table

Tabular representation (easier for test case generation):

```
┌──────────────┬────────────────┬─────────────┬────────────┐
│ Current State│ Event          │ Next State  │ Action     │
├──────────────┼────────────────┼─────────────┼────────────┤
│ Logged Out   │ Valid login    │ Logged In   │ Create     │
│              │                │             │ session    │
├──────────────┼────────────────┼─────────────┼────────────┤
│ Logged Out   │ Invalid login  │ Logged Out  │ Increment  │
│              │ (attempts < 3) │             │ counter    │
├──────────────┼────────────────┼─────────────┼────────────┤
│ Logged Out   │ Invalid login  │ Locked      │ Lock       │
│              │ (attempts = 3) │             │ account    │
├──────────────┼────────────────┼─────────────┼────────────┤
│ Logged In    │ Logout         │ Logged Out  │ Destroy    │
│              │                │             │ session    │
├──────────────┼────────────────┼─────────────┼────────────┤
│ Locked       │ Admin unlock   │ Logged Out  │ Reset      │
│              │                │             │ counter    │
└──────────────┴────────────────┴─────────────┴────────────┘
```

### Coverage Levels

| Coverage Type | What It Tests | Test Cases Needed |
|---------------|---------------|-------------------|
| **State Coverage** | Every state is visited at least once | Minimum |
| **Transition Coverage** | Every transition is executed at least once | Medium |
| **Transition Pair Coverage** | Every pair of consecutive transitions | More |
| **All Paths Coverage** | Every possible path through states | Maximum (often infeasible) |

---

## Analytical Thinking Framework

### Building a State Model

```
State Model Construction:
├── 1. IDENTIFY all possible states
│   └── What conditions can the system be in?
│
├── 2. IDENTIFY all events
│   └── What actions cause state changes?
│
├── 3. MAP transitions
│   └── For each state: which events cause which transitions?
│
├── 4. IDENTIFY guards (optional)
│   └── What conditions must be true for transition?
│
├── 5. IDENTIFY invalid transitions
│   └── What events are NOT valid in each state?
│
└── 6. VALIDATE with oracle
    └── Does model match requirements/specification?
```

### Oracle Integration

| State Aspect | Oracle Source |
|--------------|---------------|
| Valid states | Specification defines allowed states |
| Valid transitions | Workflow requirements |
| Invalid transitions | User Expectation (should be prevented) |
| Transition actions | Specification defines side effects |

### Testing Invalid Transitions

Critical for robust systems: What happens when events occur in wrong states?

```
Invalid Transition Testing:
├── Logged In + Valid Login → Should be prevented or no-op
├── Logged Out + Logout → Should be prevented or no-op
├── Locked + Valid Login → Should be prevented (still locked)
└── Every state + Every invalid event
```

---

## Micro-Execution Drills

### Drill 1: Identify States (2 minutes)

List all states for an e-commerce order:

**Model Solution:**
```
Order States:
├── Cart (items added, not checked out)
├── Pending Payment (checkout initiated)
├── Payment Failed (payment declined)
├── Paid (payment successful)
├── Processing (order being prepared)
├── Shipped (in transit)
├── Delivered (received by customer)
├── Returned (customer returned)
├── Cancelled (order cancelled)
└── Refunded (money returned)
```

### Drill 2: Build Transition Table (4 minutes)

Create a transition table for a simple document workflow:
- States: Draft, Under Review, Published
- Events: Submit for review, Approve, Reject, Unpublish

**Model Solution:**
```
┌───────────────┬───────────────────┬─────────────┬────────────────┐
│ Current State │ Event             │ Next State  │ Action         │
├───────────────┼───────────────────┼─────────────┼────────────────┤
│ Draft         │ Submit for review │ Under Review│ Notify reviewer│
├───────────────┼───────────────────┼─────────────┼────────────────┤
│ Under Review  │ Approve           │ Published   │ Make visible   │
├───────────────┼───────────────────┼─────────────┼────────────────┤
│ Under Review  │ Reject            │ Draft       │ Add comments   │
├───────────────┼───────────────────┼─────────────┼────────────────┤
│ Published     │ Unpublish         │ Draft       │ Hide content   │
└───────────────┴───────────────────┴─────────────┴────────────────┘

Invalid Transitions:
├── Draft + Approve → Invalid (not under review)
├── Draft + Reject → Invalid (not under review)
├── Published + Submit for review → Invalid (already published)
└── Published + Approve → Invalid (already published)
```

### Drill 3: Design Test Cases for Transition Coverage (4 minutes)

Design test cases to achieve 100% transition coverage for the document workflow:

**Model Solution:**
```
Transitions to cover:
├── T1: Draft → Under Review (Submit for review)
├── T2: Under Review → Published (Approve)
├── T3: Under Review → Draft (Reject)
├── T4: Published → Draft (Unpublish)

Test Cases:
TC-STATE-001: Happy Path Publication
├── Steps: Draft → Submit → Under Review → Approve → Published
├── Covers: T1, T2

TC-STATE-002: Rejection Path
├── Steps: Draft → Submit → Under Review → Reject → Draft
├── Covers: T1 (already covered), T3

TC-STATE-003: Unpublish Path
├── Precondition: Document is Published (from TC-001)
├── Steps: Published → Unpublish → Draft
├── Covers: T4

Total: 3 test cases cover all 4 transitions
```

### Drill 4: Invalid Transition Test Cases (3 minutes)

Write test cases for invalid transitions in the document workflow:

**Model Solution:**
```
TC-STATE-INV-001: Approve from Draft
├── Precondition: Document is in Draft state
├── Action: Attempt to Approve
├── Expected: Error "Cannot approve - not under review"
├── Next State: Remains Draft

TC-STATE-INV-002: Submit from Published
├── Precondition: Document is Published
├── Action: Attempt to Submit for review
├── Expected: Error "Already published"
├── Next State: Remains Published

TC-STATE-INV-003: Reject from Draft
├── Precondition: Document is in Draft state
├── Action: Attempt to Reject
├── Expected: Error "Cannot reject - not under review"
├── Next State: Remains Draft
```

---

## Deep Dive: State Testing Strategies

### 0-Switch vs. 1-Switch Coverage

```
0-Switch Coverage:
├── Test each transition once
├── Minimum coverage
└── May miss sequence-dependent bugs

1-Switch Coverage:
├── Test each pair of consecutive transitions
├── "If I do transition A, then transition B..."
├── Catches more interaction bugs
└── More test cases required

Example (Login):
0-Switch: Test "valid login" transition once
1-Switch: Test "invalid login" → "valid login" sequence
          Test "valid login" → "logout" sequence
```

### State Table for Complex Testing

```
Full State × Event Matrix:
┌────────────┬───────────┬───────────┬───────────┐
│            │ Valid     │ Invalid   │ Logout    │
│ State      │ Login     │ Login     │           │
├────────────┼───────────┼───────────┼───────────┤
│ Logged Out │ → LoggedIn│ → LoggedOut│ N/A      │
├────────────┼───────────┼───────────┼───────────┤
│ Logged In  │ N/A       │ N/A       │ → LoggedOut│
├────────────┼───────────┼───────────┼───────────┤
│ Locked     │ → Locked  │ → Locked  │ N/A       │
│            │ (denied)  │ (denied)  │           │
└────────────┴───────────┴───────────┴───────────┘

N/A = Event not applicable in that state (should be tested!)
```

### Mental Model: State as Memory

```
The system "remembers" its state:
├── Current state determines valid next actions
├── History of transitions may matter (counter example)
├── State changes are not always reversible
└── Some states are "terminal" (no exit)
```

### When State Testing is Critical

```
Critical State Scenarios:
├── Financial transactions (account states)
├── Security (authentication states)
├── Workflow systems (approval states)
├── E-commerce (order states)
├── User management (account lifecycle)
└── Subscription systems (active, trial, expired)
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Diagram drawing | Create visual state diagram | Beginning of analysis | Missing states, impossible transitions |
| Table construction | Build state × event matrix | Test design | Invalid transitions to test |
| Path analysis | Trace through transitions | Coverage planning | Unreachable states |
| State reset | Return to known state | Between tests | Clean test isolation |
| Database inspection | Check state stored correctly | Debugging | State not persisting |

---

## Bug Triage: State Transition Bugs

### Common State Bugs

| Bug Type | Symptom | Likely Cause |
|----------|---------|--------------|
| Invalid transition allowed | Action works when it shouldn't | Missing guard check |
| Valid transition blocked | Action fails when it should work | Wrong guard condition |
| Wrong state after transition | State not as expected | Wrong next state |
| Missing action | Transition happens but side effect missing | Action not implemented |
| State not persisted | State lost after refresh | Storage bug |

### State Bug Report Template

```
Title: [Feature] allows invalid transition from [State] via [Event]

State Tested: [Current state before event]
Event Triggered: [Action/event applied]
Expected Next State: [Should remain or specific state]
Expected Behavior: [Error message or prevention]

Actual Next State: [What state system moved to]
Actual Behavior: [What actually happened]

State Transition Table Row:
├── Current: [State]
├── Event: [Event]
├── Expected Next: [State] or INVALID
├── Actual Next: [State]

Oracle: [Specification/workflow doc reference]
Impact: [What goes wrong because of this bug]
```

---

## Professional Habits

### Documentation
- Create state diagrams for complex workflows
- Maintain state transition tables in test documentation
- Document discovered "hidden" states

### Communication
- Use state diagrams in Three Amigos sessions
- Clarify state transitions with developers
- Report state bugs with clear transition context

### Time Management
- Prioritize transition coverage over path coverage
- Focus invalid transition testing on security-critical states
- Automate repetitive state navigation for test setup

### Warning: State Explosion
Complex systems can have many states. Focus on:
- Business-critical state paths
- Security-related transitions
- Error and recovery states

---

## Modern Practice: State in CI/CD

```
State Testing in Automation:
├── STATE SETUP:
│   └── Use fixtures or APIs to set initial state
│
├── STATE VERIFICATION:
│   └── Assert state after each transition
│
├── STATE CLEANUP:
│   └── Reset to known state after test
│
└── STATE MOCKING:
    └── Mock state for isolated testing

Example (Cypress):
describe('Order State Transitions', () => {
  beforeEach(() => {
    cy.createOrder({ state: 'pending' });
  });

  it('transitions from pending to processing on payment', () => {
    cy.get('[data-state]').should('contain', 'pending');
    cy.processPayment();
    cy.get('[data-state]').should('contain', 'processing');
  });
});
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  STATE TRANSITION TESTING QUICK REFERENCE                   │
├─────────────────────────────────────────────────────────────┤
│  COMPONENTS                                                 │
│  • State: Condition system can be in                        │
│  • Event: Action that causes change                         │
│  • Transition: Movement between states                      │
│  • Guard: Condition for transition to occur                 │
├─────────────────────────────────────────────────────────────┤
│  COVERAGE LEVELS                                            │
│  • State: Every state visited                               │
│  • Transition: Every transition executed                    │
│  • Transition Pair: Every consecutive pair                  │
├─────────────────────────────────────────────────────────────┤
│  CONSTRUCTION STEPS                                         │
│  1. Identify all states                                     │
│  2. Identify all events                                     │
│  3. Map transitions (state × event → new state)             │
│  4. Identify invalid transitions                            │
│  5. Create test cases for coverage                          │
├─────────────────────────────────────────────────────────────┤
│  DON'T FORGET                                               │
│  • Test INVALID transitions (should be prevented)           │
│  • Test state persistence (survives refresh)                │
│  • Test from every state, not just happy path               │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can identify states, events, and transitions in a system
- [ ] You can create a state transition diagram
- [ ] You can create a state transition table
- [ ] You can design test cases for transition coverage
- [ ] You can identify and test invalid transitions
- [ ] You understand different coverage levels

---

## Mini-Project: State Transition Analysis

**Scenario:** Design state testing for a subscription service:

States: Free Trial, Active, Past Due, Suspended, Cancelled

Events: Sign up, Payment success, Payment failure, Cancel, Reactivate, Trial expires

**Task:**
1. Draw a state transition diagram
2. Create a state transition table
3. Identify all valid transitions
4. Identify all invalid transitions
5. Design test cases for 100% transition coverage
6. Write 3 invalid transition test cases

**Deliverable:** State model document with test cases

**Time:** 35 minutes

---

## Module F2 Complete!

**Congratulations!** You've completed Module F2: Test Case Design.

**What you learned:**
- Test case anatomy and components
- Equivalence partitioning
- Boundary value analysis
- Decision tables for complex logic
- State transition testing

**Next:** Module F3: Test Oracles

---

## Next Lesson Preview

**Lesson 11: What is a Test Oracle? The "Is This a Bug?" Question**

You'll learn the critical skill of knowing when something is a bug:
- What test oracles are and why they matter
- The oracle problem in testing
- Types of oracles and when to use them
- How to document oracle reasoning

---

*Module F2: Test Case Design | Lesson 10 of 5 | Foundations Level*
