# UX Research

## Table of Contents
- [Research Methods Overview](#research-methods-overview)
- [User Personas](#user-personas)
- [Journey Mapping](#journey-mapping)
- [Competitive Analysis](#competitive-analysis)
- [User Interviews](#user-interviews)
- [Surveys](#surveys)
- [Research Synthesis](#research-synthesis)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Research Methods Overview

### When to Use What
| Method | Phase | Time | Best For |
|--------|-------|------|----------|
| **User interviews** | Discovery | 1-2 weeks | Deep motivations, pain points |
| **Surveys** | Discovery/Validation | 3-5 days | Quantitative validation, demographics |
| **Competitive analysis** | Discovery | 2-3 days | Market positioning, feature gaps |
| **Card sorting** | IA design | 1 week | Navigation structure, content grouping |
| **Persona creation** | Discovery | 1 week | User archetypes, design decisions |
| **Journey mapping** | Discovery | 1 week | End-to-end experience, pain points |
| **Usability testing** | Validation | 1-2 weeks | Task completion, UX issues |
| **A/B testing** | Optimization | 2-4 weeks | Conversion optimization, design choices |

### Discovery → Design → Validate Cycle
```
Discovery:  Interviews, Surveys, Competitive Analysis, Personas
Design:     Journey Maps, Wireframes, Prototypes
Validate:   Usability Testing, A/B Testing, Analytics
Iterate:    Back to Discovery or Design based on findings
```

## User Personas

### Persona Structure
```
Name: [Fictional but realistic]
Photo: [Stock photo for empathy]
Demographics: Age, Location, Occupation, Tech comfort
Quote: "One sentence capturing their core need"

Goals:
- Primary goal (what they want to achieve)
- Secondary goal (what would make it better)

Frustrations:
- Pain point 1 (current problem)
- Pain point 2 (what annoys them)

Behaviors:
- How they currently solve this problem
- Tools and platforms they use
- Frequency of use

Scenario:
A brief narrative of how they'd use the product in their day
```

### Persona Types
- **Primary persona**: Main target user, drives core design decisions
- **Secondary persona**: Accommodated but doesn't drive architecture
- **Negative persona**: Who we're NOT designing for (prevents scope creep)

### Persona Creation Process
1. Conduct 5-8 user interviews
2. Identify patterns in goals, behaviors, frustrations
3. Cluster users into 2-4 distinct archetypes
4. Build persona documents with real quotes
5. Validate with stakeholders

### Example Persona
```
Name: Sarah, The Busy Store Owner
Age: 34 | Location: Istanbul | Role: E-commerce owner
Tech comfort: Moderate (uses Shopify, Instagram, WhatsApp)
Quote: "I need to manage my store from my phone between meetings"

Goals:
- Process orders quickly without missing any
- Track inventory without spreadsheets

Frustrations:
- Current tools require desktop for complex tasks
- Notifications are overwhelming and unorganized

Behavior:
- Checks orders 10-15 times/day, mostly on phone
- Manages 200+ SKUs, restocks weekly
- Communicates with customers via WhatsApp
```

## Journey Mapping

### Journey Map Structure
```
Phases:      Awareness → Consideration → Purchase → Onboarding → Usage → Loyalty
Touchpoints: Ad, Website, Product page, Checkout, Email, App, Support
Actions:     What the user DOES at each phase
Thoughts:    What the user THINKS at each phase
Emotions:    How the user FEELS (map on high/low scale)
Pain Points: Where friction occurs (★ mark critical ones)
Opportunities: Design improvements for each pain point
```

### Journey Map Template
```
Phase        | Awareness    | Consideration | Decision    | Onboarding  | Regular Use
-------------|-------------|---------------|-------------|-------------|------------
Touchpoint   | Social ad   | Landing page  | Pricing     | Setup wizard| Dashboard
Action       | Clicks ad   | Reads features| Compares    | Creates acc.| Daily tasks
Thought      | "Looks nice"| "Does it do X"| "Worth it?" | "Easy setup"| "Saves time"
Emotion      | 😐 Neutral  | 🤔 Curious    | 😟 Anxious  | 😊 Excited  | 😄 Satisfied
Pain Point   |             | Unclear pricing| No free trial|Too many steps|
Opportunity  |             | Add calculator | Add trial   | Reduce steps|
```

### When Journey Mapping Helps
- Identifying where users drop off
- Finding emotional highs and lows
- Aligning team on user experience
- Prioritizing which problems to solve first

## Competitive Analysis

### Analysis Framework
```
For each competitor, document:

1. Product: Name, URL, tagline
2. Target audience: Who they serve
3. Key features: What they offer (feature matrix)
4. Pricing: Model, tiers, free plan
5. Strengths: What they do well (UX, features, brand)
6. Weaknesses: Where they fall short
7. Design approach: UI style, unique patterns
8. User sentiment: App store reviews, social mentions
```

### Feature Comparison Matrix
```
Feature          | Us | Competitor A | Competitor B | Competitor C
-----------------|----|-------------|-------------|-------------
Dashboard        | ✅  | ✅           | ✅           | ❌
Mobile app       | 🔲  | ✅           | ❌           | ✅
API access       | ✅  | ✅           | ✅           | 💰 (paid)
Dark mode        | ✅  | ❌           | ✅           | ❌
Multi-language   | ✅  | ❌           | ❌           | ✅

✅ = Has  ❌ = Missing  💰 = Paid add-on  🔲 = Planned
```

### UX Teardown Template
For each competitor's key flow (signup, onboarding, core task):
- Screenshot each step
- Note friction points
- Note delightful moments
- Count steps to completion
- Measure cognitive load

## User Interviews

### Interview Structure (45-60 min)
```
5 min:  Introduction, consent, rapport building
10 min: Background questions (role, context, current tools)
20 min: Core questions (goals, pain points, workflows)
10 min: Specific scenarios (show prototypes, ask about features)
5 min:  Closing (anything else, next steps)
```

### Question Types
**Open-ended** (prefer these):
- "Walk me through how you currently handle [task]"
- "What's the most frustrating part of [process]?"
- "What would your ideal solution look like?"

**Follow-up probes**:
- "Can you tell me more about that?"
- "Why is that important to you?"
- "What happened next?"

**Avoid**:
- Leading: "Don't you think X would be better?" → "How would X compare?"
- Binary: "Do you like this?" → "What do you think about this?"
- Hypothetical: "Would you use X?" → "When was the last time you needed X?"

### Recruitment
- 5-8 interviews per persona is sufficient for pattern saturation
- Mix of existing users + potential users
- Compensate participants fairly (gift cards, product credits)

## Surveys

### Survey Design Rules
- **Keep short**: 5-10 minutes max (10-15 questions)
- **One question per screen**: Mobile-friendly
- **Mix question types**: Multiple choice, scale (1-5), open-ended (max 2)
- **Avoid leading questions**: Neutral wording
- **Required fields**: Only truly essential questions

### Useful Question Types
```
Likert Scale (satisfaction/agreement):
"How satisfied are you with [feature]?"
1 - Very unsatisfied  2 - Unsatisfied  3 - Neutral  4 - Satisfied  5 - Very satisfied

NPS (Net Promoter Score):
"How likely are you to recommend [product] to a colleague?"
0 -------- 6 (Detractors) | 7-8 (Passive) | 9-10 (Promoters)

Task importance:
"How important is [feature] to your daily workflow?"
Not important - Slightly - Moderately - Very - Essential

Open-ended:
"What is the one thing you would change about [product]?"
```

### Sample Size
- Quantitative insights: 100+ responses minimum
- Qualitative patterns: 30-50 responses can show trends
- Statistical significance for A/B: Use sample size calculators

## Research Synthesis

### Affinity Mapping
1. Write each insight on a sticky note (physical or Miro/FigJam)
2. Group related insights into clusters
3. Name each cluster (theme)
4. Prioritize themes by frequency and impact

### Priority Matrix
```
                    High Impact
                        │
        Quick Wins ─────┼───── Big Bets
                        │
    Low Effort ─────────┼──────── High Effort
                        │
        Fill-Ins ───────┼───── Money Pits
                        │
                    Low Impact
```

### Research Report Structure
```
1. Executive Summary (1 paragraph)
2. Key Findings (3-5 bullet points)
3. Methodology (who, when, how)
4. Detailed Findings (organized by theme)
5. Recommendations (prioritized, actionable)
6. Appendix (raw data, quotes, screenshots)
```

## Anti-Patterns

- **Asking users what they want**: Observe behavior, don't just listen to requests
- **Confirmation bias**: Only seeking evidence that supports your hypothesis
- **Small sample conclusions**: 2-3 interviews ≠ validated insight
- **Skipping research**: "We know our users" — always validate assumptions
- **Survey fatigue**: 30+ questions = low completion rate, unreliable data
- **Persona fiction**: Personas based on assumptions, not real research

## Checklist

- [ ] Research goals defined (what decisions will this inform?)
- [ ] Target users identified for recruitment
- [ ] Research method selected (interviews, surveys, testing)
- [ ] Interview/survey guide prepared
- [ ] 5-8 interviews conducted per persona
- [ ] Personas created from real data (2-4 archetypes)
- [ ] Journey map for primary persona's core flow
- [ ] Competitive analysis completed (3-5 competitors)
- [ ] Findings synthesized with affinity mapping
- [ ] Priority matrix for recommendations
- [ ] Research report shared with stakeholders
