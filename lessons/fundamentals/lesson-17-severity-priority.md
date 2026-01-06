# Lesson 17: Severity vs Priority: Classification Systems

## Module F4: Bug Fundamentals | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Distinguish between severity and priority
- Classify bugs using severity levels correctly
- Assign priority based on business context
- Navigate the severity-priority matrix

---

## Pattern: Severity vs Priority Framework

```
Severity vs Priority:
├── SEVERITY (Impact): How bad is the bug?
│   └── Determined by: Technical impact, user impact
│
├── PRIORITY (Urgency): How soon should we fix it?
│   └── Determined by: Business needs, deadlines, risk
│
└── KEY INSIGHT: A bug can be high severity but low priority
    (and vice versa)
```

---

## Core Concepts

### Severity: The Impact Scale

```
Severity Levels:
├── CRITICAL (S1)
│   ├── System unusable, crashes, data loss
│   ├── Security breach, production down
│   └── No workaround available
│
├── HIGH (S2)
│   ├── Major feature broken
│   ├── Significant user impact
│   └── No reasonable workaround
│
├── MEDIUM (S3)
│   ├── Feature impaired but usable
│   ├── Moderate user impact
│   └── Workaround exists
│
└── LOW (S4)
    ├── Minor issue, cosmetic
    ├── Edge case only
    └── Easy workaround or minimal impact
```

### Priority: The Urgency Scale

```
Priority Levels:
├── P1 (Fix Immediately)
│   ├── Blocking release or production
│   ├── Affecting many users now
│   └── Regulatory/compliance deadline
│
├── P2 (Fix This Release)
│   ├── Should be in current release
│   ├── Important for launch
│   └── Customer-facing impact
│
├── P3 (Fix Next Sprint)
│   ├── Can wait for next cycle
│   ├── Not blocking anything
│   └── Improvement needed
│
└── P4 (Fix When Possible)
    ├── Nice to have
    ├── Technical debt
    └── Backlog material
```

### Why They're Different

| Aspect | Severity | Priority |
|--------|----------|----------|
| **Who decides** | QA/Technical assessment | Product Owner/Business |
| **Based on** | Technical impact | Business needs |
| **Changes?** | Usually fixed | Can change with context |
| **Question** | "How bad is it?" | "When to fix it?" |

**Example of difference:**
- **High Severity, Low Priority:** Security bug in admin-only feature that 3 people use
- **Low Severity, High Priority:** Typo in company name on homepage (embarrassing!)

---

## Analytical Thinking Framework

### Severity Classification Matrix

| Criteria | Critical | High | Medium | Low |
|----------|----------|------|--------|-----|
| **System Impact** | Crash/Down | Major feature broken | Feature impaired | Cosmetic |
| **Data Impact** | Data loss/corruption | Wrong data | Display issue | Formatting |
| **User Impact** | All users affected | Many users blocked | Some users inconvenienced | Few users notice |
| **Workaround** | None | Difficult/unreliable | Available | Easy |
| **Security** | Breach/Exploit | Vulnerability | Weakness | Info disclosure |

### Priority Decision Factors

```
Priority Determination:
├── BUSINESS IMPACT:
│   ├── Revenue affected?
│   ├── Customer-facing?
│   └── Legal/compliance?
│
├── TIMING:
│   ├── Blocking release?
│   ├── Deadline approaching?
│   └── Marketing commitment?
│
├── SCOPE:
│   ├── How many users affected?
│   ├── How often encountered?
│   └── Critical path?
│
└── ALTERNATIVES:
    ├── Workaround quality?
    ├── Can we delay?
    └── Dependencies?
```

---

## Micro-Execution Drills

### Drill 1: Classify Severity (3 minutes)

Assign severity (Critical/High/Medium/Low):

| Bug Description | Severity |
|-----------------|----------|
| App crashes when uploading any file | ? |
| Logout button missing on settings page | ? |
| Date displays as MM/DD instead of DD/MM for UK users | ? |
| SQL injection vulnerability in login form | ? |
| Footer link color slightly off from design spec | ? |

**Model Solution:**
| Bug | Severity | Reasoning |
|-----|----------|-----------|
| App crashes uploading any file | Critical | System crash, core feature broken |
| Logout button missing | High | Security impact, no workaround |
| Date format wrong for UK | Medium | Incorrect but usable, workaround exists |
| SQL injection vulnerability | Critical | Security breach possible |
| Footer link color off | Low | Cosmetic, minimal impact |

### Drill 2: Assign Priority (3 minutes)

Given severity, assign priority based on context:

| Bug | Severity | Context | Priority |
|-----|----------|---------|----------|
| Search broken | High | Feature launch tomorrow | ? |
| Admin typo | Low | CEO presenting to investors today | ? |
| Mobile crash | Critical | 80% users are mobile | ? |
| Print bug | High | No one uses print feature | ? |

**Model Solution:**
| Bug | Severity | Context | Priority | Reasoning |
|-----|----------|---------|----------|-----------|
| Search broken | High | Launch tomorrow | P1 | Blocking release |
| Admin typo | Low | CEO presenting today | P1 | Business visibility |
| Mobile crash | Critical | 80% mobile users | P1 | Massive user impact |
| Print bug | High | No one uses print | P3/P4 | Low business impact |

### Drill 3: Severity-Priority Matrix (3 minutes)

Fill in typical priority for each severity:

| | High Priority | Low Priority |
|---|---------------|--------------|
| **High Severity** | Example: ? | Example: ? |
| **Low Severity** | Example: ? | Example: ? |

**Model Solution:**
| | High Priority | Low Priority |
|---|---------------|--------------|
| **High Severity** | Login broken before launch (Fix now!) | Legacy feature crash (Few users affected) |
| **Low Severity** | Typo on homepage (Embarrassing!) | Icon slightly misaligned (Backlog) |

### Drill 4: Defend Your Classification (4 minutes)

Bug: "Export to PDF takes 30 seconds for a 10-page report"

Provide your classification and justification:

**Model Solution:**
```
Severity Assessment: Medium

Reasoning:
├── System Impact: Feature works but slowly
├── Data Impact: None - data is correct
├── User Impact: Users inconvenienced, not blocked
├── Workaround: Wait or use Excel export
└── Conclusion: Feature impaired but usable = Medium

Priority Assessment: P2 or P3 (context-dependent)

If P2:
├── Export is core feature
├── Customer complaints increasing
└── Competitor does this in 5 seconds

If P3:
├── Few users export frequently
├── 30 seconds is acceptable for 10 pages
└── Other higher-priority work exists

Recommendation: P2 if customer-facing, P3 if internal tool
```

---

## Deep Dive: The Severity-Priority Matrix

### Full Matrix with Examples

```
┌─────────────────────────────────────────────────────────────────────┐
│                          PRIORITY                                   │
│            P1 (Immediate)  P2 (This Release)  P3 (Next)  P4 (Later)│
├─────────────────────────────────────────────────────────────────────┤
│ Critical  │ URGENT: Stop   │ URGENT: This    │ Unusual   │ Very    │
│ (S1)      │ everything,    │ sprint for sure │ combo     │ unusual │
│           │ hotfix now     │                 │           │         │
├───────────│────────────────│─────────────────│───────────│─────────┤
│ High      │ High impact    │ Standard high   │ Contained │ Low     │
│ (S2)      │ issue, fix     │ priority bug    │ impact    │ impact  │
│           │ ASAP           │                 │           │         │
├───────────│────────────────│─────────────────│───────────│─────────┤
│ Medium    │ Business       │ Standard        │ Normal    │ Backlog │
│ (S3)      │ critical       │ medium bug      │ backlog   │         │
│           │ context        │                 │           │         │
├───────────│────────────────│─────────────────│───────────│─────────┤
│ Low       │ Embarrassment  │ Quick wins      │ Normal    │ Nice to │
│ (S4)      │ or visibility  │ if easy         │ backlog   │ have    │
└─────────────────────────────────────────────────────────────────────┘
```

### When Severity ≠ Priority

| Scenario | Severity | Priority | Why Different |
|----------|----------|----------|---------------|
| Security hole in deprecated feature | Critical | P3 | No users access it |
| CEO's name misspelled | Low | P1 | Business embarrassment |
| Crash in beta feature | Critical | P2 | Not released yet |
| Slow internal tool | Medium | P4 | Internal only, users cope |

### Common Classification Mistakes

```
Mistake: Everything is P1
└── Problem: If everything is urgent, nothing is urgent

Mistake: Severity = Priority
└── Problem: Ignores business context

Mistake: Only looking at technical impact
└── Problem: Misses business and user impact

Mistake: Developer assigns priority
└── Problem: Business should prioritize

Mistake: Priority never changes
└── Problem: Context changes (launch dates, etc.)
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Impact analysis | Assess user/business impact | Severity assignment | Who's affected, how badly |
| Workaround test | Verify workaround exists | Severity mitigation | Usable alternative |
| Stakeholder input | Ask PO about priority | Priority assignment | Business context |
| Historical reference | Check similar past bugs | Consistency | How we classified before |
| Triage meeting | Team reviews classifications | Disputes | Consensus |

---

## Professional Habits

### Documentation
- Document reasoning for non-obvious classifications
- Note if priority might change with context
- Link related bugs that affect classification

### Communication
- Present severity as your assessment
- Let product owner confirm/adjust priority
- Explain disagreements professionally

### Time Management
- Don't over-debate classifications
- Use triage meetings for disputes
- Re-evaluate priority if context changes

### Warning: Classification Inflation
Avoid marking everything as Critical/P1:
- Reduces credibility
- Causes real urgent issues to be overlooked
- Creates "boy who cried wolf" effect

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  SEVERITY VS PRIORITY QUICK REFERENCE                       │
├─────────────────────────────────────────────────────────────┤
│  SEVERITY (Impact - QA decides)                             │
│  • Critical: System down, data loss, security breach        │
│  • High: Major feature broken, no workaround                │
│  • Medium: Feature impaired, workaround exists              │
│  • Low: Minor/cosmetic, easy workaround                     │
├─────────────────────────────────────────────────────────────┤
│  PRIORITY (Urgency - Business decides)                      │
│  • P1: Fix now, blocking production/release                 │
│  • P2: Fix this release                                     │
│  • P3: Fix next sprint                                      │
│  • P4: Fix when possible                                    │
├─────────────────────────────────────────────────────────────┤
│  KEY DIFFERENCE                                             │
│  • Severity = How bad (technical)                           │
│  • Priority = When to fix (business)                        │
│  • They're independent! High severity ≠ High priority       │
├─────────────────────────────────────────────────────────────┤
│  EXAMPLES                                                   │
│  • High Severity + Low Priority: Crash in unused feature    │
│  • Low Severity + High Priority: Typo visible to CEO        │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can distinguish severity from priority
- [ ] You can classify severity based on impact criteria
- [ ] You understand priority is business-driven
- [ ] You can explain why they might differ
- [ ] You can use the severity-priority matrix
- [ ] You avoid classification inflation

---

## Mini-Project: Bug Classification Exercise

**Scenario:** You found 6 bugs. Classify each with severity, priority, and justification.

| Bug | Your Severity | Your Priority | Justification |
|-----|---------------|---------------|---------------|
| 1. Checkout button doesn't work on Safari | | | |
| 2. User avatars don't load (placeholder shows) | | | |
| 3. Password can be set to "123" (no rules enforced) | | | |
| 4. "Contact Us" email is wrong on footer | | | |
| 5. App crashes when rotating device during video | | | |
| 6. Search doesn't find items with accents (café→not found) | | | |

**Additional context:**
- Product launches in 2 weeks
- 30% of users are on Safari
- Password rules are regulatory requirement
- Video feature is in beta (5% of users)

**Time:** 20 minutes

---

## Next Lesson Preview

**Lesson 18: Steps to Reproduce: The STR Format**

You'll master the art of reproducible bug reports:
- Writing clear, numbered steps
- Handling intermittent bugs
- Minimum reproducible examples
- Common STR mistakes

---

*Module F4: Bug Fundamentals | Lesson 17 of 5 | Foundations Level*
