# Lesson 15: Oracle Selection: Matching Oracle to Context

## Module F3: Test Oracles | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Select the optimal oracle for any testing scenario
- Combine multiple oracles for comprehensive verification
- Assess oracle strength and reliability
- Handle situations where no clear oracle exists

---

## Pattern: Oracle Selection Framework

```
Oracle Selection Decision Tree:
│
├── What kind of feature am I testing?
│   ├── New feature → Specification + User Expectation
│   ├── Bug fix → Historical + Consistency
│   ├── UI/UX → Comparable Product + User Expectation
│   ├── Data processing → Consistency + Statistical
│   ├── Security → Regulatory + Specification
│   └── Performance → Statistical + Historical
│
└── What oracle sources are available?
    ├── Documentation → Specification
    ├── Previous version → Historical/Consistency
    ├── Similar products → Comparable
    ├── Testing principles → Heuristic
    └── Common sense → User Expectation
```

---

## Core Concepts

### The Eight Oracle Types (Review)

| Oracle Type | Definition | When to Use |
|-------------|------------|-------------|
| **Specification** | Compare to documented requirements | Feature verification, acceptance |
| **Consistency** | Same input → same output | Regression, data integrity |
| **Comparable** | Compare to similar products | UX, industry standards |
| **Historical** | Compare to previous version | Upgrades, migrations |
| **Heuristic** | Apply testing principles | Exploratory, edge cases |
| **User Expectation** | What reasonable users expect | Usability, common sense |
| **Statistical** | Expect distribution patterns | Performance, analytics |
| **Regulatory** | Legal/compliance requirements | Security, accessibility |

### Oracle Strength Assessment

```
Oracle Strength Factors:
├── OBJECTIVITY: How measurable is the oracle?
│   ├── High: "Response time < 200ms"
│   └── Low: "Should feel fast"
│
├── RELIABILITY: How trustworthy is the source?
│   ├── High: Verified, up-to-date specification
│   └── Low: Outdated document, single competitor
│
├── COMPLETENESS: Does it cover the test scenario?
│   ├── High: Explicit requirement for this case
│   └── Low: General principle, no specific guidance
│
└── VERIFIABILITY: Can others reach same conclusion?
    ├── High: Clear criteria, measurable outcome
    └── Low: Subjective interpretation required
```

### Oracle Reliability Matrix

| Oracle Type | Objectivity | Reliability | Completeness | Verifiability |
|-------------|-------------|-------------|--------------|---------------|
| Specification | High | Medium* | Medium | High |
| Consistency | High | High | Medium | High |
| Comparable | Medium | Medium | Low | Medium |
| Historical | High | Medium* | High | High |
| Heuristic | Low | Medium | Low | Medium |
| User Expectation | Low | Low | Low | Low |
| Statistical | High | High | Medium | High |
| Regulatory | High | High | High | High |

*Depends on spec quality / version accuracy

---

## Analytical Thinking Framework

### Context-Based Oracle Selection

```
Selection by Testing Context:

NEW FEATURE TESTING:
├── Primary: Specification (acceptance criteria)
├── Secondary: User Expectation (UX concerns)
└── Tertiary: Comparable (industry patterns)

REGRESSION TESTING:
├── Primary: Consistency (same behavior)
├── Secondary: Historical (previous version)
└── Tertiary: Specification (still meets requirements)

BUG FIX VERIFICATION:
├── Primary: Specification (correct behavior)
├── Secondary: Historical (worked before bug)
└── Tertiary: Consistency (fix doesn't break other things)

EXPLORATORY TESTING:
├── Primary: Heuristic (testing principles)
├── Secondary: User Expectation (usability)
└── Tertiary: Comparable (expected patterns)

PERFORMANCE TESTING:
├── Primary: Statistical (percentiles, thresholds)
├── Secondary: Historical (baseline comparison)
└── Tertiary: Specification (NFRs)

SECURITY TESTING:
├── Primary: Regulatory (OWASP, compliance)
├── Secondary: Specification (security requirements)
└── Tertiary: Heuristic (attack patterns)
```

### Combining Multiple Oracles

```
Multi-Oracle Verification:

Example: Testing "Password Change" feature

Oracle 1 - Specification:
└── "Password must be 8+ chars with uppercase, number, symbol"

Oracle 2 - User Expectation:
└── "Users expect confirmation message after change"

Oracle 3 - Consistency:
└── "Can log in with new password, old password fails"

Oracle 4 - Comparable:
└── "Industry standard: require current password first"

Combined Test:
├── Verify validation rules (Specification)
├── Verify confirmation displayed (User Expectation)
├── Verify login behavior changes (Consistency)
└── Verify secure flow pattern (Comparable)
```

---

## Micro-Execution Drills

### Drill 1: Select Primary Oracle (3 minutes)

Choose the best primary oracle for each scenario:

| Scenario | Best Oracle |
|----------|-------------|
| Testing GDPR data export feature | ? |
| Checking API performance after deployment | ? |
| Exploring a new file upload feature | ? |
| Verifying bug fix for login issue | ? |
| Testing checkout UX for first time | ? |

**Model Solution:**
| Scenario | Best Oracle | Reasoning |
|----------|-------------|-----------|
| GDPR data export | Regulatory | Legal compliance requirement |
| API performance after deployment | Historical + Statistical | Compare to baseline |
| Exploring file upload | Heuristic | No spec, discovering behavior |
| Bug fix verification | Historical | Should work like before bug |
| Checkout UX | Comparable + User Expectation | UX validation, no specific spec |

### Drill 2: Multi-Oracle Test Design (4 minutes)

Design a test using 3 different oracles for: "User Profile Update"

**Model Solution:**
```
Feature: User Profile Update

TEST: Update user email address

ORACLE 1 - Specification:
├── Source: User Management spec v2.1
├── Statement: "Users can update email after verification"
├── Verification: Verify email change requires verification link
└── Test: Change email → Verify link sent → Click link → Email updated

ORACLE 2 - Consistency:
├── Source: System behavior consistency
├── Statement: "Profile data reflects saved changes immediately"
├── Verification: Refresh page, email shows new value
└── Test: Save email → Refresh → Verify displayed email is new

ORACLE 3 - User Expectation:
├── Source: UX principles
├── Statement: "Users expect feedback on successful action"
├── Verification: Success message displayed
└── Test: Complete update → Verify "Profile updated" message appears
```

### Drill 3: Oracle Strength Analysis (3 minutes)

Rate oracle strength for this bug report:

> "The export feature is too slow."

| Factor | Rating | Improvement |
|--------|--------|-------------|
| Objectivity | ? | ? |
| Reliability | ? | ? |
| Completeness | ? | ? |
| Verifiability | ? | ? |

**Model Solution:**
| Factor | Rating | Improvement |
|--------|--------|-------------|
| Objectivity | Low - "too slow" is subjective | "Export takes 45 seconds for 1000 records; spec says < 10 seconds" |
| Reliability | Low - no source cited | Reference NFR-Performance-12 |
| Completeness | Medium - scenario unclear | "Exporting 1000 user records as CSV" |
| Verifiability | Low - others may disagree | "Measured: 45s. Threshold: 10s. Exceeds by 35s." |

### Drill 4: No Oracle Situation (4 minutes)

**Scenario:** You're testing a brand new AI recommendation feature with:
- No specification
- No previous version
- No comparable product (novel feature)
- No regulatory requirements

What do you do?

**Model Solution:**
```
Strategy for Missing Explicit Oracles:

STEP 1: Apply Heuristic Oracle
├── CRUD: Can I create, view, modify, remove recommendations?
├── Input variation: Different user types, content, preferences
├── Boundaries: Min/max recommendations, empty state
└── Interruption: What if process is interrupted?

STEP 2: Apply User Expectation Oracle
├── Relevance: Recommendations should relate to user history
├── Feedback: User should know why item is recommended
├── Control: User should be able to dismiss/improve
└── Consistency: Same user → generally similar recommendations

STEP 3: Define Oracle with Stakeholders
├── Ask PM: "What makes a 'good' recommendation?"
├── Document answers as informal specification
└── Use these criteria as oracle

STEP 4: Statistical Oracle (emergent)
├── Track click-through rates on recommendations
├── Compare A/B variants
└── Measure user engagement

Document: "Oracle was established through stakeholder consultation
because no formal specification exists. Key criteria: [list criteria]"
```

---

## Deep Dive: Oracle Conflicts and Resolution

### When Oracles Disagree

```
Conflict Example:
├── Specification: "Button should be red (#FF0000)"
├── Comparable: "Industry standard is green for success actions"
├── User Expectation: "Green means go, red means stop/error"

Conflict Resolution Process:
├── 1. Document the conflict
├── 2. Identify which oracle is stronger for this context
├── 3. Escalate to product owner
├── 4. Document decision
└── 5. Update oracle (spec or interpretation)
```

### Oracle Priority When Conflicting

```
General Priority (context-dependent):
1. REGULATORY: Legal requirements trump all
2. SPECIFICATION: Documented requirements are authoritative
3. CONSISTENCY: Don't break what works
4. USER EXPECTATION: Users matter
5. COMPARABLE: Industry norms
6. HEURISTIC: Testing principles
```

### Documenting Oracle Decisions

```
Oracle Decision Record:
├── Feature: [Feature name]
├── Oracles Considered:
│   ├── Oracle 1: [Type] - [Finding]
│   └── Oracle 2: [Type] - [Finding]
├── Conflict: [Describe disagreement]
├── Resolution: [Which oracle wins, why]
├── Decided By: [Who made decision]
├── Date: [Decision date]
└── Follow-up: [Any actions needed]
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Oracle inventory | List all available oracle sources | Test planning | Available reference materials |
| Strength assessment | Rate oracle factors | Oracle selection | Weak oracles to strengthen |
| Conflict detection | Compare oracle findings | Multi-oracle testing | Disagreements |
| Stakeholder consultation | Ask for oracle when missing | No clear oracle | Implicit expectations |
| Oracle documentation | Record oracle decisions | Throughout testing | Consistent approach |

---

## Bug Triage: Oracle-Informed Classification

### Bug Classification by Oracle

| Primary Oracle | Bug Classification | Typical Priority |
|----------------|-------------------|------------------|
| Regulatory | Compliance violation | Critical |
| Specification | Requirement not met | High (if P1/P2 requirement) |
| Consistency | Regression | High |
| Historical | Regression/breaking change | High |
| User Expectation | UX issue | Medium |
| Comparable | Industry standard gap | Low-Medium |
| Heuristic | Edge case/robustness | Medium |
| Statistical | Performance issue | Depends on threshold |

### Bug Report Oracle Section

```
Bug Report Best Practice:

ORACLE DOCUMENTATION:
├── Primary Oracle: [Type]
│   ├── Source: [Document, version, section]
│   └── Statement: [What it says]
│
├── Supporting Oracle: [Type]
│   ├── Source: [Reference]
│   └── Statement: [What it says]
│
└── Oracle Strength:
    ├── Objectivity: [High/Medium/Low]
    ├── Reliability: [High/Medium/Low]
    └── Verifiability: [High/Medium/Low]
```

---

## Professional Habits

### Documentation
- Always document which oracle(s) you used
- Record oracle decisions for future reference
- Note oracle strength in bug reports

### Communication
- Communicate oracle selection during planning
- Flag weak oracles early
- Request clarification when oracles are ambiguous

### Time Management
- Select oracles before testing, not during
- Don't over-analyze oracle selection
- Use decision tree for quick selection

### Warning: Oracle Shopping
Don't select oracles to justify a predetermined conclusion. Choose the most appropriate oracle objectively, then follow where it leads.

---

## Modern Practice: Oracles in Automation

```
Automated Oracle Selection:

CONTRACT TESTS:
└── Oracle: API specification (OpenAPI/Swagger)

SNAPSHOT TESTS:
└── Oracle: Previous output (consistency)

VISUAL REGRESSION:
└── Oracle: Baseline screenshots (historical)

ACCESSIBILITY SCANS:
└── Oracle: WCAG standards (regulatory)

PROPERTY-BASED TESTS:
└── Oracle: Mathematical properties (heuristic)

PERFORMANCE TESTS:
└── Oracle: Thresholds from NFRs (specification + statistical)
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  ORACLE SELECTION QUICK REFERENCE                           │
├─────────────────────────────────────────────────────────────┤
│  SELECTION BY CONTEXT                                       │
│  • New feature → Specification + User Expectation           │
│  • Bug fix → Historical + Consistency                       │
│  • UI/UX → Comparable + User Expectation                   │
│  • Data processing → Consistency + Statistical              │
│  • Security → Regulatory + Specification                    │
│  • Performance → Statistical + Historical                   │
├─────────────────────────────────────────────────────────────┤
│  ORACLE STRENGTH FACTORS                                    │
│  • Objectivity: How measurable?                             │
│  • Reliability: How trustworthy?                            │
│  • Completeness: Does it cover this case?                   │
│  • Verifiability: Can others verify?                        │
├─────────────────────────────────────────────────────────────┤
│  CONFLICT PRIORITY                                          │
│  1. Regulatory (legal trumps all)                           │
│  2. Specification (documented requirements)                 │
│  3. Consistency (don't break what works)                    │
│  4. User Expectation (users matter)                         │
├─────────────────────────────────────────────────────────────┤
│  NO ORACLE?                                                 │
│  1. Apply heuristics                                        │
│  2. Define with stakeholders                                │
│  3. Document your interpretation                            │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can select appropriate oracles for any scenario
- [ ] You can combine multiple oracles effectively
- [ ] You can assess oracle strength
- [ ] You know how to handle oracle conflicts
- [ ] You can work without explicit oracles
- [ ] You can document oracle decisions professionally

---

## Module F3 Complete!

**Congratulations!** You've completed Module F3: Test Oracles.

**What you learned:**
- What test oracles are and why they matter
- Eight oracle types and when to use each
- How to select and combine oracles
- Handling subjective and missing oracles

**Next:** Module F4: Bug Fundamentals

---

## Next Lesson Preview

**Lesson 16: Bug Anatomy: Components of a Good Report**

You'll learn to write bug reports that get fixed:
- Essential components of a bug report
- Writing clear, actionable descriptions
- Capturing evidence effectively
- Avoiding common bug report mistakes

---

*Module F3: Test Oracles | Lesson 15 of 5 | Foundations Level*
