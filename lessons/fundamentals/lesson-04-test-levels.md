# Lesson 4: Test Levels: Component, System, Acceptance

## Module F1: Testing Basics | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Define the four formal test levels (Component, Integration, System, Acceptance)
- Map formal levels to the testing pyramid
- Identify which stakeholders own each level
- Understand acceptance criteria and sign-off processes

---

## Pattern: The Four Test Levels

```
Formal Test Levels (V-Model Perspective):
├── COMPONENT TESTING
│   ├── Owner: Developers
│   ├── Focus: Individual modules in isolation
│   └── Environment: Development
│
├── INTEGRATION TESTING
│   ├── Owner: Developers + QA
│   ├── Focus: Module interactions
│   └── Environment: Integration
│
├── SYSTEM TESTING
│   ├── Owner: QA Team
│   ├── Focus: Complete system against requirements
│   └── Environment: Staging/Test
│
└── ACCEPTANCE TESTING
    ├── Owner: Business + Users
    ├── Focus: Business requirements and user needs
    └── Environment: UAT/Production-like
```

---

## Core Concepts

### Level 1: Component Testing

**Also called:** Unit testing, module testing

```
Component Testing:
├── SCOPE: Single module, class, or function
├── ISOLATION: Mock external dependencies
├── GOAL: Verify component logic is correct
├── TIMING: During development
├── AUTOMATION: Highly automated
└── QA ROLE: Review coverage, suggest edge cases
```

**Example:** Testing a `PriceCalculator` class without connecting to the database

**Oracle used:** Specification oracle (function spec defines expected behavior)

### Level 2: Integration Testing

**Types:** Big-bang, top-down, bottom-up, sandwich

```
Integration Testing:
├── SCOPE: Multiple components working together
├── DEPENDENCIES: Real or simulated services
├── GOAL: Verify interfaces and data flow
├── TIMING: After component testing
├── AUTOMATION: Partially automated
└── QA ROLE: API testing, contract validation, data flow verification
```

**Integration Approaches:**

| Approach | Description | Risk |
|----------|-------------|------|
| Big Bang | Integrate all at once | Hard to isolate failures |
| Top-Down | Start from UI, mock lower layers | Requires stubs |
| Bottom-Up | Start from data layer, work up | Requires drivers |
| Sandwich | Both directions meet in middle | Complex to coordinate |

**Oracle used:** Contract oracle (API spec defines expected responses)

### Level 3: System Testing

**The QA primary domain**

```
System Testing:
├── SCOPE: Complete integrated system
├── ENVIRONMENT: Production-like test environment
├── GOAL: Verify system meets functional requirements
├── TIMING: After integration testing
├── INCLUDES:
│   ├── Functional testing
│   ├── Non-functional testing (performance, security)
│   ├── Regression testing
│   └── End-to-end testing
└── QA ROLE: Test planning, execution, defect reporting
```

**Example:** Testing the entire e-commerce application in staging environment

**Oracles used:** Specification, user expectation, consistency

### Level 4: Acceptance Testing

**Business validation and user sign-off**

```
Acceptance Testing:
├── SCOPE: Business requirements and user journeys
├── ENVIRONMENT: UAT or production-like
├── GOAL: Validate software meets business needs
├── TIMING: Before production release
├── TYPES:
│   ├── User Acceptance Testing (UAT)
│   ├── Business Acceptance Testing (BAT)
│   ├── Alpha Testing (internal users)
│   └── Beta Testing (external users)
└── OWNER: Business stakeholders, product owners, actual users
```

**Key difference:** System testing asks "Does it work?" Acceptance testing asks "Is this what we wanted?"

**Oracle used:** User expectation, business requirements, regulatory

---

## Analytical Thinking Framework

### Mapping Levels to Pyramid

```
┌─────────────────────────────────────────────────────────────┐
│  Level Mapping:                                             │
│                                                             │
│  Pyramid Level     │  Formal Level                         │
│  ─────────────────────────────────────────────────          │
│  Unit Tests        │  Component Testing                    │
│  Integration Tests │  Integration Testing                  │
│  E2E Tests         │  System Testing + Acceptance Testing  │
└─────────────────────────────────────────────────────────────┘
```

### Oracle Selection by Level

| Level | Primary Oracle | Secondary Oracle |
|-------|----------------|------------------|
| Component | Specification | Consistency |
| Integration | Contract | Specification |
| System | Specification | User Expectation |
| Acceptance | User Expectation | Regulatory |

### Entry and Exit Criteria

Each level has gates:

```
Component Testing:
├── Entry: Code complete, code review passed
├── Exit: X% code coverage, all unit tests pass
│
Integration Testing:
├── Entry: Component testing complete
├── Exit: All integration tests pass, contracts validated
│
System Testing:
├── Entry: Integration testing complete, test env ready
├── Exit: All critical tests pass, no P1 bugs open
│
Acceptance Testing:
├── Entry: System testing complete, UAT env ready
├── Exit: Business sign-off, acceptance criteria met
```

---

## Micro-Execution Drills

### Drill 1: Identify the Level (3 minutes)

Classify each testing activity:

| Activity | Level |
|----------|-------|
| Business users validate invoicing workflow | ? |
| Developer tests sorting algorithm | ? |
| QA tests complete checkout in staging | ? |
| Testing that User Service calls Payment API correctly | ? |
| Beta testers use new mobile app | ? |

**Model Solution:**
| Activity | Level | Reasoning |
|----------|-------|-----------|
| Business users validate invoicing workflow | Acceptance | Business validation |
| Developer tests sorting algorithm | Component | Isolated function testing |
| QA tests complete checkout in staging | System | Full system in test env |
| Testing that User Service calls Payment API correctly | Integration | Service interaction |
| Beta testers use new mobile app | Acceptance (Beta) | External user validation |

### Drill 2: Entry/Exit Criteria (3 minutes)

Define entry and exit criteria for System Testing:

| Criteria Type | Items |
|---------------|-------|
| Entry | ? (list 3) |
| Exit | ? (list 3) |

**Model Solution:**
| Criteria Type | Items |
|---------------|-------|
| Entry | 1. Integration testing complete with >90% pass rate |
|        | 2. Test environment deployed and stable |
|        | 3. Test data prepared and loaded |
| Exit | 1. All P1 and P2 test cases pass |
|      | 2. No critical or high severity bugs open |
|      | 3. Test coverage meets 80% requirement threshold |

### Drill 3: Level Responsibility (2 minutes)

Who is primarily responsible for each level?

| Level | Primary Owner | Secondary |
|-------|---------------|-----------|
| Component | ? | ? |
| Integration | ? | ? |
| System | ? | ? |
| Acceptance | ? | ? |

**Model Solution:**
| Level | Primary Owner | Secondary |
|-------|---------------|-----------|
| Component | Developers | QA (reviews) |
| Integration | Developers | QA (API testing) |
| System | QA Team | Developers (support) |
| Acceptance | Business/Users | QA (facilitation) |

### Drill 4: Oracle Matching (2 minutes)

Match the scenario to the most appropriate oracle:

| Scenario | Best Oracle |
|----------|-------------|
| Unit test for email validation function | ? |
| UAT for new reporting feature | ? |
| API integration test for payment service | ? |
| System test for GDPR compliance | ? |

**Model Solution:**
| Scenario | Best Oracle | Reasoning |
|----------|-------------|-----------|
| Unit test for email validation function | Specification | Function spec defines valid emails |
| UAT for new reporting feature | User Expectation | Business users define what they need |
| API integration test for payment service | Contract | API spec defines expected behavior |
| System test for GDPR compliance | Regulatory | Legal requirements define compliance |

---

## Deep Dive: Acceptance Testing

### UAT Structure

```
User Acceptance Testing Process:
├── 1. PLANNING
│   ├── Define acceptance criteria
│   ├── Identify test scenarios
│   ├── Select test users
│   └── Prepare UAT environment
│
├── 2. PREPARATION
│   ├── Create test cases from user stories
│   ├── Prepare test data
│   ├── Train test participants
│   └── Set up defect tracking
│
├── 3. EXECUTION
│   ├── Users execute test scenarios
│   ├── Document results
│   ├── Report defects
│   └── Daily triage meetings
│
└── 4. SIGN-OFF
    ├── Review results
    ├── Assess business readiness
    ├── Document exceptions
    └── Formal sign-off or reject
```

### Mental Model: The Testing V

```
       Requirements ────────────────────────── Acceptance Testing
              │                                        ▲
              │                                        │
        High-Level Design ──────────────── System Testing
              │                                   ▲
              │                                   │
        Detailed Design ─────────── Integration Testing
              │                            ▲
              │                            │
          Coding ───────────── Component Testing
              │                     ▲
              │                     │
              └─────────────────────┘
                 Development → Testing
```

The V-Model shows how each development phase has a corresponding test level.

### When Acceptance Testing Fails

| Failure Type | Cause | Resolution |
|--------------|-------|------------|
| Feature doesn't meet needs | Requirements gap | Go back to requirements |
| Feature works but unusable | UX problem | Design revision |
| Performance unacceptable | NFR not met | Performance tuning |
| Business process doesn't fit | Workflow mismatch | Process or system change |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Requirements tracing | Map tests to requirements | All levels | Coverage gaps |
| Stakeholder interviews | Ask business about needs | Acceptance planning | Implicit requirements |
| Environment comparison | Compare test vs prod | System testing | Config differences |
| User shadowing | Watch real users work | UAT preparation | Workflow patterns |
| Sign-off checklist | Formal acceptance criteria | UAT completion | Unmet criteria |

---

## Bug Triage: Level Context

### Bugs Found at Wrong Level

| Bug Found At | Should Have Been Caught At | Issue |
|--------------|---------------------------|-------|
| Acceptance | System | Insufficient system testing |
| System | Integration | API contract not validated |
| Integration | Component | Logic error in module |
| Production | Any earlier level | Testing gap |

### Defect Escape Analysis

When bugs escape to production, ask:
1. Which level should have caught this?
2. Why didn't tests at that level catch it?
3. What test should we add?

```
Escape Analysis Template:
├── Bug: [Description]
├── Found At: [Production/UAT/System/etc.]
├── Should Have Been Caught At: [Level]
├── Root Cause: [Why tests missed it]
├── Prevention: [New test to add]
└── Level Improvement: [Process change]
```

---

## Professional Habits

### Documentation
- Document entry/exit criteria for each level
- Record test coverage by level
- Maintain traceability from requirements through all levels

### Communication
- Report testing status by level: "Component testing complete, integration in progress"
- Escalate level-specific blockers: "UAT blocked pending test data"
- Use level terminology with stakeholders

### Time Management
- Don't start higher levels before lower levels are stable
- Allocate time proportionally: more time for system/acceptance
- Factor in environment setup time for each level

### Warning: Skipping Levels
Pressure to skip testing levels leads to production bugs. Each level catches different defects. Advocate for proper testing at all levels.

---

## Modern Practice: Levels in Agile/DevOps

```
Agile Testing Levels:
├── Story Level (Sprint):
│   ├── Component tests for new code
│   ├── Integration tests for APIs
│   └── Story acceptance criteria
│
├── Feature Level (Multiple Sprints):
│   ├── Feature integration testing
│   └── Feature acceptance testing
│
└── Release Level (Release Train):
    ├── System testing (regression)
    ├── E2E testing (user journeys)
    └── Release acceptance testing
```

### Continuous Testing
In CI/CD, levels run automatically:
- Component tests on every commit
- Integration tests on merge
- System tests nightly
- Acceptance tests on release candidate

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  TEST LEVELS QUICK REFERENCE                                │
├─────────────────────────────────────────────────────────────┤
│  COMPONENT                                                   │
│  • Owner: Developers                                        │
│  • Focus: Individual modules                                │
│  • Oracle: Specification                                    │
├─────────────────────────────────────────────────────────────┤
│  INTEGRATION                                                │
│  • Owner: Developers + QA                                   │
│  • Focus: Module interactions, APIs                         │
│  • Oracle: Contract, Specification                          │
├─────────────────────────────────────────────────────────────┤
│  SYSTEM                                                     │
│  • Owner: QA Team                                           │
│  • Focus: Complete system vs requirements                   │
│  • Oracle: Specification, User Expectation                  │
├─────────────────────────────────────────────────────────────┤
│  ACCEPTANCE                                                 │
│  • Owner: Business + Users                                  │
│  • Focus: Business needs, user validation                   │
│  • Oracle: User Expectation, Regulatory                     │
├─────────────────────────────────────────────────────────────┤
│  KEY PRINCIPLE                                              │
│  • Each level catches different defects                     │
│  • Don't skip levels under pressure                         │
│  • Entry criteria must be met before starting               │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can define all four formal test levels
- [ ] You can identify who owns each level
- [ ] You can map formal levels to the testing pyramid
- [ ] You understand entry and exit criteria
- [ ] You can select appropriate oracles for each level
- [ ] You understand the V-Model relationship

---

## Mini-Project: Test Level Planning

**Scenario:** You're planning testing for a new "User Profile" feature that allows users to:
- Update their name and email
- Upload a profile picture
- Change their password
- Delete their account

**Task:**
1. For each test level, identify 2 specific tests
2. Define entry and exit criteria for System Testing
3. Create 3 acceptance criteria for UAT
4. Identify which oracle you'd use for each acceptance criterion

**Deliverable:** Test level matrix (1 page)

**Time:** 25 minutes

---

## Next Lesson Preview

**Lesson 5: Quality Attributes: Functional vs Non-Functional**

You'll learn about different types of quality requirements:
- Functional requirements: What the system does
- Non-functional requirements: How well it does it
- Quality attributes: Performance, security, usability, accessibility
- How to test non-functional requirements

---

*Module F1: Testing Basics | Lesson 4 of 5 | Foundations Level*
