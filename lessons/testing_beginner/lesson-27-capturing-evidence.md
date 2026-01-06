# Lesson 27: Capturing Evidence: Screenshots & Videos

## Module 2: Bug Reporting Mastery | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Capture screenshots that clearly demonstrate issues
- Record videos for complex or time-dependent bugs
- Annotate evidence to highlight key information
- Choose the right evidence type for different bugs
- Organize and attach evidence professionally

---

## Pattern: The Evidence Capture Framework

```
Evidence Capture Pattern:
├── WHAT to capture
│   ├── The problem (error message, wrong state)
│   ├── The context (URL, form data, user state)
│   └── The comparison (expected vs actual)
├── WHEN to capture
│   ├── Before: Setup state
│   ├── During: Action that triggers bug
│   └── After: Result showing the problem
├── HOW to annotate
│   ├── Arrows/circles: Point to issue
│   ├── Numbers: Show sequence
│   └── Text: Explain non-obvious points
└── WHICH format to use
    ├── Screenshot: Static issues, errors
    ├── Video: Multi-step, timing, animation
    ├── GIF: Short loops, hover states
    └── Console/Network: Technical evidence
```

---

## Core Concepts

### Why Evidence Matters

Evidence transforms bug reports:

| Without Evidence | With Evidence |
|------------------|---------------|
| "Login shows an error" | Screenshot of exact error message |
| "Animation is broken" | Video showing the glitch |
| "Layout looks wrong" | Side-by-side comparison |
| "It happens sometimes" | Video showing successful and failed attempts |

> **Key Insight:** Developers fix what they can see and reproduce. Good evidence eliminates "works on my machine" responses.

### Evidence Types and When to Use

| Evidence Type | Best For | Example Use Case |
|---------------|----------|------------------|
| **Screenshot** | Static issues, error messages | Form validation error |
| **Video** | Multi-step issues, timing | Checkout flow failure |
| **GIF** | Short animations, hover states | Menu flicker on hover |
| **Console log** | JavaScript errors, warnings | React component crash |
| **Network capture** | API failures, slow responses | 500 error on submit |
| **HAR file** | Complete network session | Complex API interactions |

### What to Include in Evidence

```
Evidence Content Checklist:
├── The Problem
│   ├── Error messages (exact text)
│   ├── Wrong values/states
│   └── Visual issues
├── The Context
│   ├── URL bar (current page)
│   ├── User identity (who's logged in)
│   ├── Relevant data on screen
│   └── Browser/environment indicator
└── Supporting Info
    ├── Console errors (if relevant)
    ├── Network tab (if API issue)
    └── Timestamp (if timing matters)
```

---

## Analytical Thinking Framework

### Choosing Evidence Type

```
Evidence Decision Tree:
├── Is the bug VISUAL?
│   ├── Static → Screenshot
│   └── Moving/Animation → Video or GIF
├── Does it require STEPS to show?
│   ├── Simple (1-2 steps) → Screenshot with annotation
│   └── Complex (3+ steps) → Video
├── Is TIMING important?
│   ├── Speed issue → Video with timer
│   └── Not timing-related → Screenshot
├── Is it INTERMITTENT?
│   ├── Yes → Video showing multiple attempts
│   └── No → Screenshot of consistent failure
└── Is it TECHNICAL?
    ├── API/Network → Network tab screenshot + HAR
    └── JavaScript → Console screenshot + log
```

### Oracle Connection

Evidence supports your oracle assertion:

| Oracle Type | Evidence Needed |
|-------------|-----------------|
| Specification | Screenshot showing spec violation |
| Consistency | Before/after or comparison screenshots |
| Comparable | Side-by-side with competitor |
| User Expectation | Video showing confusing behavior |

---

## Micro-Execution Drills

### Drill 1: Choose Evidence Type (2 minutes)

What evidence type is best for each bug?

| Bug Description | Evidence Type |
|-----------------|---------------|
| Error message on form submit | ? |
| Menu disappears too fast to click | ? |
| API returns 500 error | ? |
| Animation stutters during scroll | ? |
| Layout broken on mobile | ? |

**Model Solution:**
| Bug Description | Evidence Type | Reasoning |
|-----------------|---------------|-----------|
| Error message on form submit | Screenshot (annotated) | Static, clear message |
| Menu disappears too fast | Video or GIF | Timing-based |
| API returns 500 error | Network tab screenshot | Technical, needs response |
| Animation stutters | Video (60fps if possible) | Motion must be visible |
| Layout broken on mobile | Screenshot | Static visual issue |

---

### Drill 2: Screenshot Annotation (4 minutes)

Describe how you would annotate a screenshot showing:
"The shopping cart total shows $100 but should show $75 after applying a 25% discount"

**Model Solution:**
```
Annotation Plan:
1. RED ARROW pointing to displayed total ($100)
2. TEXT BOX: "Shows: $100 (incorrect)"
3. GREEN ARROW pointing to discount applied line
4. TEXT BOX: "Expected: $75 after 25% discount"
5. HIGHLIGHT discount percentage if visible
6. CIRCLE the cart item prices for reference

Context to include:
- Full cart visible with item prices
- Discount code entry visible (if present)
- URL bar showing cart page
```

---

### Drill 3: Video Planning (4 minutes)

Plan a video for this bug:
"When typing in search, results appear but then disappear after 1 second before user can click them"

**Model Solution:**
```
Video Recording Plan:

1. SETUP (5 sec):
   - Show search box empty
   - Show URL for context

2. ACTION (10 sec):
   - Type search term slowly
   - Visibly wait/pause when results appear
   - Move mouse toward results
   
3. PROBLEM (5 sec):
   - Results disappear
   - Mouse cursor left hovering over empty space
   
4. REPEAT (optional, 10 sec):
   - Show it happens consistently

ANNOTATIONS to add:
- Arrow pointing to results when they appear
- Text: "Results appear..."
- Countdown or note: "Results disappear after 1 second"
- Circle empty area: "Cannot click - results gone"

TOTAL VIDEO: ~30 seconds
```

---

### Drill 4: Console Evidence Capture (3 minutes)

You see a JavaScript error when clicking "Save":
```
TypeError: Cannot read property 'id' of undefined
    at UserProfile.save (profile.js:234)
```

What should your evidence include?

**Model Solution:**
```
Evidence to capture:

1. CONSOLE TAB SCREENSHOT:
   - Clear visibility of error message
   - Stack trace visible
   - Timestamp of error

2. ANNOTATION:
   - Highlight the error type: "TypeError"
   - Highlight the location: "profile.js:234"
   - Note: "Error occurs on Save click"

3. CONTEXT:
   - Screenshot of page state when error occurred
   - Network tab showing any failed requests
   - The exact form data (if not sensitive)

4. OPTIONAL - Console log export:
   - Right-click → Save as (for full log)
   - Include if complex error chain
```

---

## Deep Dive

### How Evidence Gets Used

```
Evidence Workflow:
[Tester Captures] → [Attached to Bug] → [Dev Views]
                                             │
                           ┌─────────────────┼─────────────────┐
                           ↓                 ↓                 ↓
                    [Reproduces?]    [Identifies Root]  [Verifies Fix]
                           │                Cause              │
                    [Yes/No based            │                 │
                     on evidence]            │                 │
                           └─────────────────┴─────────────────┘
                                             │
                                   [Quality of Evidence = 
                                    Speed of Resolution]
```

### Mental Model: Crime Scene Photography

Think of evidence like **crime scene photography**:
- Capture before anything changes (preserve the state)
- Multiple angles (screenshots + console + network)
- Include context (URL, time, user)
- Annotate to guide the viewer
- Don't contaminate (refresh, retry) before capturing

### Screenshot Best Practices

| Do | Don't |
|----|-------|
| Show full context (URL, user) | Crop so tightly issue is ambiguous |
| Annotate key areas | Leave viewers guessing what's wrong |
| Use consistent colors (red=problem) | Use random colors |
| Save as PNG for clarity | Use lossy JPEG for text |
| Name files descriptively | Use "Screenshot 2024.png" |

### Video Best Practices

| Do | Don't |
|----|-------|
| Plan the recording | Ramble and explore |
| Keep under 60 seconds | Make 5-minute videos |
| Show setup → action → result | Skip setup context |
| Use cursor highlighting | Move mouse randomly |
| Add annotations/text | Expect viewers to notice subtleties |
| Narrate or add captions | Rely on sound only |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Capture |
|-----------|------------|-------------|-----------------|
| Full page screenshot | Browser extension or scroll capture | Layout bugs | Entire page in one image |
| Element inspection | F12 → Right-click → Screenshot node | Specific component | Just the element |
| Device mode | F12 → Toggle device toolbar | Mobile bugs | Mobile viewport |
| Network HAR export | F12 → Network → Export HAR | Complex API issues | Full request history |
| Console screenshot | F12 → Console | JavaScript errors | Errors and stack traces |
| Performance recording | F12 → Performance | Slowness | Timeline and metrics |
| Screen recording | Loom, OBS, Kap | Complex flows | Video with audio option |
| GIF recording | GIPHY Capture, LICEcap | Short animations | Looping demonstration |

### Tool Recommendations

| Task | Windows | Mac | Cross-Platform |
|------|---------|-----|----------------|
| Screenshot | Snipping Tool, ShareX | Cmd+Shift+4 | Lightshot |
| Annotation | ShareX, Snagit | Preview, Skitch | Markup Hero |
| Video | OBS, ShareX | QuickTime, Kap | Loom |
| GIF | ScreenToGif | GIPHY Capture | CloudApp |

---

## Bug Triage for Evidence

### Minimum Evidence Requirements

| Bug Type | Minimum Evidence |
|----------|------------------|
| Visual bug | Annotated screenshot |
| Functional bug | Screenshot of error + steps |
| Flow bug | Video showing the flow |
| Performance bug | Video with timing + network tab |
| Crash | Console screenshot + video |
| Intermittent | Video of multiple attempts |

### Evidence Quality Checklist

| Check | Verification |
|-------|--------------|
| Visible | Can you clearly see the issue? |
| Contextual | Is enough context shown? |
| Annotated | Are key areas highlighted? |
| Sized | Is file size reasonable (<10MB)? |
| Named | Is filename descriptive? |
| Attached | Is it linked to the bug? |

---

## Professional Habits

### Documentation Habit
- **Do:** Capture evidence BEFORE trying to reproduce again
- **Do:** Name files: `BUG-123-checkout-error-payment.png`
- **Do:** Include timestamp in filename for intermittent bugs
- **Warning:** Don't rely on clipboard—save files immediately

### Communication Habit
- **Do:** Reference evidence in bug description ("see attached video at 0:15")
- **Do:** Describe what evidence shows for accessibility
- **Do:** Provide alternative text for screenshots

### Time Management Habit
- **Do:** Spend 2-5 minutes on evidence, not 20
- **Do:** Use keyboard shortcuts for faster capture
- **Warning:** Don't over-annotate—keep it focused

### Warning Signs
- "I can't reproduce it" from dev → Evidence may not be clear enough
- Uploading dozens of screenshots → Need to be more selective
- Videos over 2 minutes → Need to edit or re-record
- "Which screenshot shows the bug?" → Need better annotation

---

## Modern Practice

### Evidence in Remote Teams

With distributed teams, evidence is even more critical:
- Can't walk over to show someone
- Async communication needs visual clarity
- Screenshots replace "look at my screen"

### Integrating with Observability

Modern evidence includes observability data:
```
Complete Evidence Package:
├── Visual: Screenshot of error
├── Technical: Console screenshot
├── Backend: Error tracking link (Sentry)
├── Trace: Distributed trace ID
└── Logs: Relevant log snippet
```

### Privacy Considerations

When capturing evidence:
- Blur or redact personal data (PII)
- Don't capture passwords or tokens
- Be careful with customer data in staging
- Check company policy on screenshots

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│              EVIDENCE CAPTURE QUICK REFERENCE               │
├─────────────────────────────────────────────────────────────┤
│  EVIDENCE TYPE SELECTION:                                   │
│  • Static issue (error, wrong text) → Screenshot            │
│  • Multi-step or timing → Video                             │
│  • Animation/hover → GIF                                    │
│  • API issue → Network tab screenshot + HAR                 │
│  • JS error → Console screenshot                            │
│                                                             │
│  SCREENSHOT MUST INCLUDE:                                   │
│  □ The problem clearly visible                              │
│  □ URL bar (context)                                        │
│  □ Annotations (arrows, circles, text)                      │
│  □ User/state context if relevant                           │
│                                                             │
│  VIDEO STRUCTURE:                                           │
│  1. Setup (5 sec) - Show starting state                     │
│  2. Action (10 sec) - Perform the steps                     │
│  3. Result (5 sec) - Show the problem                       │
│  Total: Under 60 seconds                                    │
│                                                             │
│  ANNOTATION BEST PRACTICES:                                 │
│  • Red = Problem area                                       │
│  • Green = Expected behavior                                │
│  • Numbers = Sequence of steps                              │
│  • Text boxes = Explanations                                │
│                                                             │
│  FILE NAMING:                                               │
│  BUG-ID-component-description.png/mp4                       │
│  Example: BUG-123-cart-total-wrong.png                      │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Choose the appropriate evidence type for different bugs
- [ ] Capture screenshots with sufficient context
- [ ] Record focused videos under 60 seconds
- [ ] Annotate evidence to highlight key issues
- [ ] Name and organize evidence files professionally
- [ ] Include technical evidence (console, network) when relevant

---

## Mini-Project: Evidence Capture Portfolio (30 minutes)

### Scenario
Create an evidence portfolio demonstrating different capture techniques.

### Assignment

Using a demo website (saucedemo.com, practicetestautomation.com, or similar):

**Part 1: Screenshot (10 minutes)**
1. Find any form validation error
2. Capture screenshot with:
   - Full page context
   - Clear visibility of error
   - Professional annotations

**Part 2: Video (10 minutes)**
1. Record a multi-step flow (login → browse → cart)
2. Include:
   - Setup context
   - Clear step execution
   - Under 45 seconds

**Part 3: Technical Evidence (10 minutes)**
1. Open DevTools during a page load
2. Capture:
   - Console tab (any messages)
   - Network tab (showing requests)
   - Annotate anything noteworthy

### Deliverables
- 1 annotated screenshot (PNG)
- 1 recorded video (MP4/WebM)
- 2 technical screenshots (console + network)
- File naming follows convention

### Evaluation Criteria
- [ ] Screenshots include sufficient context
- [ ] Annotations clearly highlight relevant areas
- [ ] Video is focused and under 60 seconds
- [ ] Technical evidence captures useful information
- [ ] Files named professionally

---

## Next Lesson Preview

In **Lesson 28: Environment Documentation**, you'll learn how to document the testing environment completely — the crucial context that determines whether a bug can be reproduced.
