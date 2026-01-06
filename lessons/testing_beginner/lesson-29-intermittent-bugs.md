# Lesson 29: Intermittent Bugs: Documentation & Investigation

## Module 2: Bug Reporting Mastery | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Identify and document intermittent bugs properly
- Track reproduction rates and conditions systematically
- Investigate potential causes of intermittent behavior
- Communicate intermittent bug findings effectively
- Avoid dismissing or over-prioritizing inconsistent bugs

---

## Pattern: The Intermittent Bug Framework

```
Intermittent Bug Documentation Pattern:
├── REPRODUCTION RATE
│   └── X out of Y attempts (percentage)
├── CONDITIONS TESTED
│   ├── Different browsers
│   ├── Different times of day
│   ├── Different data states
│   ├── Different network conditions
│   ├── Different user accounts
│   └── After cache/cookie clear
├── HYPOTHESIS
│   ├── Timing/Race condition
│   ├── Caching issue
│   ├── External dependency
│   ├── Concurrency
│   └── Resource contention
├── EVIDENCE
│   ├── Success case (what worked)
│   ├── Failure case (what failed)
│   └── Diff (what's different)
└── INVESTIGATION STATUS
    ├── Workaround (if found)
    └── Suggested investigation areas
```

---

## Core Concepts

### What Makes a Bug Intermittent?

A bug is intermittent when:
- It doesn't happen every time
- Same steps produce different results
- You can't reliably predict when it will occur

> **Key Insight:** Intermittent bugs are often the most serious — they indicate timing, concurrency, or external dependency issues that can affect any user unpredictably.

### Common Causes of Intermittent Bugs

| Cause | Pattern | Investigation |
|-------|---------|---------------|
| **Race condition** | Fails when things happen in wrong order | Try different speeds, add delays |
| **Caching** | Works after cache clear, fails later | Test with cleared vs. populated cache |
| **Network timing** | Fails on slow networks | Test with throttling |
| **Server load** | Fails during busy times | Check time of failures |
| **External dependency** | Third-party service intermittent | Check external service status |
| **Concurrency** | Fails with multiple users/tabs | Test parallel operations |
| **Resource limits** | Fails when resources constrained | Monitor memory, connections |
| **State dependency** | Depends on previous actions | Test different state scenarios |

### The Reproduction Rate

Always quantify:
```
Good: "Fails 3 out of 10 attempts (30%)"
Bad: "Sometimes doesn't work"

Reproduction Rate Categories:
├── High (>50%): Often reproducible, easier to fix
├── Medium (10-50%): Needs investigation, track conditions
└── Low (<10%): Very difficult, may need extensive logging
```

---

## Analytical Thinking Framework

### Systematic Investigation Approach

```
Intermittent Bug Investigation Flow:
├── Step 1: CONFIRM it's intermittent
│   └── Attempt 10+ times, document each result
├── Step 2: VARY conditions systematically
│   ├── Change one variable at a time
│   └── Document what you changed
├── Step 3: IDENTIFY patterns
│   └── What's different between success/failure?
├── Step 4: FORM hypothesis
│   └── What could cause this pattern?
├── Step 5: TEST hypothesis
│   └── Can you increase/decrease failure rate?
└── Step 6: DOCUMENT everything
    └── Even failed investigations help
```

### Oracle Application for Intermittent Bugs

| Oracle | Intermittent Application |
|--------|-------------------------|
| **Consistency** | Same input should give same output — intermittent violates this |
| **Historical** | Did it used to be consistent? |
| **Statistical** | What's the expected failure rate? (Should be 0%) |

### Variable Isolation Matrix

| Variable | Test Approach |
|----------|---------------|
| Browser | Same steps, different browsers |
| Time | Same steps, different times of day |
| Network | Same steps, throttled vs fast |
| Cache | Same steps, cleared vs populated |
| User account | Same steps, different users |
| Data | Same steps, different test data |
| Sequence | Same steps, different prior actions |

---

## Micro-Execution Drills

### Drill 1: Calculate Reproduction Rate (2 minutes)

You tested a checkout flow 15 times:
- Success: 9 times
- Failure: 6 times

Calculate and categorize the reproduction rate:

**Model Solution:**
```
Reproduction Rate: 6/15 = 40%
Category: Medium (10-50%)

Documentation: 
"Checkout fails 6 out of 15 attempts (40%). 
Medium reproduction rate - needs systematic investigation."
```

---

### Drill 2: Design Investigation Plan (5 minutes)

Bug: "Save button sometimes doesn't respond"

Design a systematic investigation plan:

**Model Solution:**
```
INVESTIGATION PLAN: Intermittent Save Button

BASELINE TESTING (10 attempts):
├── Document: Success/Fail for each attempt
├── Note: Time between clicks, page state
└── Goal: Establish reproduction rate

VARIABLE ISOLATION:

1. Browser Testing:
   ├── Chrome (5 attempts)
   ├── Firefox (5 attempts)
   └── Safari (5 attempts)

2. Timing Testing:
   ├── Click immediately after page load
   ├── Wait 5 seconds, then click
   └── Click during active typing

3. State Testing:
   ├── Fresh page (clear cache)
   ├── After multiple saves
   └── With large amount of data

4. Network Testing:
   ├── Normal network
   ├── Throttled network
   └── Intermittent network (DevTools)

5. Concurrency Testing:
   ├── Single tab
   ├── Multiple tabs same form
   └── Multiple browsers

DOCUMENTATION:
├── Track all attempts in spreadsheet
├── Screenshot failure states
└── Video successful AND failed attempts
```

---

### Drill 3: Write Intermittent Bug Report (5 minutes)

Based on your investigation:
- Save button failed 4/10 times (40%)
- Fails more often on Chrome than Firefox
- Seems to fail when clicked quickly after form change
- Console shows "Request cancelled" on failure

Write the intermittent bug template:

**Model Solution:**
```
Title: [INTERMITTENT] Form - Save button unresponsive (40% repro rate)

Reproduction Rate: 4 out of 10 attempts (40%)

Conditions Tested:
- [✓] Different browsers: Chrome fails more (50%), Firefox less (20%)
- [✓] Different timing: Fails more with quick clicks after edit
- [✗] Different times of day: No pattern observed
- [✗] Different network: Similar rate on fast/slow
- [✓] After cache clear: No improvement
- [✗] Different users: Same behavior

Hypothesis: Race condition between form state update and save request

Evidence:
- Success case: Save completes when clicking 2+ seconds after edit
- Failure case: "Request cancelled" in console when clicking immediately
- Diff: Timing of click relative to last edit

Technical Evidence:
- Console shows: "Request cancelled" 
- Network tab: POST request initiated then cancelled
- No error in response (request never completes)

Workaround: Wait 2 seconds after editing before clicking Save

Suggested Investigation:
- Check if form state update completes before save allowed
- Look for debouncing or async state issues
- Review save button click handler
```

---

### Drill 4: Hypothesis Testing (3 minutes)

Your hypothesis: "Bug fails more often on slow networks"

Design tests to confirm or refute this:

**Model Solution:**
```
HYPOTHESIS TEST: Slow Network Correlation

Test Plan:
├── Baseline: 10 attempts on normal network
├── Throttled 3G: 10 attempts on slow network
├── Throttled 2G: 10 attempts on very slow network
└── Offline then online: 5 attempts on reconnect

Expected if hypothesis TRUE:
├── Normal: Low failure rate (<20%)
├── Slow: Higher failure rate (>40%)
└── Very slow: Highest failure rate (>60%)

Expected if hypothesis FALSE:
└── Similar failure rates across all conditions

Documentation:
├── Track all 35 attempts
├── Calculate rate per condition
├── Conclude if correlation exists

Result interpretation:
├── If TRUE: Bug likely timeout or async handling issue
└── If FALSE: Look for other variables
```

---

## Deep Dive

### How Intermittent Bugs Get Fixed

```
Intermittent Bug Resolution Path:
[Bug Reported] → [Dev Can't Reproduce] → [Request More Info]
                                               │
                           ┌───────────────────┼───────────────────┐
                           ↓                   ↓                   ↓
                  [Good Documentation]   [Logging Added]    [Pair Investigation]
                           │                   │                   │
                    [Dev Reproduces]     [Pattern Found]    [Caught Live]
                           │                   │                   │
                           └───────────────────┼───────────────────┘
                                               │
                                         [Root Cause]
                                               │
                                            [Fix]
```

### Mental Model: Crime Investigation

Intermittent bugs are like **crimes without witnesses**:
- You know something happened (failure occurred)
- You have some evidence (logs, screenshots)
- You need to piece together the circumstances
- Pattern analysis reveals the culprit
- Sometimes you need to set a trap (add logging)

### When to Escalate vs. Continue Investigating

| Situation | Action |
|-----------|--------|
| < 10% repro, no pattern | Document and escalate for logging |
| Pattern found, repro > 30% | Report with hypothesis, high confidence |
| Workaround found | Report and continue using workaround |
| Critical feature | Escalate regardless of rate |
| Spent > 1 hour, no progress | Document attempts, request dev pair |

### The Intermittent Bug Report Template

```
Title: [INTERMITTENT] [Component] - [Behavior] (X% repro rate)

Reproduction Rate: X out of Y attempts (Z%)

Conditions Tested:
- [ ] Different browsers: [results]
- [ ] Different times of day: [results]
- [ ] Different data states: [results]
- [ ] Different network conditions: [results]
- [ ] After cache/cookie clear: [results]
- [ ] Different user accounts: [results]

Hypothesis: [Timing | Race condition | Cache | External | Concurrency]

Evidence:
- Success case: [screenshot/description]
- Failure case: [screenshot/description]
- Diff: [what's different between them]

Technical Evidence:
- Console errors: [if any]
- Network: [relevant requests]
- Trace ID: [if available]

Workaround: [if found during investigation]

Investigation Done:
- [list of tests performed]
- [theories eliminated]

Suggested Investigation:
- [where dev should look]
- [what logging might help]
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Multiple attempts | Try 10+ times systematically | First step | Baseline reproduction rate |
| Variable isolation | Change one thing at a time | Finding patterns | Which variable matters |
| Time tracking | Note time of each attempt | Time-based issues | Time correlation |
| Network throttling | F12 → Network → Throttle | Timing issues | Timeout, async problems |
| Console monitoring | Keep console open | JavaScript issues | Intermittent errors |
| Network tab | Watch requests | API issues | Failed/cancelled requests |
| Video recording | Record multiple attempts | Evidence | Capture success and fail |
| Distributed tracing | Capture trace IDs | Backend issues | Service correlation |
| Log correlation | Match times to logs | Backend issues | What was happening |
| Error tracking | Check Sentry frequency | Production bugs | How often in prod |

---

## Bug Triage for Intermittent Bugs

### Severity Assessment

| Factor | High Severity | Lower Severity |
|--------|---------------|----------------|
| Reproduction rate | > 30% | < 10% |
| Feature criticality | Core feature | Edge feature |
| Data impact | Data loss possible | Display only |
| Workaround | None available | Easy workaround |
| User reports | Multiple users | Single report |

### Priority Decision Framework

```
Intermittent Bug Priority:
├── Production users affected?
│   ├── YES + Critical feature → P1
│   └── YES + Non-critical → P2
├── High repro rate (>30%)?
│   ├── YES → P2 minimum
│   └── NO → Consider P3
├── Workaround available?
│   ├── YES → Can lower priority
│   └── NO → Raise priority
└── Pattern identified?
    ├── YES → Easier to fix, can be scheduled
    └── NO → May need investigation time
```

---

## Professional Habits

### Documentation Habit
- **Do:** Track every attempt, even successful ones
- **Do:** Use spreadsheet for systematic tracking
- **Do:** Capture evidence of BOTH success and failure
- **Warning:** Don't give up after 3 attempts

### Communication Habit
- **Do:** Be honest about reproduction rate
- **Do:** Share investigation attempts, not just findings
- **Do:** Update bug if new pattern discovered
- **Warning:** Don't say "always fails" when it's intermittent

### Time Management Habit
- **Do:** Time-box investigation (30-60 min for initial)
- **Do:** Know when to escalate vs. continue
- **Warning:** Don't spend all day on one intermittent bug

### Warning Signs
- Marking intermittent bugs as "cannot reproduce" too quickly
- No reproduction rate documented
- Investigation notes missing
- Same intermittent bug keeps returning

---

## Modern Practice

### Observability for Intermittent Bugs

Modern investigation uses observability:
```
Observability Investigation Flow:
├── Check error tracking (Sentry)
│   └── Is error reported? How often? Patterns?
├── Find trace IDs for failures
│   └── What happened in backend?
├── Compare traces: success vs failure
│   └── Where do they diverge?
├── Check metrics around failure times
│   └── Load, latency, errors
└── Request additional logging if needed
```

### Feature Flags and Intermittent Bugs

Sometimes intermittent behavior is feature flag related:
- Flag percentage rollout causes intermittent appearance
- Flag targeting rules inconsistent
- Flag state cached inconsistently

### CI/CD Flaky Test Correlation

Intermittent bugs often appear as flaky tests:
- If automated test is flaky, investigate bug
- Track flaky test history
- Quarantine flaky tests but investigate root cause

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│          INTERMITTENT BUG QUICK REFERENCE                   │
├─────────────────────────────────────────────────────────────┤
│  ALWAYS DOCUMENT:                                           │
│  • Reproduction rate: X/Y attempts (Z%)                     │
│  • Conditions tested (browsers, timing, network)            │
│  • Success AND failure evidence                             │
│  • Hypothesis for cause                                     │
│                                                             │
│  INVESTIGATION APPROACH:                                    │
│  1. Confirm intermittent (10+ attempts)                     │
│  2. Vary ONE condition at a time                            │
│  3. Document all attempts (even success)                    │
│  4. Form hypothesis                                         │
│  5. Test hypothesis                                         │
│  6. Report with full documentation                          │
│                                                             │
│  COMMON CAUSES:                                             │
│  • Race condition (timing)                                  │
│  • Caching (state)                                          │
│  • Network timing (async)                                   │
│  • External dependency (third-party)                        │
│  • Concurrency (multiple users/tabs)                        │
│  • Resource limits (memory, connections)                    │
│                                                             │
│  WHEN TO ESCALATE:                                          │
│  • After 30-60 min with no pattern                          │
│  • < 10% repro rate needs logging                           │
│  • Critical feature regardless of rate                      │
│  • Request pair investigation with dev                      │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Document reproduction rates accurately
- [ ] Design systematic investigation plans
- [ ] Write complete intermittent bug reports
- [ ] Identify common causes of intermittent behavior
- [ ] Know when to continue investigating vs. escalate
- [ ] Use observability tools to investigate intermittent issues

---

## Mini-Project: Intermittent Bug Investigation (40 minutes)

### Scenario
Practice documenting and investigating an intermittent bug.

### Part 1: Create Intermittent Bug Scenario (10 minutes)

Using a demo website, find or simulate an intermittent scenario:
- Try fast network vs. throttled network
- Try with cache vs. without cache
- Try rapid clicking vs. slow interaction

Document 10 attempts with results.

### Part 2: Investigation (20 minutes)

Perform systematic investigation:
1. Establish baseline reproduction rate
2. Test at least 3 different variables
3. Form a hypothesis
4. Test your hypothesis

### Part 3: Write Report (10 minutes)

Write a complete intermittent bug report using the template:

```
Title: [INTERMITTENT] ...

Reproduction Rate: X/Y (Z%)

Conditions Tested:
- [ ] ...

Hypothesis: ...

Evidence:
- Success case: ...
- Failure case: ...
- Diff: ...

Investigation Done:
- ...

Recommended Next Steps:
- ...
```

### Evaluation Criteria
- [ ] Reproduction rate clearly stated
- [ ] Multiple conditions tested
- [ ] Clear hypothesis formed
- [ ] Evidence documented for success and failure
- [ ] Investigation approach was systematic
- [ ] Report follows template completely

---

## Next Lesson Preview

In **Lesson 30: Bug Report Templates: JIRA, GitHub, Linear**, you'll learn how to adapt your bug reports to different tracking systems while maintaining quality and completeness.
