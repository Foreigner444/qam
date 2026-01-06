# Manual QA Chunking Curriculum: Beginner → Production-Ready

## Modern Manual Testing Through Pattern Memorization

### Self-Study Edition for QA Engineers (v4)

---

## v4 CURRICULUM ENHANCEMENTS

- **Test Oracles Module:** 8 oracle types with selection patterns
- **Combinatorial Testing:** Pairwise analysis for multi-parameter features
- **AI-Assisted Testing:** LLM integration for test brainstorming and analysis
- **Observability Integration:** Distributed tracing, error tracking, metrics
- **Feature Flag Testing:** Complete flag state testing matrix
- **Contract-First API Testing:** OpenAPI/Swagger validation patterns
- **CRUD Testing Pattern:** Systematic entity testing for every data type
- **Intermittent Bug Handling:** Structured documentation for flaky issues
- **Shift-Left Collaboration:** Requirements review, Three Amigos, design review
- **Test Debt Management:** Flaky test quarantine, coverage gap tracking
- **Modern Mobile Patterns:** Gestures, interruptions, network conditions
- **A/B Test Validation:** Experiment testing patterns

---

## CURRICULUM ARCHITECTURE

| Level | Modules | Lessons | Focus |
|-------|---------|---------|-------|
| **Foundations** | 4 | 20 | Testing fundamentals, terminology, test case design, bug anatomy, test oracles |
| **Beginner** | 4 | 20 | Test execution, bug reporting, exploratory testing, CRUD patterns |
| **Intermediate** | 5 | 25 | Test planning, API testing, contract testing, combinatorial testing |
| **Advanced** | 5 | 25 | Test strategy, specialized testing, cross-functional collaboration, shift-left |
| **Production** | 5 | 25 | Release testing, CI/CD, feature flags, A/B testing, observability |
| **Specialist** | 5 | 25 | Performance, security, accessibility, mobile, AI-assisted testing |
| **Total** | **28** | **140** | |

---

## LEARNING PATHS

### Path A: Full-Stack Manual QA Engineer (Recommended)
Foundations → Beginner → Intermediate → Advanced → Production
**Duration:** 14-18 weeks | **Lessons:** 115
**New Skills:** Test oracles, CRUD patterns, contract testing, feature flags, observability

### Path B: API Testing Specialist
Foundations → Beginner → Intermediate (API + Contract focus) → Production (Observability)
**Duration:** 12-14 weeks | **Lessons:** 70
**New Skills:** Contract-first testing, API chaining, schema validation, distributed tracing

### Path C: User Experience QA
Foundations → Beginner → Advanced (i18n + Usability) → Specialist (Accessibility + Mobile)
**Duration:** 12-14 weeks | **Lessons:** 65
**New Skills:** Mobile gestures, interruption testing, i18n validation, A/B test verification

### Path D: QA Lead / Test Manager
Intermediate → Advanced (Shift-Left) → Production (Metrics + Feature Flags) → Specialist (Strategy)
**Duration:** 16-20 weeks | **Lessons:** 100
**New Skills:** Three Amigos facilitation, test debt management, quality metrics, release orchestration

### Path E: Modern QA Engineer (NEW)
Foundations → Beginner → Intermediate → Production (Feature Flags + Observability) → Specialist (AI-Assisted)
**Duration:** 16-20 weeks | **Lessons:** 115
**New Skills:** AI-assisted testing, observability tools, feature flag testing, modern debugging

---

## SELF-STUDY DESIGN PRINCIPLES

| Principle | Implementation |
|-----------|----------------|
| **No instructor required** | All feedback built into exercises; reference solutions included |
| **Pattern-first, not theory-first** | Learner memorizes → uses → only then understands the why |
| **Spaced repetition** | Review cycles built into structure; old patterns recycled in new contexts |
| **Active recall > passive reading** | Every section requires output (writing test cases, finding bugs, documenting) |
| **Realistic pressure simulation** | Timed testing sessions, "production hotfix" exercises, deadline scenarios |
| **Self-diagnosis** | Learner identifies weak testing areas; curriculum adapts focus |
| **Progress visibility** | Clear milestones, bug finds, test coverage as indicators |
| **Incremental complexity** | Each lesson builds on previous; complexity scales predictably |
| **Real-world scenarios** | Every pattern tied to situations QA engineers actually face |
| **Multiple learning modes** | Test patterns + deep dives + visual diagrams + hands-on exercises |
| **Modern tooling awareness** | AI tools, observability platforms, feature flag systems integrated |
| **Oracle-driven thinking** | Every test tied to explicit oracle for "is this a bug?" decisions |

---

## LEVEL SUMMARIES

### Foundations: Testing Fundamentals (20 lessons)

**Core Goal:** Master testing concepts, terminology, and oracle-based thinking before touching tools.

**Pattern Complexity:** Single test cases, basic bug reports, simple checklists, oracle selection.

**Scenarios:** Feature verification, input validation, UI checks, basic workflows, "is this a bug?" decisions.

**Key Pattern-Chunks:** Test case template, bug report structure, equivalence partitioning, boundary value analysis, decision tables, oracle types, specification oracle, consistency oracle

**Micro-Implementations:** Requirement → Test case, Bug discovery → Report, Checklist creation, Oracle selection

**Outcome:** Learner writes clear, professional test cases and bug reports with explicit oracle reasoning.

---

### Beginner: Test Execution & Bug Reporting (20 lessons)

**Core Goal:** Execute tests effectively, report bugs that get fixed, master CRUD testing.

**Pattern Complexity:** Multi-step test cases, detailed bug reports, basic exploratory testing, CRUD patterns, intermittent bug documentation.

**Scenarios:** Smoke testing, regression testing, new feature testing, bug verification, data entity testing.

**Key Pattern-Chunks:** Test execution log, severity/priority matrix, STR format, exploratory testing charter, session-based testing, CRUD testing pattern, intermittent bug template

**Micro-Implementations:** Test run sequencing ("Setup → Execute → Verify → Document"), bug triage flow, CRUD verification flow.

**Outcome:** Learner can execute test suites, write bugs that developers actually fix, and systematically test data entities.

---

### Intermediate: Test Planning & API Testing (25 lessons)

**Core Goal:** Plan testing activities, test APIs thoroughly, understand contract-first testing and combinatorial approaches.

**Pattern Complexity:** Test plans, API request/response validation, test data management, pairwise testing, contract validation.

**Scenarios:** Sprint testing, API contract testing, integration testing, data-driven testing, multi-parameter features.

**Key Pattern-Chunks:** Test plan template, API test case structure, Postman collections, risk matrix, traceability matrix, contract validation checklist, pairwise testing matrix, schema validation

**Micro-Implementations:** Requirement analysis → Risk assessment → Test design → Execution → Reporting, Contract validation flow

**Outcome:** Learner can plan testing for features, verify APIs thoroughly, validate contracts, and handle combinatorial complexity.

---

### Advanced: Test Strategy & Specialized Testing (25 lessons)

**Core Goal:** Design test strategies, handle specialized testing domains, and collaborate cross-functionally using shift-left practices.

**Pattern Complexity:** Test strategies, cross-browser testing, localization, usability heuristics, Three Amigos participation, requirements review.

**Scenarios:** Release planning, compatibility testing, user acceptance testing, internationalization, shift-left collaboration.

**Key Pattern-Chunks:** Test strategy document, compatibility matrix, UAT checklist, localization test cases, usability heuristics, i18n checklist, requirements review checklist, Three Amigos facilitation, testability assessment

**Micro-Implementations:** Strategy design, stakeholder communication, test estimation, defect analysis, requirements review, design review participation.

**Outcome:** Learner can design comprehensive test strategies, collaborate early in development, and handle specialized testing domains.

---

### Production: Release Testing & Operations (25 lessons)

**Core Goal:** Test in production environments, support release processes, validate feature flags and A/B tests, use observability tools.

**Pattern Complexity:** Environment management, CI/CD awareness, production monitoring, release verification, feature flag testing, A/B test validation, distributed tracing.

**Scenarios:** Staging testing, production verification, hotfix testing, A/B test validation, feature flag rollout, incident investigation.

**Key Pattern-Chunks:** Environment checklist, release test plan, production verification tests, rollback criteria, incident response, feature flag testing matrix, A/B test validation pattern, observability investigation flow, test debt management

**Micro-Implementations:** Pre-release checklist, post-deployment verification, production issue triage, feature flag verification, A/B test QA, trace-based debugging.

**Outcome:** Learner operates confidently in production environments, validates experiments, uses observability tools, and manages test debt.

---

### Specialist: Performance, Security, Accessibility & AI-Assisted Testing (25 lessons)

**Core Goal:** Conduct specialized testing in critical quality domains and leverage AI tools effectively.

**Pattern Complexity:** Performance scenarios, security checklists, accessibility audits, mobile testing patterns, AI-assisted test generation, defect clustering analysis.

**Scenarios:** Load testing basics, OWASP testing, WCAG compliance, device fragmentation, AI test brainstorming, pattern-based bug hunting.

**Key Pattern-Chunks:** Performance test scenarios, security checklist, accessibility audit, mobile test matrix, network condition testing, gesture testing matrix, AI prompt patterns for testing, defect clustering analysis

**Micro-Implementations:** Performance baseline → Load scenario → Analysis, Security checklist execution, Accessibility audit flow, AI-assisted test case generation, defect pattern analysis.

**Outcome:** Learner conducts specialized testing in performance, security, accessibility, and mobile while leveraging AI tools for efficiency.

---

## MODULE BREAKDOWN BY LEVEL

### Foundations: Testing Fundamentals (20 lessons)

| Module | Lessons | Theme |
|--------|---------|-------|
| **Module F1: Testing Basics** | 5 | Core concepts and terminology |
| | 1 | What is Testing? Purpose, Types & Mindset |
| | 2 | Testing Terminology: The QA Vocabulary |
| | 3 | The Testing Pyramid: Unit, Integration, E2E |
| | 4 | Test Levels: Component, System, Acceptance |
| | 5 | Quality Attributes: Functional vs Non-Functional |
| **Module F2: Test Case Design** | 5 | Writing effective test cases |
| | 6 | Test Case Anatomy: Structure & Components |
| | 7 | Equivalence Partitioning: Grouping Inputs |
| | 8 | Boundary Value Analysis: Testing Edges |
| | 9 | Decision Tables: Complex Logic Testing |
| | 10 | State Transition Testing: Workflow Validation |
| **Module F3: Test Oracles** | 5 | Knowing when something is a bug |
| | 11 | What is a Test Oracle? The "Is This a Bug?" Question |
| | 12 | Specification & Consistency Oracles |
| | 13 | Comparable Product & Historical Oracles |
| | 14 | Heuristic & User Expectation Oracles |
| | 15 | Oracle Selection: Matching Oracle to Context |
| **Module F4: Bug Fundamentals** | 5 | Understanding and documenting defects |
| | 16 | Bug Anatomy: Components of a Good Report |
| | 17 | Severity vs Priority: Classification Systems |
| | 18 | Steps to Reproduce: The STR Format |
| | 19 | Bug Lifecycle: From Discovery to Closure |
| | 20 | Root Cause Categories: Why Bugs Happen |

---

### Beginner: Test Execution & Bug Reporting (20 lessons)

| Module | Lessons | Theme |
|--------|---------|-------|
| **Module 1: Test Execution** | 5 | Running tests effectively |
| | 21 | Test Execution Basics: Setup, Run, Verify |
| | 22 | Smoke Testing: Quick Health Checks |
| | 23 | Regression Testing: Protecting What Works |
| | 24 | Test Logging: Documenting Results |
| | 25 | Retesting vs Regression: Know the Difference |
| **Module 2: Bug Reporting Mastery** | 5 | Writing bugs that get fixed |
| | 26 | Writing Clear Bug Titles |
| | 27 | Capturing Evidence: Screenshots & Videos |
| | 28 | Environment Documentation |
| | 29 | Intermittent Bugs: Documentation & Investigation |
| | 30 | Bug Report Templates: JIRA, GitHub, Linear |
| **Module 3: CRUD Testing** | 5 | Systematic data entity testing |
| | 31 | CRUD Pattern Fundamentals: Create, Read, Update, Delete |
| | 32 | Create Testing: Validation, Defaults, Duplicates |
| | 33 | Read Testing: Retrieval, Filtering, Sorting, Pagination |
| | 34 | Update Testing: Partial, Full, Concurrent, Audit |
| | 35 | Delete Testing: Soft/Hard, Cascade, Recovery |
| **Module 4: Exploratory Testing** | 5 | Structured exploration |
| | 36 | Exploratory Testing Fundamentals |
| | 37 | Test Charters: Focused Exploration |
| | 38 | Session-Based Test Management (SBTM) |
| | 39 | Heuristics: Guiding Your Exploration |
| | 40 | Exploratory Testing Notes & Reporting |

---

### Intermediate: Test Planning & API Testing (25 lessons)

| Module | Lessons | Theme |
|--------|---------|-------|
| **Module 5: Test Planning** | 5 | Organizing testing activities |
| | 41 | Test Planning Fundamentals |
| | 42 | Requirement Analysis for Testers |
| | 43 | Risk-Based Testing: Prioritizing Effort |
| | 44 | Test Estimation: Time & Resources |
| | 45 | Traceability: Requirements to Tests |
| **Module 6: API Testing Fundamentals** | 5 | Testing without UI |
| | 46 | HTTP Basics for Testers |
| | 47 | REST API Testing: GET, POST, PUT, DELETE |
| | 48 | Request/Response Validation |
| | 49 | Postman Basics: Collections & Environments |
| | 50 | API Test Case Design |
| **Module 7: Contract-First API Testing** | 5 | Schema and contract validation |
| | 51 | What is Contract Testing? API Contracts Explained |
| | 52 | OpenAPI/Swagger Specification Reading |
| | 53 | Schema Validation: Types, Formats, Required Fields |
| | 54 | Breaking Change Detection |
| | 55 | Contract Testing Tools: Prism, Dredd, Spectral |
| **Module 8: Advanced API Testing** | 5 | Deep API validation |
| | 56 | Authentication Testing: API Keys, OAuth, JWT |
| | 57 | Error Response Testing |
| | 58 | API Chaining: Multi-Request Workflows |
| | 59 | API Documentation Testing |
| | 60 | API Performance Basics: Response Times & Timeouts |
| **Module 9: Combinatorial Testing** | 5 | Testing parameter combinations |
| | 61 | Combinatorial Explosion: The Problem |
| | 62 | Pairwise Testing: Covering Interactions |
| | 63 | Pairwise Tools & Table Generation |
| | 64 | When to Use Exhaustive vs Pairwise |
| | 65 | Combinatorial Testing in Practice |

---

### Advanced: Test Strategy & Specialized Testing (25 lessons)

| Module | Lessons | Theme |
|--------|---------|-------|
| **Module 10: Test Strategy** | 5 | Planning at scale |
| | 66 | Test Strategy vs Test Plan |
| | 67 | Defining Test Scope & Objectives |
| | 68 | Entry & Exit Criteria |
| | 69 | Test Coverage Models |
| | 70 | Test Strategy Documentation |
| **Module 11: Shift-Left Collaboration** | 5 | Early QA involvement |
| | 71 | Shift-Left Testing: Principles & Benefits |
| | 72 | Requirements Review: Testability Checklist |
| | 73 | Three Amigos: PO, Dev, QA Collaboration |
| | 74 | Design Review: QA Input on Architecture |
| | 75 | Definition of Ready: QA Perspective |
| **Module 12: Cross-Browser & Device Testing** | 5 | Compatibility verification |
| | 76 | Browser Testing Matrix |
| | 77 | Cross-Browser Testing Tools |
| | 78 | Responsive Design Testing |
| | 79 | Device Testing Strategies |
| | 80 | Browser DevTools for Testing |
| **Module 13: Internationalization Testing** | 5 | Global readiness |
| | 81 | i18n vs L10n: Understanding the Difference |
| | 82 | Text Expansion & Contraction Testing |
| | 83 | RTL Language Testing |
| | 84 | Date, Number & Currency Format Testing |
| | 85 | Character Encoding & Input Testing |
| **Module 14: User Acceptance Testing** | 5 | Business validation |
| | 86 | UAT Fundamentals |
| | 87 | UAT Test Case Design |
| | 88 | Stakeholder Communication |
| | 89 | UAT Sign-Off Criteria |
| | 90 | Beta Testing Coordination |

---

### Production: Release Testing & Operations (25 lessons)

| Module | Lessons | Theme |
|--------|---------|-------|
| **Module 15: Release Testing** | 5 | Shipping with confidence |
| | 91 | Release Testing Fundamentals |
| | 92 | Release Candidate Testing |
| | 93 | Go/No-Go Criteria |
| | 94 | Release Notes Validation |
| | 95 | Hotfix Testing Procedures |
| **Module 16: Feature Flag Testing** | 5 | Testing controlled rollouts |
| | 96 | Feature Flags: Concepts & Testing Challenges |
| | 97 | Flag ON/OFF Testing: Both Paths Work |
| | 98 | Flag Toggle Testing: Mid-Session Consistency |
| | 99 | Partial Rollout Testing: Percentage & Targeting |
| | 100 | Flag Rollback Testing: Recovery Scenarios |
| **Module 17: A/B Test Validation** | 5 | Experiment QA |
| | 101 | A/B Testing Fundamentals for QA |
| | 102 | Variant Assignment Testing |
| | 103 | Functional Testing: Both Variants Work |
| | 104 | Analytics Validation: Events & Tracking |
| | 105 | Experiment Edge Cases: New Users, Cookie Clear |
| **Module 18: Observability for QA** | 5 | Modern investigation skills |
| | 106 | Observability Basics: Logs, Metrics, Traces |
| | 107 | Distributed Tracing: Following Requests |
| | 108 | Error Tracking: Sentry, Rollbar, Bugsnag |
| | 109 | Metrics Dashboards: Grafana, Datadog |
| | 110 | Observability-Driven Bug Reports |
| **Module 19: Test Debt & CI/CD** | 5 | Sustainable quality |
| | 111 | Test Debt: Types & Impact |
| | 112 | Flaky Test Management: Quarantine & Fix |
| | 113 | CI/CD Basics for QA |
| | 114 | Pipeline Test Stages |
| | 115 | Quality Gates & Build Verification |

---

### Specialist: Performance, Security, Accessibility & AI-Assisted Testing (25 lessons)

| Module | Lessons | Theme |
|--------|---------|-------|
| **Module 20: Performance Testing Basics** | 5 | Speed and scale |
| | 116 | Performance Testing Types |
| | 117 | Performance Requirements |
| | 118 | Manual Performance Observation |
| | 119 | Browser Performance Tools |
| | 120 | Network Throttling Testing |
| **Module 21: Security Testing Basics** | 5 | Finding vulnerabilities |
| | 121 | Security Testing Mindset |
| | 122 | OWASP Top 10 Overview |
| | 123 | Authentication & Authorization Testing |
| | 124 | Input Validation & Injection Testing |
| | 125 | Security Checklist Execution |
| **Module 22: Accessibility Testing** | 5 | Inclusive design verification |
| | 126 | Accessibility Fundamentals (WCAG) |
| | 127 | Manual Accessibility Testing |
| | 128 | Screen Reader Testing Basics |
| | 129 | Keyboard Navigation Testing |
| | 130 | Accessibility Tools: axe, WAVE, Lighthouse |
| **Module 23: Mobile Testing** | 5 | App and mobile web |
| | 131 | Mobile Testing Fundamentals |
| | 132 | Gesture & Touch Testing: Tap, Swipe, Pinch |
| | 133 | Interruption Testing: Calls, Notifications, Battery |
| | 134 | Mobile Network Conditions: Offline, Slow, Handoff |
| | 135 | App Installation, Update & Permission Testing |
| **Module 24: AI-Assisted Testing** | 5 | Leveraging AI tools |
| | 136 | AI in Testing: Opportunities & Limitations |
| | 137 | AI-Assisted Test Case Generation |
| | 138 | AI-Assisted Edge Case Discovery |
| | 139 | AI-Assisted Log Analysis & Triage |
| | 140 | Defect Clustering: Pattern-Based Bug Hunting |

---

## SKILL PROGRESSION MATRIX

| Skill | Foundations | Beginner | Intermediate | Advanced | Production | Specialist |
|-------|-------------|----------|--------------|----------|------------|------------|
| **Test Design** | Basic test cases | Multi-step + CRUD | Risk-based + Pairwise | Strategy-level | Release-focused | Domain-specific |
| **Bug Reporting** | Basic structure | STR + Intermittent | Detailed analysis | Root cause | Observability-enhanced | Security/Perf bugs |
| **Oracle Usage** | Learn oracle types | Apply to test cases | Complex oracle selection | Cross-feature oracles | Production oracles | Domain oracles |
| **Tools** | Text editor | Bug tracker | Postman + Contract tools | DevTools | Observability platforms | AI tools + Specialized |
| **API Testing** | — | Understand concepts | Contract + Schema | Integration testing | Production APIs | Performance testing |
| **Planning** | — | Checklists | Test plans + Pairwise | Test strategy | Release plans | Audit plans |
| **Communication** | Bug reports | Team updates | Stakeholder reports | Strategy docs + 3 Amigos | Executive reports | Audit reports |
| **Exploratory** | — | Basic charters | SBTM + Heuristics | Oracle-driven | Production exploration | Security exploration |
| **Environments** | — | Basic awareness | Multi-environment | Configuration | Feature flags + A/B | Performance envs |
| **Metrics** | — | Pass/fail | Coverage metrics | Quality metrics | Release + Test debt | SLA metrics |
| **Collaboration** | — | Dev interaction | Sprint + Contract review | Shift-left + 3 Amigos | Release coordination | Audit coordination |
| **Modern Practices** | — | — | Contract testing | Shift-left | Feature flags + Observability | AI-assisted |

---

## TESTING PATTERN CATEGORIES

### Category 1: Test Case Patterns
```
Test Case Template:
├── ID: TC-[Module]-[Number]
├── Title: [Action] [Object] [Expected Result]
├── Oracle: [How do I know if this is correct?]
├── Preconditions: [Setup required]
├── Steps:
│   1. [Action verb] [Object]
│   2. [Verification step]
├── Expected Result: [Observable outcome]
├── Actual Result: [Fill during execution]
├── Status: [Pass/Fail/Blocked]
└── Notes: [Environment, data, observations]
```

### Category 2: Bug Report Patterns
```
Bug Report Template:
├── Title: [Component] - [Behavior] when [Action]
├── Severity: Critical/High/Medium/Low
├── Priority: P1/P2/P3/P4
├── Environment: [Browser, OS, Version, URL]
├── Steps to Reproduce:
│   1. [Precondition/Setup]
│   2. [Action that triggers bug]
│   3. [Observation step]
├── Expected Result: [What should happen]
├── Actual Result: [What actually happens]
├── Oracle Used: [How I determined this is a bug]
├── Attachments: [Screenshots, videos, logs, trace IDs]
└── Additional Info: [Workaround, related bugs, observability links]
```

### Category 3: Intermittent Bug Template
```
Intermittent Bug Report:
├── Title: [Component] - [Behavior] (INTERMITTENT)
├── Reproduction Rate: X out of Y attempts
├── Conditions Tested:
│   ├── [ ] Different browsers: [results]
│   ├── [ ] Different times: [results]
│   ├── [ ] Different data states: [results]
│   ├── [ ] Different network conditions: [results]
│   └── [ ] After cache clear: [results]
├── Hypothesis: [Timing | Race condition | Cache | External]
├── Evidence:
│   ├── Success case: [screenshot/log]
│   ├── Failure case: [screenshot/log]
│   └── Diff: [what's different]
├── Trace IDs: [If available from observability tools]
└── Workaround: [If found]
```

### Category 4: Test Oracle Patterns
```
Oracle Selection Guide:
├── Specification Oracle: Compare to documented requirements
│   └── Use when: Clear acceptance criteria exist
├── Consistency Oracle: Same input → same output
│   └── Use when: Regression, multi-env, data integrity
├── Comparable Product Oracle: Compare to similar software
│   └── Use when: UX testing, industry standards
├── Historical Oracle: Compare to previous version
│   └── Use when: Upgrade testing, behavior changes
├── Heuristic Oracle: Apply testing heuristics
│   └── Use when: Exploratory, edge cases
├── User Expectation Oracle: What would users expect?
│   └── Use when: Usability, common sense checks
├── Statistical Oracle: Expect distribution patterns
│   └── Use when: Performance, analytics
└── Regulatory Oracle: Legal/compliance requirements
    └── Use when: Security, accessibility, data privacy
```

### Category 5: CRUD Testing Pattern
```
CRUD Testing Checklist:
├── Create:
│   ├── [ ] Valid creation succeeds
│   ├── [ ] Required fields enforced
│   ├── [ ] Duplicate handling
│   ├── [ ] Default values applied
│   └── [ ] Audit trail created
├── Read:
│   ├── [ ] Single item retrieval
│   ├── [ ] List/search retrieval
│   ├── [ ] Filtering works
│   ├── [ ] Sorting works
│   ├── [ ] Pagination works
│   └── [ ] Permissions respected
├── Update:
│   ├── [ ] Valid update succeeds
│   ├── [ ] Partial update (PATCH)
│   ├── [ ] Full update (PUT)
│   ├── [ ] Concurrent update handling
│   └── [ ] Audit trail updated
└── Delete:
    ├── [ ] Soft vs hard delete behavior
    ├── [ ] Cascade effects
    ├── [ ] Permissions respected
    └── [ ] Recovery/undelete
```

### Category 6: Exploratory Testing Patterns
```
Test Charter Template:
├── Mission: Explore [feature] to discover [type of issues]
├── Oracle(s): [How I'll know if something is a bug]
├── Areas: [Specific functions/screens to test]
├── Time Box: [30/60/90 minutes]
├── Risks: [What could go wrong]
└── Notes Template:
    ├── Observations: [What I noticed]
    ├── Questions: [Things to clarify]
    ├── Bugs Found: [Issues discovered]
    └── Ideas: [Future testing suggestions]
```

### Category 7: API Testing Patterns
```
API Test Case Structure:
├── Endpoint: [HTTP Method] [URL Path]
├── Description: [What this test verifies]
├── Contract Reference: [OpenAPI spec section]
├── Prerequisites: [Auth, test data]
├── Request:
│   ├── Headers: [Content-Type, Authorization]
│   ├── Parameters: [Query/Path params]
│   └── Body: [JSON payload]
├── Expected Response:
│   ├── Status Code: [200, 201, 400, etc.]
│   ├── Headers: [Expected headers]
│   └── Body: [Expected JSON structure]
└── Validation Points:
    ├── Status code matches
    ├── Response time < [threshold]
    ├── Schema matches contract
    └── Required fields present
```

### Category 8: Contract Validation Pattern
```
Contract Validation Checklist:
├── Spec Currency:
│   └── [ ] OpenAPI/Swagger spec is up to date
├── Request Validation:
│   ├── [ ] Required fields present
│   ├── [ ] Field types correct
│   ├── [ ] Enum values valid
│   └── [ ] Format constraints met
├── Response Validation:
│   ├── [ ] Status codes documented
│   ├── [ ] Response schema matches
│   └── [ ] Error responses follow spec
└── Breaking Change Detection:
    ├── [ ] No removed fields
    ├── [ ] No changed types
    ├── [ ] No new required fields
    └── [ ] No modified validation rules
```

### Category 9: Feature Flag Testing Pattern
```
Feature Flag Test Matrix:
├── Flag ON (new cohort):
│   └── Test: New feature works correctly
├── Flag OFF (control):
│   └── Test: Old behavior preserved
├── Flag toggle mid-session:
│   └── Test: State consistency maintained
├── Flag rollback:
│   └── Test: Recovery works, no data loss
├── Partial rollout (%):
│   └── Test: Both paths work simultaneously
└── Flag targeting rules:
    └── Test: Correct users see correct version
```

### Category 10: A/B Test Validation Pattern
```
A/B Test QA Checklist:
├── Variant Assignment:
│   ├── [ ] User consistently sees same variant
│   ├── [ ] Distribution matches target %
│   └── [ ] Targeting rules work
├── Functional Testing:
│   ├── [ ] Variant A works completely
│   ├── [ ] Variant B works completely
│   └── [ ] No cross-contamination
├── Analytics:
│   ├── [ ] Events fire with correct variant ID
│   ├── [ ] Conversion tracking works
│   └── [ ] No double-counting
└── Edge Cases:
    ├── [ ] New user mid-experiment
    ├── [ ] User clears cookies
    └── [ ] Experiment ends gracefully
```

### Category 11: Observability Investigation Pattern
```
Observability-Driven Investigation:
├── Step 1: Check Error Tracking
│   └── Look for: Stack traces, affected users, frequency
├── Step 2: Find Trace ID
│   └── Look for: Request correlation, service path
├── Step 3: Follow Distributed Trace
│   └── Look for: Latency breakdown, failing service
├── Step 4: Correlate with Logs
│   └── Look for: Error messages, state at failure
├── Step 5: Check Metrics
│   └── Look for: Anomalies, resource constraints
└── Step 6: Document in Bug Report
    └── Include: Trace IDs, log snippets, metric screenshots
```

### Category 12: Shift-Left Patterns
```
Requirements Review Checklist:
├── Testability:
│   ├── [ ] Acceptance criteria are measurable
│   ├── [ ] Edge cases are defined
│   ├── [ ] Error states are specified
│   └── [ ] Can I verify this?
├── Completeness:
│   ├── [ ] Dependencies identified
│   ├── [ ] Test data requirements clear
│   └── [ ] NFRs defined (perf, security, a11y)
└── Risks:
    ├── [ ] High-risk areas identified
    └── [ ] Test approach for risks clear

Three Amigos Facilitation:
├── PO brings: User stories, acceptance criteria
├── Dev brings: Technical approach, constraints
├── QA brings: Test scenarios, edge cases, risks
└── Output: Shared understanding, testable stories
```

### Category 13: Mobile Testing Patterns
```
Mobile Testing Matrix:
├── Gestures:
│   ├── Tap, double-tap, long-press
│   ├── Swipe (all directions)
│   └── Pinch, rotate, multi-touch
├── Interruptions:
│   ├── Incoming call
│   ├── SMS/notification
│   ├── Low battery alert
│   └── Alarm/timer
├── Connectivity:
│   ├── WiFi → cellular handoff
│   ├── Offline mode
│   ├── Slow 3G simulation
│   └── Intermittent connection
├── Device States:
│   ├── Orientation change
│   ├── Split screen/picture-in-picture
│   ├── Background/foreground
│   └── Lock screen
└── Resources:
    ├── Low memory
    ├── Low storage
    └── Battery saver mode
```

### Category 14: i18n Testing Pattern
```
Internationalization Checklist:
├── Text:
│   ├── [ ] Expansion (~30% longer for German)
│   ├── [ ] Contraction (~30% shorter for Chinese)
│   ├── [ ] No hardcoded strings
│   └── [ ] No string concatenation
├── Layout:
│   ├── [ ] RTL languages mirror correctly
│   ├── [ ] UI doesn't break with long text
│   └── [ ] Truncation handled gracefully
├── Data Formats:
│   ├── [ ] Date formats (MM/DD vs DD/MM)
│   ├── [ ] Number formats (1,000.00 vs 1.000,00)
│   ├── [ ] Currency (symbol position, decimals)
│   └── [ ] Sorting (locale-aware)
└── Input:
    ├── [ ] Non-Latin characters
    ├── [ ] Accents and diacritics
    └── [ ] Emoji handling
```

### Category 15: AI-Assisted Testing Patterns
```
AI Prompt Patterns for Testing:
├── Test Case Generation:
│   └── "Generate test cases for [feature] covering positive,
│        negative, boundary, and edge cases"
├── Edge Case Discovery:
│   └── "What edge cases might I miss when testing [feature]?
│        Consider data types, concurrency, state, and timing"
├── Bug Report Enhancement:
│   └── "Improve this bug report for clarity and completeness:
│        [paste report]"
├── Log Analysis:
│   └── "Analyze these logs and identify potential issues:
│        [paste logs]"
└── Root Cause Hypothesis:
    └── "Given these symptoms [describe], what are possible
         root causes and how would I verify each?"

Defect Clustering:
├── Principle: 80% of bugs in 20% of modules
├── Action: After finding bug, explore nearby code intensively
├── Track: Which modules produce most bugs
└── Prioritize: Testing in historically buggy areas
```

### Category 16: Test Debt Management
```
Test Debt Types:
├── Obsolete Tests:
│   ├── Symptom: Test for removed feature
│   └── Action: Archive or delete
├── Flaky Tests:
│   ├── Symptom: Intermittent failures
│   └── Action: Quarantine → investigate → fix or delete
├── Missing Coverage:
│   ├── Symptom: Escaped defects
│   └── Action: Add tests for gap
├── Outdated Data:
│   ├── Symptom: Tests fail due to stale fixtures
│   └── Action: Refresh test data
└── Slow Tests:
    ├── Symptom: Tests take too long
    └── Action: Optimize or parallelize
```

### Category 17: Test Planning Patterns
```
Risk-Based Test Priority:
├── High Risk (Test First):
│   ├── Core user flows
│   ├── Payment/Security features
│   ├── Recently changed code
│   └── Areas with historical defects
├── Medium Risk:
│   ├── Secondary features
│   ├── Edge cases in core flows
│   └── Integration points
└── Low Risk (Test If Time):
    ├── Cosmetic issues
    ├── Rarely used features
    └── Well-tested areas

Pairwise Test Selection:
├── Identify parameters (3+ with 3+ values each)
├── Generate pairwise combinations
├── Add high-risk full combinations
└── Execute pairwise + risk-based additions
```

### Category 18: Severity/Priority Matrix
```
Severity (Impact):
├── Critical: System unusable, data loss, security breach
├── High: Major feature broken, no workaround
├── Medium: Feature impaired, workaround exists
└── Low: Minor issue, cosmetic, edge case

Priority (Urgency):
├── P1: Fix immediately, blocks release
├── P2: Fix before release
├── P3: Fix in next sprint
└── P4: Fix when possible

Matrix:
        | Critical | High   | Medium | Low    |
P1      | URGENT   | URGENT | High   | Medium |
P2      | URGENT   | High   | Medium | Low    |
P3      | High     | Medium | Low    | Low    |
P4      | Medium   | Low    | Low    | Backlog|
```

---

## ASSESSMENT CHECKPOINTS

### Checkpoint 1: Foundations Complete (After Lesson 20)
**Skills Test:** Write 5 test cases with explicit oracles and 2 bug reports for a login feature
**Time Limit:** 35 minutes
**Pass Criteria:** Test cases cover positive/negative with correct oracle selection, bugs have clear STR

### Checkpoint 2: Beginner Complete (After Lesson 40)
**Skills Test:** Execute CRUD testing for a user entity, conduct 30-min exploratory session, document intermittent bug
**Time Limit:** 75 minutes
**Pass Criteria:** CRUD checklist complete, exploration focused, intermittent bug properly documented

### Checkpoint 3: Intermediate Complete (After Lesson 65)
**Skills Test:** Create test plan with pairwise analysis, execute API tests with contract validation
**Time Limit:** 100 minutes
**Pass Criteria:** Test plan uses pairwise for parameters, API tests validate against schema

### Checkpoint 4: Advanced Complete (After Lesson 90)
**Skills Test:** Design test strategy with shift-left elements, facilitate mock Three Amigos session, create i18n checklist
**Time Limit:** 140 minutes
**Pass Criteria:** Strategy includes requirements review, 3 Amigos output documented, i18n checklist comprehensive

### Checkpoint 5: Production Complete (After Lesson 115)
**Skills Test:** Create feature flag test plan, validate A/B test setup, investigate bug using observability tools
**Time Limit:** 150 minutes
**Pass Criteria:** Flag matrix complete, A/B validation thorough, bug report includes trace IDs and observability data

### Checkpoint 6: Specialist Complete (After Lesson 140)
**Skills Test:** Conduct security checklist + accessibility audit + mobile gesture testing + AI-assisted test generation
**Time Limit:** 200 minutes
**Pass Criteria:** OWASP items checked, WCAG violations found, gesture matrix executed, AI prompts effective

---

## CAPSTONE PROJECTS

### Capstone 1: Feature Testing with Oracles (Beginner)
Test a user registration and login feature end-to-end with explicit oracle documentation.
**Patterns Used:** Modules 1-4 (20+ patterns)
**New Focus:** Oracle selection, CRUD testing, intermittent bug handling
**Estimated Time:** 5-7 hours

### Capstone 2: E-Commerce API Testing (Intermediate)
Test a shopping cart with contract validation, pairwise checkout parameters, and multiple payment methods.
**Patterns Used:** Modules 1-9 (50+ patterns)
**New Focus:** Contract-first testing, pairwise analysis, schema validation
**Estimated Time:** 14-18 hours

### Capstone 3: Shift-Left Feature Delivery (Advanced)
Participate in full feature lifecycle: requirements review, Three Amigos, test strategy, i18n testing, UAT.
**Patterns Used:** Modules 1-14 (85+ patterns)
**New Focus:** Shift-left collaboration, requirements review, testability assessment
**Estimated Time:** 28-36 hours

### Capstone 4: Feature Flag Release (Production)
Manage QA for a feature flag rollout with A/B testing, observability-driven debugging, and test debt cleanup.
**Patterns Used:** Modules 1-19 (120+ patterns)
**New Focus:** Feature flag testing, A/B validation, observability tools, test debt management
**Estimated Time:** 45-65 hours

### Capstone 5: Comprehensive Quality Audit (Specialist)
Conduct full security, accessibility, mobile, and performance testing with AI-assisted test generation.
**Patterns Used:** All modules (180+ patterns)
**New Focus:** AI-assisted testing, defect clustering, mobile patterns, comprehensive specialized testing
**Estimated Time:** 90-130 hours

---

## SUPPLEMENTARY MATERIALS

### Cheat Sheets (One per Level)
- Foundations: Testing Terminology + Oracle Types Quick Reference
- Beginner: Bug Reporting + CRUD + Exploratory Patterns
- Intermediate: API Testing + Contract + Pairwise Patterns
- Advanced: Test Strategy + Shift-Left + i18n Patterns
- Production: Feature Flags + A/B + Observability + Test Debt Patterns
- Specialist: Security + Accessibility + Mobile + AI Patterns

### Practice Problem Banks
- 60 test case writing exercises (with oracle selection)
- 85 bug report challenges (including 20 intermittent scenarios)
- 60 API testing scenarios (with contract validation)
- 50 exploratory testing missions
- 35 security vulnerability identification exercises
- 30 accessibility audit scenarios
- 25 mobile testing scenarios (gestures, interruptions)
- 20 feature flag testing scenarios
- 15 A/B test validation exercises
- 20 AI prompt crafting exercises

### Review Checklists
- Test case quality checklist (with oracle verification)
- Bug report quality checklist (with observability elements)
- Test plan completeness checklist (with pairwise analysis)
- API contract validation checklist
- Feature flag test coverage checklist
- Shift-left readiness checklist
- Test debt assessment checklist
- Release readiness checklist

---

## GLOSSARY OF PATTERN NAMES

| Pattern Name | Category | First Introduced | Description |
|--------------|----------|------------------|-------------|
| Test Case Template | Design | Lesson 6 | Standard test case structure |
| Test Oracle | Decision | Lesson 11 | How to determine if result is correct |
| Specification Oracle | Decision | Lesson 12 | Compare to documented requirements |
| Consistency Oracle | Decision | Lesson 12 | Same input should give same output |
| Bug Report STR | Reporting | Lesson 18 | Steps to Reproduce format |
| Intermittent Bug Template | Reporting | Lesson 29 | Documentation for flaky issues |
| CRUD Testing | Design | Lesson 31 | Create/Read/Update/Delete pattern |
| Equivalence Partition | Design | Lesson 7 | Input grouping technique |
| Boundary Value | Design | Lesson 8 | Edge testing technique |
| Test Charter | Exploratory | Lesson 37 | Focused exploration guide |
| SBTM Session | Exploratory | Lesson 38 | Time-boxed exploration |
| Risk Matrix | Planning | Lesson 43 | Risk-based prioritization |
| Traceability Matrix | Planning | Lesson 45 | Requirement-test mapping |
| API Test Case | API | Lesson 50 | REST endpoint validation |
| Contract Validation | API | Lesson 51 | OpenAPI/Swagger verification |
| Pairwise Testing | Design | Lesson 62 | Combinatorial coverage |
| Severity/Priority | Reporting | Lesson 17 | Bug classification system |
| Shift-Left Review | Collaboration | Lesson 72 | Requirements testability check |
| Three Amigos | Collaboration | Lesson 73 | PO/Dev/QA session |
| i18n Checklist | Specialized | Lesson 81 | Internationalization testing |
| Entry/Exit Criteria | Strategy | Lesson 68 | Test phase boundaries |
| Compatibility Matrix | Compatibility | Lesson 76 | Browser/device coverage |
| UAT Checklist | Acceptance | Lesson 86 | Business validation |
| Feature Flag Matrix | Production | Lesson 96 | Flag state testing |
| A/B Test Validation | Production | Lesson 101 | Experiment QA |
| Observability Flow | Investigation | Lesson 106 | Trace-based debugging |
| Test Debt Management | Maintenance | Lesson 111 | Sustainable quality |
| Security Checklist | Security | Lesson 125 | OWASP-based testing |
| WCAG Audit | Accessibility | Lesson 126 | Accessibility compliance |
| Mobile Gesture Matrix | Mobile | Lesson 132 | Touch interaction testing |
| AI Prompt Patterns | AI-Assisted | Lesson 137 | LLM usage for testing |
| Defect Clustering | Analysis | Lesson 140 | Pattern-based bug hunting |
| Release Checklist | Production | Lesson 91 | Go/No-Go criteria |

---

## TOOLS COVERED

| Tool Category | Tools | Introduced |
|---------------|-------|------------|
| **Bug Tracking** | Jira, GitHub Issues, Linear, Bugzilla | Lesson 30 |
| **Test Management** | TestRail, Zephyr, qTest, Notion | Lesson 41 |
| **API Testing** | Postman, Insomnia, cURL | Lesson 49 |
| **Contract Testing** | Prism, Dredd, Spectral, Postman Schema | Lesson 55 |
| **Pairwise Tools** | PICT, AllPairs, Hexawise | Lesson 63 |
| **Browser DevTools** | Chrome DevTools, Firefox DevTools | Lesson 80 |
| **Screen Capture** | Loom, CloudApp, ShareX, Snagit | Lesson 27 |
| **Feature Flags** | LaunchDarkly, Split, Flagsmith, Unleash | Lesson 96 |
| **Error Tracking** | Sentry, Rollbar, Bugsnag | Lesson 108 |
| **Observability** | Jaeger, Zipkin, Datadog, Grafana | Lesson 107 |
| **Accessibility** | axe DevTools, WAVE, Lighthouse | Lesson 130 |
| **Performance** | Lighthouse, WebPageTest, Chrome DevTools | Lesson 119 |
| **Cross-Browser** | BrowserStack, LambdaTest, Sauce Labs | Lesson 77 |
| **Mobile Testing** | Android Studio, Xcode, Appetize.io | Lesson 131 |
| **AI Tools** | ChatGPT, Claude, GitHub Copilot | Lesson 136 |
| **Collaboration** | Slack, Confluence, Notion, Miro | Lesson 88 |

---

## VERSION HISTORY

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Initial | 8 modules, 40 lessons |
| 2.0 | — | 22 modules, 110 lessons, 6 levels, learning paths, capstones |
| 3.0 | — | Added modern practices, updated tools |
| 4.0 | Current | 28 modules, 140 lessons, test oracles, CRUD patterns, contract testing, feature flags, A/B testing, observability, shift-left, AI-assisted testing, mobile patterns, i18n, test debt management |

---

## NEXT STEPS AFTER CURRICULUM

1. **Get Certified:** ISTQB Foundation, CSTE, or similar certifications
2. **Build Portfolio:** Document testing projects with oracle reasoning and observability evidence
3. **Join Community:** Ministry of Testing, QA subreddits, local meetups
4. **Stay Updated:** Follow testing blogs, attend conferences, track AI developments
5. **Learn Automation Basics:** Understand what can be automated and why
6. **Specialize Further:** Deep dive into security, performance, mobile, or AI-assisted testing
7. **Practice Shift-Left:** Volunteer for requirements reviews and Three Amigos sessions
8. **Master Observability:** Get hands-on with distributed tracing and error tracking tools
9. **Experiment with AI:** Develop effective prompts for test generation and analysis
10. **Contribute Back:** Share patterns, write about testing, mentor junior testers
