# Lesson 5: Quality Attributes: Functional vs Non-Functional

## Module F1: Testing Basics | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Distinguish between functional and non-functional requirements
- Identify key quality attributes (performance, security, usability, etc.)
- Understand how to test non-functional requirements
- Apply appropriate oracles for quality attribute testing

---

## Pattern: Quality Attributes Framework

```
Quality Attributes:
├── FUNCTIONAL (What it does)
│   ├── Features work correctly
│   ├── Business rules enforced
│   ├── Data processed accurately
│   └── Workflows complete successfully
│
└── NON-FUNCTIONAL (How well it does it)
    ├── Performance: Speed and responsiveness
    ├── Security: Protection from threats
    ├── Usability: Ease of use
    ├── Reliability: Consistent operation
    ├── Scalability: Handles growth
    ├── Accessibility: Usable by all
    ├── Maintainability: Easy to modify
    └── Portability: Works across platforms
```

---

## Core Concepts

### Functional Requirements

**Definition:** What the system should DO

```
Functional Requirement Examples:
├── "User can create an account with email and password"
├── "System calculates tax based on shipping address"
├── "Admin can export reports as CSV"
├── "Search returns relevant results within 3 seconds"
│   └── Note: "within 3 seconds" is a non-functional aspect
└── "System sends confirmation email after purchase"
```

**Testing approach:** Verify expected behavior against specifications

### Non-Functional Requirements (NFRs)

**Definition:** HOW WELL the system performs its functions

```
Non-Functional Requirement Examples:
├── "Page load time < 2 seconds"
├── "System available 99.9% of the time"
├── "Support 10,000 concurrent users"
├── "Pass WCAG 2.1 AA accessibility standards"
└── "Encrypt all data at rest and in transit"
```

**Testing approach:** Measure, benchmark, and validate against criteria

### The Quality Attributes Catalog

| Attribute | Definition | Measurement | Example NFR |
|-----------|------------|-------------|-------------|
| **Performance** | Speed and responsiveness | Response time, throughput | API < 200ms |
| **Security** | Protection from threats | Vulnerabilities, compliance | No OWASP Top 10 issues |
| **Usability** | Ease of use | Task completion, satisfaction | Users complete task in < 5 clicks |
| **Reliability** | Consistent operation | Uptime, MTBF | 99.9% availability |
| **Scalability** | Handle growth | Users, data, transactions | Support 100K users |
| **Accessibility** | Usable by all | WCAG compliance | WCAG 2.1 AA |
| **Maintainability** | Easy to modify | Code complexity, test coverage | 80% test coverage |
| **Portability** | Cross-platform | Environments supported | Works on Chrome, Firefox, Safari |

---

## Analytical Thinking Framework

### Functional vs Non-Functional Decision Tree

```
Is this requirement about...
│
├── WHAT the system does?
│   └── FUNCTIONAL
│   Examples:
│   ├── "User can log in"
│   ├── "System sends email"
│   └── "Report shows sales data"
│
└── HOW WELL the system does it?
    └── NON-FUNCTIONAL
    Examples:
    ├── "Login completes in < 1 second"
    ├── "Email delivered within 5 minutes"
    └── "Report loads for 1M records"
```

### Oracle Selection for Quality Attributes

| Attribute | Primary Oracle | Secondary Oracle |
|-----------|----------------|------------------|
| Performance | Statistical | Specification |
| Security | Regulatory | Specification |
| Usability | User Expectation | Comparable Product |
| Reliability | Consistency | Statistical |
| Accessibility | Regulatory | Specification |
| Portability | Consistency | Comparable Product |

### Risk Assessment by Attribute

| Attribute | High Risk If... | Testing Priority |
|-----------|-----------------|------------------|
| Performance | User-facing, high traffic | High |
| Security | Handles sensitive data, money | Critical |
| Usability | Consumer product, first-time users | High |
| Reliability | Business-critical, 24/7 | Critical |
| Accessibility | Public sector, large user base | High |

---

## Micro-Execution Drills

### Drill 1: Classify Requirements (3 minutes)

Functional (F) or Non-Functional (NF)?

| Requirement | F/NF |
|-------------|------|
| User can reset password via email | ? |
| Password reset page loads in under 2 seconds | ? |
| System supports 500 concurrent password resets | ? |
| Password must be at least 8 characters | ? |
| Password field masks characters for security | ? |

**Model Solution:**
| Requirement | F/NF | Reasoning |
|-------------|------|-----------|
| User can reset password via email | F | What system does |
| Password reset page loads in under 2 seconds | NF | Performance (how fast) |
| System supports 500 concurrent password resets | NF | Scalability (how many) |
| Password must be at least 8 characters | F | Validation rule (what system does) |
| Password field masks characters for security | F | Feature behavior (what system does) |

### Drill 2: Identify Quality Attribute (2 minutes)

Which quality attribute does each NFR address?

| NFR | Attribute |
|-----|-----------|
| "System handles 50,000 orders per hour" | ? |
| "Blind users can navigate with screen reader" | ? |
| "Data encrypted with AES-256" | ? |
| "Average response time < 500ms" | ? |
| "Works on IE11, Chrome, Firefox, Safari" | ? |

**Model Solution:**
| NFR | Attribute |
|-----|-----------|
| "System handles 50,000 orders per hour" | Scalability |
| "Blind users can navigate with screen reader" | Accessibility |
| "Data encrypted with AES-256" | Security |
| "Average response time < 500ms" | Performance |
| "Works on IE11, Chrome, Firefox, Safari" | Portability |

### Drill 3: Write NFRs from Vague Requirements (3 minutes)

Convert vague requirements to measurable NFRs:

| Vague | Measurable NFR |
|-------|----------------|
| "System should be fast" | ? |
| "Application must be secure" | ? |
| "Interface should be user-friendly" | ? |

**Model Solution:**
| Vague | Measurable NFR |
|-------|----------------|
| "System should be fast" | "Page load time < 2 seconds for 95th percentile users" |
| "Application must be secure" | "Pass OWASP Top 10 security assessment with no critical findings" |
| "Interface should be user-friendly" | "New users complete core task within 3 minutes without help" |

### Drill 4: Select Oracle (2 minutes)

Which oracle would you use to test each NFR?

| NFR | Oracle |
|-----|--------|
| "99.9% uptime over 30 days" | ? |
| "Meets GDPR requirements" | ? |
| "Users rate satisfaction 4/5 or higher" | ? |
| "Same performance in staging and production" | ? |

**Model Solution:**
| NFR | Oracle | Reasoning |
|-----|--------|-----------|
| "99.9% uptime over 30 days" | Statistical | Measuring distribution over time |
| "Meets GDPR requirements" | Regulatory | Legal compliance requirements |
| "Users rate satisfaction 4/5 or higher" | User Expectation | User feedback defines success |
| "Same performance in staging and production" | Consistency | Comparing across environments |

---

## Deep Dive: Testing Quality Attributes

### Performance Testing Basics

```
Performance Testing Types:
├── LOAD Testing: Normal expected load
│   └── "Can system handle 1,000 concurrent users?"
│
├── STRESS Testing: Beyond normal limits
│   └── "What happens at 5,000 concurrent users?"
│
├── SPIKE Testing: Sudden load increase
│   └── "How does system handle Black Friday traffic spike?"
│
├── ENDURANCE Testing: Sustained load over time
│   └── "Memory leaks after 24 hours of operation?"
│
└── SCALABILITY Testing: Increasing load increments
    └── "At what point does performance degrade?"
```

**Manual QA role:** Observe performance, report issues, validate fixes, document findings

### Security Testing Basics

```
Security Testing Areas:
├── AUTHENTICATION: Can I prove who I am?
│   └── Login, MFA, session management
│
├── AUTHORIZATION: Can I access what I should?
│   └── Role-based access, permissions
│
├── DATA PROTECTION: Is data safe?
│   └── Encryption, masking, storage
│
├── INPUT VALIDATION: Are inputs sanitized?
│   └── SQL injection, XSS prevention
│
└── AUDIT: Can we track what happened?
    └── Logging, monitoring, alerts
```

**Manual QA role:** Execute security checklists, test access controls, verify error handling

### Usability Testing Basics

```
Usability Testing Methods:
├── HEURISTIC EVALUATION: Expert review against principles
│   └── Nielsen's 10 heuristics
│
├── TASK ANALYSIS: Can users complete tasks?
│   └── Success rate, time to complete
│
├── USER OBSERVATION: Watch real users
│   └── Where do they struggle?
│
└── SURVEYS: Ask users about experience
    └── SUS score, satisfaction ratings
```

**Manual QA role:** Primary tester, identify usability issues, advocate for users

### Accessibility Testing Basics

```
Accessibility Testing (WCAG):
├── PERCEIVABLE: Can users perceive content?
│   ├── Alt text for images
│   ├── Captions for video
│   └── Sufficient color contrast
│
├── OPERABLE: Can users operate the UI?
│   ├── Keyboard navigation
│   ├── No time limits (or adjustable)
│   └── No seizure-inducing content
│
├── UNDERSTANDABLE: Can users understand?
│   ├── Clear language
│   ├── Predictable navigation
│   └── Error prevention and recovery
│
└── ROBUST: Does it work with assistive tech?
    ├── Screen reader compatible
    └── Valid HTML/ARIA
```

**Manual QA role:** Test with assistive technology, validate compliance, report issues

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Browser DevTools | Performance tab, Lighthouse | Performance, accessibility | Load time, accessibility score |
| Network throttling | Simulate slow connections | Performance | Behavior under constraints |
| Screen reader testing | Use NVDA, VoiceOver | Accessibility | Navigation issues |
| Security headers check | Developer tools | Security | Missing headers |
| Keyboard-only navigation | Unplug mouse, use Tab/Enter | Accessibility | Trapped focus, missing indicators |

---

## Bug Triage: Quality Attribute Bugs

### Classifying NFR Bugs

| Bug Description | Quality Attribute | Severity Guidance |
|-----------------|-------------------|-------------------|
| Page takes 10 seconds to load | Performance | High if user-facing |
| Unauthorized user sees admin data | Security | Critical |
| Button has no visible focus state | Accessibility | Medium |
| System crashes at 500 users | Scalability | High |
| Confusing error message | Usability | Medium |

### NFR Bug Report Template

```
NFR Bug Report:
├── Title: [Attribute] - [Issue] under [Condition]
├── Quality Attribute: [Performance/Security/etc.]
├── Requirement Reference: [NFR ID or description]
├── Observed Value: [What you measured]
├── Expected Value: [What NFR specifies]
├── Environment: [Load, config, data size]
├── Evidence: [Screenshots, metrics, logs]
└── Impact: [User/business impact]
```

Example:
```
Title: Performance - Search takes 8 seconds for common queries
Quality Attribute: Performance
Requirement Reference: NFR-12 "Search < 2 seconds"
Observed Value: 8.2 seconds average
Expected Value: < 2 seconds
Environment: 100 concurrent users, staging
Evidence: [Screenshot of network timing]
Impact: Users abandon search, support tickets increasing
```

---

## Professional Habits

### Documentation
- Always capture NFRs during requirements review
- Document performance baselines before changes
- Record accessibility audit results

### Communication
- Advocate for NFR testing time in planning
- Report NFR bugs with measurements, not opinions
- Translate technical NFRs for business stakeholders

### Time Management
- Schedule NFR testing (often forgotten)
- Use automation for performance testing
- Prioritize accessibility testing for public features

### Warning: NFR Afterthought
NFRs are often ignored until production problems occur. Advocate for NFR definition early and testing throughout.

---

## Modern Practice: NFRs in CI/CD

```
Automated NFR Checks in Pipeline:
├── Performance:
│   ├── Response time thresholds in tests
│   └── Lighthouse performance score gate
│
├── Security:
│   ├── SAST (static analysis) scans
│   └── Dependency vulnerability checks
│
├── Accessibility:
│   ├── Automated axe-core checks
│   └── Lighthouse accessibility score gate
│
└── Code Quality:
    ├── Test coverage thresholds
    └── Code complexity limits
```

### Shift-Left for NFRs
- Define NFRs in user story acceptance criteria
- Include NFR testing in Definition of Done
- Automate NFR checks where possible

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  QUALITY ATTRIBUTES QUICK REFERENCE                         │
├─────────────────────────────────────────────────────────────┤
│  FUNCTIONAL: What the system DOES                           │
│  NON-FUNCTIONAL: How WELL it does it                        │
├─────────────────────────────────────────────────────────────┤
│  KEY ATTRIBUTES                                             │
│  • Performance: Speed, response time                        │
│  • Security: Protection, compliance                         │
│  • Usability: Ease of use, satisfaction                     │
│  • Reliability: Uptime, consistency                         │
│  • Accessibility: WCAG, assistive tech                      │
│  • Scalability: Growth capacity                             │
│  • Portability: Cross-platform                              │
├─────────────────────────────────────────────────────────────┤
│  MAKING NFRs TESTABLE                                       │
│  • Bad: "System should be fast"                             │
│  • Good: "95th percentile response < 2 seconds"             │
├─────────────────────────────────────────────────────────────┤
│  ORACLES FOR NFRs                                           │
│  • Performance: Statistical (thresholds)                    │
│  • Security: Regulatory (OWASP, compliance)                 │
│  • Accessibility: Regulatory (WCAG)                         │
│  • Usability: User Expectation                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can distinguish functional from non-functional requirements
- [ ] You can identify the quality attribute for any NFR
- [ ] You can convert vague requirements to measurable NFRs
- [ ] You understand basic testing approaches for each attribute
- [ ] You can select appropriate oracles for NFR testing
- [ ] You know where manual QA adds value in NFR testing

---

## Mini-Project: Quality Attribute Analysis

**Scenario:** You're reviewing requirements for a new banking mobile app.

**Task:**
1. For each quality attribute below, write one measurable NFR:
   - Performance
   - Security
   - Accessibility
   - Usability

2. For each NFR you wrote:
   - Identify the oracle you would use
   - Describe how you would test it manually
   - Note one risk if this NFR is not met

3. Prioritize your 4 NFRs from most to least critical for a banking app

**Deliverable:** Quality attribute matrix (1 page)

**Time:** 25 minutes

---

## Module F1 Complete!

**Congratulations!** You've completed Module F1: Testing Basics.

**What you learned:**
- Testing purpose, types, and mindset
- QA terminology and test artifacts
- The testing pyramid and its levels
- Formal test levels and their relationships
- Functional vs. non-functional quality attributes

**Next:** Module F2: Test Case Design

---

## Next Lesson Preview

**Lesson 6: Test Case Anatomy: Structure & Components**

You'll learn how to write professional test cases:
- Test case structure and components
- Writing clear preconditions and steps
- Defining expected results
- Incorporating test oracles

---

*Module F1: Testing Basics | Lesson 5 of 5 | Foundations Level*
