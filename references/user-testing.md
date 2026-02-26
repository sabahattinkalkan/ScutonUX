# User Testing & Optimization

## Table of Contents
- [Usability Testing](#usability-testing)
- [Heuristic Evaluation](#heuristic-evaluation)
- [A/B Testing](#ab-testing)
- [Analytics-Driven Design](#analytics-driven-design)
- [Performance Metrics](#performance-metrics)
- [Feedback Collection](#feedback-collection)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Usability Testing

### Test Planning
```
Goal:           What design question are you answering?
Participants:   5-8 users per round (catches ~85% of issues)
Tasks:          3-5 realistic scenarios
Format:         Moderated (in-person/remote) or unmoderated
Duration:       30-45 minutes per session
Recording:      Screen + audio (with consent)
```

### Task Design
Write tasks as realistic scenarios, not instructions:

**Good**: "You want to change your notification preferences. Find where to do that."
**Bad**: "Click Settings, then Notifications, then toggle email off."

**Good**: "You received a damaged item. Start the return process."
**Bad**: "Test the return flow."

### Metrics to Capture
| Metric | What it Measures |
|--------|-----------------|
| **Task completion rate** | Can users complete the task? (target: >80%) |
| **Time on task** | How long does it take? (compare to benchmark) |
| **Error rate** | How many wrong actions per task? |
| **Satisfaction (SUS/SEQ)** | How do users feel about the experience? |
| **First click accuracy** | Did users click the right element first? (>60% = good IA) |

### System Usability Scale (SUS)
10 questions rated 1-5, produces score 0-100:
- Above 80.3: Excellent (A grade)
- 68-80.3: Good (B-C grade)
- Below 68: Needs improvement (D-F grade)

### Think-Aloud Protocol
Ask users to verbalize thoughts while completing tasks:
- "What are you looking for right now?"
- "What did you expect to happen?"
- "Is anything confusing?"

Record observations: [Timestamp] [Action] [Quote] [Issue severity]

### Issue Severity Scale
| Severity | Description | Action |
|----------|-------------|--------|
| **Critical** | Blocks task completion | Fix before launch |
| **Major** | Causes significant confusion/delay | Fix in next sprint |
| **Minor** | Noticeable but doesn't block | Add to backlog |
| **Cosmetic** | Aesthetic preference | Low priority |

## Heuristic Evaluation

### Nielsen's 10 Heuristics
Evaluate each screen/flow against:

1. **Visibility of system status**: Is the user always informed about what's happening?
   - Loading indicators, progress bars, save confirmations

2. **Match between system and real world**: Does it use familiar language and concepts?
   - Natural terminology, logical grouping, real-world metaphors

3. **User control and freedom**: Can users undo, redo, and escape easily?
   - Undo actions, close/cancel buttons, back navigation

4. **Consistency and standards**: Are similar things treated similarly?
   - Same words for same actions, consistent button styles, platform conventions

5. **Error prevention**: Does the design prevent errors before they happen?
   - Confirmation dialogs, inline validation, disabled invalid options

6. **Recognition over recall**: Is information visible rather than memorized?
   - Labels on icons, recent items, visible options vs hidden menus

7. **Flexibility and efficiency**: Are there shortcuts for expert users?
   - Keyboard shortcuts, bulk actions, saved searches, defaults

8. **Aesthetic and minimalist design**: Is only relevant information shown?
   - No clutter, progressive disclosure, focused content

9. **Help users recover from errors**: Are error messages helpful?
   - Clear error description, suggest solution, provide recovery action

10. **Help and documentation**: Is help available when needed?
    - Tooltips, onboarding tours, help center, contextual guidance

### Scoring
For each heuristic, rate 0-4:
- 0: Not a problem
- 1: Cosmetic only
- 2: Minor usability issue
- 3: Major usability issue
- 4: Usability catastrophe

## A/B Testing

### When to A/B Test
- **CTA button** text, color, placement
- **Page layout** variations
- **Pricing display** formats
- **Onboarding flow** lengths
- **Copy/messaging** variations
- **Form design** (number of fields, layout)

### Test Design
```
Hypothesis: Changing [X] from [A] to [B] will increase [metric] by [amount]
            because [reasoning based on research/data]

Control:    Current version (A)
Variant:    New version (B)
Metric:     Primary: conversion rate | Secondary: engagement, satisfaction
Sample:     Calculate required sample size for statistical significance
Duration:   Minimum 2 weeks (capture weekly patterns)
Segment:    New users only / all users / specific cohort
```

### Statistical Significance
- **Confidence level**: 95% (p < 0.05) — standard
- **Minimum sample**: Use calculator (typically 1000+ per variant for small effects)
- **Don't peek**: Wait for full sample before concluding
- **One change per test**: Isolate variables

### Common Pitfalls
- Stopping test too early (seeing a trend ≠ significance)
- Testing too many variants at once (dilutes traffic)
- Ignoring secondary metrics (conversion up but satisfaction down)
- Not segmenting results (average hides important differences)

## Analytics-Driven Design

### Key Metrics by Product Type

**E-commerce**:
- Conversion rate (visit → purchase)
- Cart abandonment rate
- Average order value
- Product page bounce rate

**SaaS**:
- Activation rate (signup → first value moment)
- Feature adoption (% users using feature)
- Retention (DAU/MAU ratio)
- Churn rate

**Content**:
- Page views, time on page
- Scroll depth
- Bounce rate
- Return visitor rate

### Funnel Analysis
```
Visitors:     100%  ████████████████████
Signup page:   40%  ████████
Started signup: 25% █████
Completed:     15%  ███
Activated:     8%   ██
```

Identify biggest drop-off → prioritize fixing that step.

### Heatmaps and Session Recordings
- **Click heatmaps**: Where users click (find rage clicks, dead clicks)
- **Scroll heatmaps**: How far users scroll (is CTA above fold?)
- **Session recordings**: Watch real user behavior (5-10 sessions = patterns)
- Tools: Hotjar, FullStory, PostHog, Microsoft Clarity

### Event Tracking
Track meaningful interactions:
```
page_view      → page, referrer
button_click   → button_name, location
form_submit    → form_name, success/error
feature_used   → feature_name, context
search         → query, results_count
error          → error_type, page, action
```

## Performance Metrics

### Core Web Vitals
| Metric | Good | Needs Work | Poor |
|--------|------|-----------|------|
| LCP (Largest Contentful Paint) | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| INP (Interaction to Next Paint) | ≤ 200ms | ≤ 500ms | > 500ms |
| CLS (Cumulative Layout Shift) | ≤ 0.1 | ≤ 0.25 | > 0.25 |

### UX Performance Budget
- Time to interactive: < 3.5s on 3G
- First contentful paint: < 1.8s
- Total page weight: < 1.5MB (ideal < 500KB)
- JavaScript budget: < 300KB compressed
- Font budget: < 150KB

## Feedback Collection

### In-App Feedback
- **NPS survey**: Quarterly, after key milestones
- **Micro-surveys**: 1-2 questions after specific actions
- **Feedback widget**: Persistent "Send Feedback" button
- **Feature voting**: Public roadmap with upvotes (Canny, Productboard)

### Feedback Analysis
1. Categorize by theme (feature request, bug, UX issue, praise)
2. Count frequency per theme
3. Cross-reference with analytics data
4. Prioritize by frequency × impact

## Anti-Patterns

- **Testing opinions, not behavior**: "Do you like this?" → Watch what they DO
- **HiPPO decisions**: Highest Paid Person's Opinion overriding data
- **Vanity metrics**: Page views without context (measure conversions instead)
- **Over-testing**: A/B testing every pixel delays shipping
- **Ignoring qualitative data**: Numbers say WHAT, interviews say WHY
- **One-time research**: Research should be continuous, not project-based

## Checklist

- [ ] Usability test plan created (goals, tasks, participants)
- [ ] 5-8 participants recruited per testing round
- [ ] Tasks written as realistic scenarios
- [ ] Issue severity scale applied to findings
- [ ] Heuristic evaluation completed for key flows
- [ ] A/B test hypotheses documented with success metrics
- [ ] Analytics events tracking meaningful interactions
- [ ] Funnel analysis identifies biggest drop-offs
- [ ] Core Web Vitals measured and within "good" range
- [ ] Feedback collection mechanism in place
- [ ] Research findings shared and prioritized with team
