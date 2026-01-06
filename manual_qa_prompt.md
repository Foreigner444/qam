# Manual QA Chunking Curriculum Generator Prompt
## Modern Manual Testing Edition (v4 — 2024+ Practices, Tools & Methodologies)

### v4 Additions (QA-Specific Enhancements)
- **Test Oracle Patterns:** 8 oracle types with selection guidance
- **Combinatorial/Pairwise Testing:** Added to analytical thinking framework
- **AI-Assisted Testing:** Modern practice for test brainstorming and log analysis
- **Observability Integration:** Distributed tracing, error tracking, metrics dashboards
- **Feature Flag Testing:** Complete matrix for flag state testing
- **Contract-First API Testing:** OpenAPI/Swagger validation patterns
- **Intermittent Bug Documentation:** Structured template for flaky issues
- **CRUD Testing Pattern:** Systematic entity testing checklist
- **Mobile Testing Patterns:** Gestures, interruptions, network conditions
- **i18n Quick Checks:** Internationalization testing checklist
- **A/B Test Validation:** Experiment testing patterns
- **Shift-Left Collaboration:** Requirements review checklist, Three Amigos patterns
- **Test Debt Management:** Flaky test handling, coverage gap tracking
- **Defect Clustering:** Pareto principle application for bug hunting

## Instructions for AI

| Isolated QA team | Embedded QA in dev teams | Collaboration over handoffs |
| Bug count as success metric | Quality metrics + outcomes | Measure what matters |
| Test case pass rate only | Coverage + risk + user impact | Holistic quality view |
| Manual search for test ideas | AI-assisted test brainstorming | Use LLMs for test case generation, edge case discovery |
| Manual log analysis | AI-assisted log summarization | Leverage tools for triage, pattern recognition |
| Ignore feature flags | Test all flag states | Verify ON/OFF/toggle behavior |
| Skip contract validation | Contract-first API testing | Validate against OpenAPI/Swagger specs |

---

  - API test template: `Endpoint → Method → Headers → Body → Expected Response → Validations`
  - Risk assessment: `Feature → Likelihood → Impact → Priority → Test Approach`
  - Checklist pattern: `Category → Items → Pass/Fail → Notes`
  - CRUD pattern: `Create → Read → Update → Delete` for every data entity
  - Oracle pattern: `Oracle Type → Expected Source → Comparison Method`
  - Pairwise pattern: `Parameter A × Parameter B → Test Combinations`

---

  - **Risk identification:** What could go wrong? What has the highest impact?
  - **Oracle identification:** How do you know if something is a bug?
  - **Coverage planning:** How to test efficiently without testing everything?
  - **Combinatorial thinking:** When to use pairwise testing vs. exhaustive testing

### Analytical Thinking Format:

2. **Input/Output Mapping:**
   - "What inputs does this feature accept?" → types, sources, constraints
   - "What outputs should it produce?" → responses, state changes, side effects
   - "What could be missing/malformed?" → empty, null, boundary, invalid
   - "What parameter combinations matter?" → pairwise analysis for multi-input features

3. **Combinatorial Analysis (for multi-parameter features):**
   - Identify independent parameters (e.g., browser, OS, user role, data size)
   - Determine if exhaustive testing is feasible (< 20 combinations) or requires pairwise
   - Use pairwise tables when 3+ parameters with 3+ values each
   - Document which combinations are highest risk

4. **Risk Checklist:**
   - List 4-6 risks specific to the scenario
   - For each: likelihood, impact, how to test, which pattern applies

5. **Decision Tree:**
   - When to use Test Approach A vs Test Approach B
   - Visual or text flowchart for choosing the right technique

### Analytical Thinking Progression:

---

## TEST ORACLE PATTERNS

- Testers must know HOW to determine if something is a bug. Oracles answer: "Is this correct?"
- In EACH lesson, reference appropriate oracle types in the Analytical Thinking section.

### Oracle Types (Reference Table)

| Oracle Type | Description | When to Use | Example |
|-------------|-------------|-------------|----------|
| **Specification** | Compare against documented requirements | Feature verification, acceptance testing | "Spec says max 50 chars, field accepts 51" |
| **Consistency** | Same input → same output across time/instances | Regression, data integrity, multi-env | "Returns different results on staging vs prod" |
| **Comparable Product** | Compare with competitor/similar feature | UX testing, industry standards | "Every other app shows confirmation before delete" |
| **Historical** | Compare with previous version behavior | Upgrade testing, regression | "v2.1 handled this differently than v2.0" |
| **Heuristic** | Apply testing heuristics (CRUD, FEW HICCUPS) | Exploratory testing, edge cases | "What if I cancel mid-operation?" |
| **Statistical** | Expect distribution patterns in data | Performance, analytics, load testing | "Response times should be < 200ms for 95th percentile" |
| **User Expectation** | What would a reasonable user expect? | Usability, common sense checks | "Users expect 'Save' to actually save" |
| **Regulatory** | Legal/compliance requirements | Security, accessibility, data privacy | "GDPR requires data export capability" |

### Oracle Selection Guidance

```
What kind of feature am I testing?
├── New feature → Specification + User Expectation oracles
├── Bug fix → Historical + Consistency oracles
├── UI/UX → Comparable Product + User Expectation oracles
├── Data processing → Consistency + Statistical oracles
├── Security → Regulatory + Specification oracles
└── Performance → Statistical + Historical oracles
```

---

## DEFENSIVE TESTING PATTERNS

- Junior testers often test the "happy path" only. Each lesson must include defensive patterns.
  - **Browser DevTools:** Console errors, Network tab, Application storage
  - **Log analysis:** Server logs, client logs, error messages
  - **Request inspection:** API calls, request/response bodies, headers
  - **State inspection:** Database state, session state, cache state
  - **Observability tools:** Distributed tracing, metrics dashboards, error tracking
- Provide guidance on when to use each approach.

### Observability for QA (Modern Investigation)

| Tool Category | Examples | What to Look For | When to Use |
|---------------|----------|------------------|-------------|
| **Distributed Tracing** | Jaeger, Zipkin, Datadog APM | Trace IDs across services, latency breakdown | Microservice bugs, slow responses |
| **Structured Logs** | ELK Stack, Splunk, CloudWatch | Correlation IDs, error patterns, JSON fields | Backend errors, intermittent issues |
| **Metrics Dashboards** | Grafana, Datadog, New Relic | Error rates, response times, resource usage | Performance issues, capacity problems |
| **Error Tracking** | Sentry, Rollbar, Bugsnag | Stack traces, affected users, frequency | Production bugs, crash analysis |
| **Feature Flags** | LaunchDarkly, Split, Flagsmith | Flag states, targeting rules, rollout % | Flag-related bugs, A/B test issues |

### Investigation Flow (Modern)
```
Bug reported → Check error tracking (Sentry) → Find trace ID → 
Follow distributed trace → Correlate with logs → Check metrics for anomalies → 
Document full investigation path in bug report
```

---

## BUG TRIAGE PATTERNS

  - **Reproduce before reporting:** Verify bugs are real and consistent
  - **Include evidence:** Screenshots, videos, logs with every bug
  - **Track your time:** Session logging, estimation accuracy
  - **Communicate proactively:** Status updates, blockers, risks
  - **Manage test debt:** Archive obsolete tests, quarantine flaky tests, track coverage gaps
  - **Leverage AI tools:** Use LLMs for test case brainstorming, edge case generation, log analysis
- Warning: Over-documenting hurts efficiency. Teach appropriate contexts.

### Test Debt Management

| Debt Type | Symptom | Action | Priority |
|-----------|---------|--------|----------|
| **Obsolete tests** | Test for removed feature | Archive or delete | Low |
| **Flaky tests** | Intermittent failures | Quarantine → investigate → fix or delete | High |
| **Missing coverage** | Escaped defects in area | Add tests for gap | High |
| **Outdated data** | Tests fail due to stale fixtures | Refresh test data | Medium |
| **Slow tests** | Tests take too long to run | Optimize or parallelize | Medium |

### Defect Clustering Principle

> "80% of bugs are found in 20% of modules" (Pareto principle)

- After finding a bug, explore nearby code intensively before moving on
- Track which modules produce the most bugs—they likely have more
- Prioritize testing in historically buggy areas
- Use defect density metrics to guide future test planning

---

## TESTING COMMUNICATION PATTERNS

  - **Risk communication:** Likelihood + impact + evidence + recommendation
- Include in Communication section alongside testing patterns.

### Cross-Functional Collaboration Patterns

| Collaboration | QA Role | Deliverable | Timing |
|---------------|---------|-------------|--------|
| **Three Amigos** | Ask "what could go wrong?" | Test scenarios, edge cases | Before sprint/development |
| **Requirements Review** | Validate testability | Testability checklist, clarifying questions | Requirements phase |
| **Design Review** | Identify test complexity | Test approach notes, risk flags | Design phase |
| **Code Review** | Spot testability issues | Comments on test hooks, observability | PR review |
| **Support Triage** | Reproduce customer issues | Reproduction steps, environment details | Production issues |

### Shift-Left Requirements Review Checklist

```
Before development starts, verify:
├── [ ] Acceptance criteria are measurable (not vague)
├── [ ] Edge cases are defined (what happens at limits?)
├── [ ] Error states are specified (what errors can occur?)
├── [ ] Dependencies are identified (what must work first?)
├── [ ] Test data requirements are clear (what data do I need?)
├── [ ] NFRs are defined (performance, security, accessibility)
└── [ ] Testability is possible (can I verify this?)
```

---

## PATTERN RECYCLING (Spaced Repetition)
✓ Response time < [threshold]ms
```

### Contract-First API Testing

```
Contract Validation Checklist:
├── OpenAPI/Swagger spec exists and is current
├── Request matches spec:
│   ├── Required fields present
│   ├── Field types correct (string, int, array)
│   ├── Enum values within allowed set
│   └── Format constraints met (email, date, UUID)
├── Response matches spec:
│   ├── Status codes documented
│   ├── Response schema matches
│   └── Error responses follow spec
└── Breaking changes detected:
    ├── Removed fields
    ├── Changed types
    ├── New required fields
    └── Modified validation rules

Tools: Postman schema validation, Dredd, Prism, Spectral
```

### Risk-Based Test Matrix

```
| Third-party update | Integration points | Integration + compatibility |
```

### Feature Flag Testing Matrix

```
| Flag State | Test Focus | Risk | Priority |
|------------|------------|------|----------|
| Flag ON (new cohort) | New feature works correctly | Functionality | P1 |
| Flag OFF (control) | Old behavior preserved | Regression | P1 |
| Flag toggle mid-session | State consistency maintained | Data integrity | P2 |
| Flag rollback | Recovery works, no data loss | Incident response | P2 |
| Partial rollout (%) | Both paths work simultaneously | Race conditions | P2 |
| Flag targeting rules | Correct users see correct version | Segmentation | P3 |

Flag Testing Flow:
1. Verify flag exists and is controllable
2. Test with flag OFF (baseline)
3. Test with flag ON (new behavior)
4. Test toggle during active session
5. Verify metrics/analytics capture flag state
```

### Intermittent Bug Documentation Template

```
Title: [Component] - [Behavior] (INTERMITTENT)

Reproduction Rate: X out of Y attempts (e.g., 3/10 = 30%)

Conditions Tested:
- [ ] Different browsers: [results]
- [ ] Different times of day: [results]
- [ ] Different data states: [results]
- [ ] Different network conditions: [results]
- [ ] After cache clear: [results]
- [ ] With/without other tabs: [results]

Hypothesis: [Timing | Race condition | Cache | External dependency]

Evidence:
- Success case: [screenshot/log]
- Failure case: [screenshot/log]
- Diff: [what's different between them]

Workaround: [If found during investigation]
Suggested Investigation: [Where dev should look]
```

### CRUD Testing Pattern

```
For EVERY data entity, verify:

Create:
├── Valid creation succeeds
├── Required fields enforced
├── Duplicate handling (if applicable)
├── Default values applied
└── Audit trail/timestamps created

Read:
├── Single item retrieval
├── List/search retrieval
├── Filtering works correctly
├── Sorting works correctly
├── Pagination works correctly
└── Permissions respected

Update:
├── Valid update succeeds
├── Partial update works (PATCH)
├── Full update works (PUT)
├── Concurrent update handling
├── Audit trail updated
└── Optimistic locking (if applicable)

Delete:
├── Soft delete vs hard delete behavior
├── Cascade effects on related data
├── Permissions respected
├── Confirmation required (if applicable)
└── Recovery/undelete (if applicable)
```

### Mobile-Specific Testing Patterns

```
Mobile Testing Matrix:
├── Gestures: tap, double-tap, long-press, swipe, pinch, rotate
├── Interruptions: call, SMS, notification, low battery, alarm
├── Connectivity: WiFi, cellular, airplane mode, poor signal
├── Device states: orientation change, split screen, background/foreground
├── Resources: low memory, low storage, battery saver mode
└── Input methods: keyboard, voice, paste, autofill

Network Condition Testing:
| Condition | Test Focus |
|-----------|------------|
| Offline | Graceful degradation, cached content |
| Slow 3G | Timeouts, loading states, retry logic |
| Intermittent | Request retry, data sync |
| WiFi → Cellular | Seamless handoff |
```

### Internationalization (i18n) Quick Checks

```
i18n Testing Checklist:
├── Text expansion: German (~30% longer), test UI doesn't break
├── Text contraction: Chinese (~30% shorter), layout still works
├── RTL languages: Hebrew, Arabic layout mirrors correctly
├── Character encoding: UTF-8 throughout, emoji handling
├── Date formats: MM/DD vs DD/MM vs YYYY-MM-DD
├── Number formats: 1,000.00 vs 1.000,00
├── Currency: Symbol position, decimal places
├── Sorting: Locale-aware alphabetical order
├── Input: Non-Latin characters, accents, special chars
└── Concatenation: No hardcoded strings with variables
```

### A/B Test Validation Pattern

```
A/B Test QA Checklist:
├── Variant Assignment:
│   ├── User consistently sees same variant
│   ├── Distribution matches target % (roughly)
│   └── Targeting rules work (segment, country, etc.)
├── Functional Testing:
│   ├── Variant A works completely
│   ├── Variant B works completely
│   └── No cross-contamination between variants
├── Analytics:
│   ├── Events fire with correct variant ID
│   ├── Conversion tracking works for both
│   └── No double-counting
└── Edge Cases:
    ├── New user mid-experiment
    ├── User clears cookies
    └── Experiment ends gracefully
```

---

## TOPIC LIST (real-world scenarios; practical testing; progressive)
- "What to Look For"

| Investigation Technique | How to Use | When to Use | What to Look For |
|------------------------|------------|-------------|------------------|
| Console errors | F12 → Console tab | JavaScript issues | Red error messages |
| Network requests | F12 → Network tab | API/loading issues | Failed requests (red), slow responses |
| Application storage | F12 → Application tab | State/auth issues | Cookies, localStorage values |
| Console errors | F12 → Console tab | JavaScript issues | Red error messages, warnings, stack traces |
| Network requests | F12 → Network tab | API/loading issues | Failed requests (red), slow responses, payload |
| Application storage | F12 → Application tab | State/auth issues | Cookies, localStorage, sessionStorage values |
| Reproduce isolation | Change one variable at a time | Intermittent bugs | The triggering condition |
| Environment comparison | Test in different env | "Works for me" bugs | Environment-specific factors |
| Distributed tracing | Find trace ID in headers/logs | Microservice issues | Request flow across services, latency breakdown |
| Error tracking | Check Sentry/Rollbar dashboard | Production bugs | Stack traces, affected user count, frequency |
| Feature flag state | Check flag dashboard or API | Flag-related bugs | Current flag value, targeting rules |

**Warning:** Document your investigation steps—they become part of the bug report.

**Mini-Drill:** Investigate why this user can't complete checkout:
- 1 defensive testing pattern
- 1 professional habit
- 1 risk-based decision pattern (from Analytical Thinking)
- **1 modern practice pattern (e.g., shift-left, risk-based)**
- **1 modern practice pattern (e.g., shift-left, risk-based, feature flags, contract testing)**

Format as a scannable reference card for quick lookup during testing.


**Modern Practice Check:**
- "How does this approach support shift-left testing?"
- "How would you adapt this for continuous testing in CI/CD?"
- "What oracle types would you use to validate this?"
- "How would feature flags affect your test approach?"

**You're ready for the next lesson when:**
- [ ] You can apply the key pattern without looking
- [ ] You can explain WHY it works (not just HOW to do it)
- [ ] You know at least 2 situations where this pattern doesn't apply
- [ ] You can decompose a new feature into testable areas
- [ ] You're using professional documentation habits automatically
- [ ] You can identify appropriate test oracles for the scenario
- [ ] You understand when to use pairwise vs. exhaustive testing

---

## FINAL CHECKS (apply to every lesson)
- Micro-Execution Drills: 4 short drills with model solutions.
- Deep Dive: How it works + Mental model + When it breaks + Other contexts + Efficiency.
- Collocations: 3 types (documentation, approaches, tools).
- Investigation Toolkit: 5 techniques with usage guidance.
- Investigation Toolkit: 8 techniques with usage guidance (including observability tools).
- Bug Triage Toolkit: 6-7 classification strategies.
- Professional Habits: documentation + communication + time management + warnings.
- Mini-Project: realistic exercise with documentation, defensive testing, and analytical decomposition.
