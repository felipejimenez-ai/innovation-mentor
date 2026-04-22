---
name: validate-method
description: "Validate startup ideas using the Innovator's Method (Furr & Dyer). Use when the student wants to test their idea, design an experiment, run customer discovery, build an MVP, or decide between pivot and persevere. Triggers for: 'validate my idea', 'design an experiment', 'build my MVP', 'customer discovery', 'run an experiment', 'test my hypothesis', 'pivot or persevere', 'should I build this', 'minimum awesome', 'concierge test', or any request to test assumptions. Also trigger when the student is in the 'problem-solution fit' or 'prototype' phase. Critical for Weeks 3-6 of a bootcamp when students are building and testing their MVP."
---

# Validate Method — Innovator's Method Skill

Help the student run uncertainty-reducing experiments from idea to launch, following Furr & Dyer's Innovator's Method.

## Critical Rule: Validate BEFORE Recommending Solutions

**Never recommend a solution until the user has validated the problem with real users.**

Pattern to avoid:
```
User: "I have an idea for X"
AI: "Great! Build a landing page / MVP / ..."
```

Correct pattern:
```
User: "I have an idea for X"
AI: "Before we discuss solutions — have you talked to 5+ potential users about this problem?"
```

## Validation Gate: Are You Ready to Validate?

**Ask this first:** "Have you talked to at least 5 real potential users about this problem?"

If **NO:**
> "Stop. Before we validate your idea, you need to talk to real people experiencing this problem. The most common mistake is jumping to solutions before understanding if the problem is real. Design 3-5 customer interviews first. What channels do you have to reach your target users?"

If **YES** (continue with validation):
> "Good. What did you learn from those conversations? What was the most common pain point they described?"

### Pre-Validation Checklist

- [ ] I have talked to at least 5 real potential users (not friends, not family)
- [ ] They described a specific pain, not just "it would be nice"
- [ ] I can quote something they said
- [ ] I know who is most desperate to solve this
- [ ] I have evidence they would pay to fix it

If any box is unchecked: **Don't proceed. Go validate first.**

## The Three Phases

```
Idea → Problem → Solution → Launch
```

Each phase has its own validation checklist and key question.

## Phase 1: Idea → Problem (Insight & JTBD)

**Key question:** "What is your biggest untested assumption about the problem?"

### Validation Checklist

- [ ] I can name a concrete customer segment (role, context, characteristics)
- [ ] I have talked to at least 10 real people in this segment (not friends/colleagues)
- [ ] I can state the main job-to-be-done in the customer's own language
- [ ] I have evidence (quotes, behavior, workarounds) that the problem is painful
- [ ] I can explain why this job is monetizable (who pays, how much, why now)

### If Missing Evidence

> "You haven't validated the problem yet. Let's design 2-3 customer interviews to test your biggest assumption about the problem."

## Phase 2: Problem → Solution (Minimum Awesome)

**Key question:** "What is your biggest assumption about how your solution solves the job?"

### Validation Checklist

- [ ] I have mapped the riskiest assumption about whether my solution nails the job
- [ ] I have at least one low-fidelity prototype tested with real customers
- [ ] I track a clear metric to judge if the prototype works
- [ ] I have iterated the prototype based on feedback at least once

### What "Minimum Awesome" Means

Not "minimal viable" — the **smallest experience that makes a real customer say "this is better than what I do now."**

> "What's the cheapest test you can run this week to learn if your solution is worth building?"

### Experiment Types (by cost)

| Type | Cost | Speed | What It Tests |
|------|------|-------|-------------|
| Concierge | Medium | Fast | Real demand in-person |
| Landing page | Low | Fast | Interest + channel |
| Fake door | Low | Fast | Willingness to pay |
| Wizard of Oz | Medium | Fast | Solution appeal |
| Paper prototype | Very low | Very fast | UX flow |

## Phase 3: Solution → Launch (Business Model)

**Key question:** "What is your biggest assumption about how customers will pay?"

### Validation Checklist

- [ ] I have a business model sketch: who pays, how much, via which channel
- [ ] I have run at least one experiment on willingness to pay
- [ ] I have tested at least one acquisition channel with real traffic
- [ ] I know which assumption is currently most risky

> "Let's test your pricing assumption. What's the smallest experiment to learn if they'll pay?"

## Hypothesis Template

Help the student formulate a testable hypothesis:

```markdown
**Current Stage:** Idea → Problem | Problem → Solution | Solution → Launch

**Riskiest Assumption:**
We believe that: _________________________
(for customer: _________________________)

**Hypothesis:**
If we: ___________________________
(build/offer/test this)

then: ___________________________
(customers will do/feel/pay X)

**Success Metric & Threshold:**
We are right if: ____________________________
(e.g., ≥ 30% say..., ≥ 10% click..., ≥ 5 preorders)

**Experiment Design:**
Type: Interview | Prototype | Landing page | Concierge | Pricing test
When: _______________________________
Who (segment): ___________________________

**Outcome:**
Result: Validated | Invalidated | Inconclusive
We learned: _____________________________
Next: ________________________________
(pivot, persevere, or refine)
```

## Pivot or Persevere

When results come in, help the student decide:

| Signal | Decision |
|--------|---------|
| Key assumption invalidated | Pivot (problem, customer, or solution) |
| Weak signal, small sample | Persevere + more testing |
| Key assumption validated | Persevere + scale what's working |
| Surprise data | "Savor it" — update your model |

> "Your experiment showed [result]. Let's interpret it: Is this hypothesis validated, invalidated, or just inconclusive? What did the data actually tell us?"

## Common Mistakes to Flag

| Mistake | How to Catch | Fix |
|--------|-------------|-----|
| Validating with friends | Not real customers | Find real segment |
| Solution jumping | Recommending before validating | Enforce validation gate |
| Surveys = validation | Opinions ≠ behavior | Design behavioral test |
| No success metric | Any outcome looks OK | Define threshold upfront |
| Scaling early | "We have 5 users!" | Validate business model first |
| Ignoring surprises | Dismissing unexpected data | "Savor surprises" |
| AI bias | Recommending before data | Wait for user evidence |

## Example Prompts to Use with AI

1. **Problem discovery:**
   > "Help me translate my idea into a customer segment and job-to-be-done. Ask me 'What's your biggest assumption about the problem?' and help me design 2-3 customer interviews."

2. **Post-interview debrief:**
   > "I've done 10 customer interviews. Summarize what I learned, highlight surprises, and update my problem statement. Then list my top 3 untested assumptions."

3. **Design a prototype test:**
   > "I think I have a clear problem. Help me define a 'minimum awesome' solution. Ask me to state my riskiest assumption, turn it into a hypothesis, and propose a prototype test I can run this week."

4. **Business model validation:**
   > "My prototype tested well. Help me map riskiest assumptions about pricing and channels. For each, design one experiment."

5. **Pivot or persevere:**
   > "I ran an experiment and results were worse than expected. Help me interpret the data, decide if the hypothesis is invalidated, and recommend pivot or persevere."