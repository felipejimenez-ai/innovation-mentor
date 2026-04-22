# Innovation Mentor

Your AI-powered entrepreneurship mentor — built on the Innovator's Framework.

## What Is Innovation Mentor?

Innovation Mentor is an **installable AI skill** that transforms any AI chatbot (ChatGPT, Claude, Perplexity, OpenCode, Codex) into a smart entrepreneurship mentor.

It guides anyone through the complete journey of building a startup — from identifying a problem to validating a solution — using the same frameworks taught at Harvard, Stanford, and top business schools worldwide.

### Who Is It For?

- **Anyone with an idea** who wants to validate it
- **Founders** building their first startup
- **Intrapreneurs** innovating inside companies
- **Students** in entrepreneurship bootcamps
- **Mentors** who want a Framework guide

If you have a problem to solve or an idea to test — this is for you.

## Why Is It Different?

Most AI gives generic advice: "Follow your passion" or "Build something great."

Innovation Mentor gives you **structured, Framework-backed guidance** based on four foundational books:

| What You Get | Why It Matters |
|-------------|--------------|
| Jobs-to-be-Done framing | Know exactly what job your customer hires your product to do |
| Specific experiments to run | Test assumptions, not opinions |
| Discovery skills practice | Generate ideas through questioning, observing, networking |
| Disruption risk assessment | Understand if you're disrupting or competing |

It's not just a chatbot — it's a **router** that knows which skill to activate:

```
You: "I don't know what to do next"
Innovation Mentor: "Where are you in your journey?"

You: "I have an idea but don't know my customer"
Innovation Mentor → routes to frame-jtbd
→ guides you through customer discovery

You: "How do I validate this?"
Innovation Mentor → routes to validate-method
→ helps you design experiments and hypotheses

You: "I'm stuck"
Innovation Mentor → routes to discovery-dna
→ activates idea-generation skills
```

## The Full Approach (Recommended)

Install once, use forever. This gives you the full potential:

### What You Get

- Router auto-selects the right skill based on your question
- Context preserved between sessions
- All 4 skills working together
- Seamless skill switching
- No need to paste prompts each time

### Installation

```bash
# OpenCode
npx skills add your-repo/innovation-mentor

# Claude Code
claude plugin marketplace add your-repo/innovation-mentor

# Cursor / Windsurf
npx skills add your-repo/innovation-mentor -a cursor

# Codex
Clone repo → /plugins → search "Innovation Mentor"
```

Or manually copy the `skills/` folder to your AI's configuration folder.

## The Copy-Paste Approach (Quick Access)

If you can't install, you can still use the skills — but this gives you a single session without persistent context:

1. Open any AI (ChatGPT, Claude, Perplexity)
2. Copy and paste the **Router Prompt** below
3. Start your session

**Router Prompt:**

> Act as an Innovation Mentor. I'm working on a problem/idea I want to solve. Guide me through the Innovator's Framework: define my customer, validate my problem, and design experiments. Ask me one question at a time.

## The Four Skills

Installed together, they form a complete entrepreneurship methodology:

### 1. frame-jtbd — Customer Discovery
**Based on:** The Innovator's Solution (Christensen & Raynor)
**What it does:** Helps you define your customer's Job-to-be-Done — the core progress they want to make when they hire a product.

**Output:** JTBD statement in the format: "When [context], I want to [progress], so I can [outcome]"

### 2. validate-method — Validation Process
**Based on:** The Innovator's Method (Furr & Dyer)
**What it does:** Turns your assumptions into testable hypotheses and experiments.

**Output:** Hypothesis + experiment design + success metrics

### 3. discover-problem — Market Analysis
**Based on:** The Innovator's Dilemma (Christensen)
**What it does:** Assesses whether your idea is disruptive or just sustaining innovation.

**Output:** Disruption risk rating + strategic options

### 4. discovery-dna — Idea Generation
**Based on:** The Innovator's DNA (Dyer, Gregersen & Christensen)
**What it does:** Practices the five discovery skills: questioning, observing, networking, experimenting, associating.

**Output:** Discovery skills self-assessment + action plan

## The Research Behind It

These skills are extracted from four foundational books:

| Book | Author | Skill | Core Concept |
|------|--------|-------|-------------|
| **The Innovator's Dilemma** | Clayton Christensen | discover-problem | Why good companies fail |
| **The Innovator's Solution** | Christensen & Raynor | frame-jtbd | Jobs-to-be-Done |
| **The Innovator's DNA** | Dyer, Gregersen & Christensen | discovery-dna | 5 discovery skills |
| **The Innovator's Method** | Furr & Dyer | validate-method | Build-Measure-Learn |

### Why These Books?

These frameworks are taught at:
- Harvard Business School
- Stanford's Technology Ventures Program
- Top entrepreneurship programs worldwide

Now anyone can access this knowledge through AI — without reading 4 books.

## The Bootcamp Journey

Designed for 9-week programs, but adaptable to any timeline:

| Week | Stage | What You Do | Skill to Use |
|------|-------|-----------|-------------|
| 1-2 | Problem | Define your customer + job-to-be-done | frame-jtbd |
| 3-4 | Validation | Run experiments | validate-method |
| 5-6 | Solution | Build + test prototype | discovery-dna |
| 7-8 | Iteration | Generate + test ideas | validate-method |
| 9 | Disruption | Assess market risk | discover-problem |

## Quick Reference: Copy-Paste Prompts

### Full Router (recommended for any AI)
> Act as an Innovation Mentor. I'm working on a problem/idea I want to solve. Guide me through the Innovator's Framework: define my customer, validate my problem, and design experiments. Ask me one question at a time.

### Customer Discovery Only
> Act as a JTBD (Jobs-to-be-Done) coach. Help me define my customer's job-to-be-done using the format: "When [context], I want to [progress], so I can [outcome]". Ask about: customer segment, triggering situation, functional/emotional/social goals.

### Validation Only
> Act as an Innovator's Method coach. Help me validate my startup idea. First ask: What's your biggest untested assumption? Then design an experiment to test it with real customers.

### Discovery Skills Only
> Act as an Innovator's DNA coach. Help me practice the five discovery skills: questioning, observing, networking, experimenting, associating. Start with a self-assessment: Which skill do you naturally default to, and which do you avoid?

## Common Questions

### "Do I need to pay for anything?"

No. The copy-paste prompts work with free AI plans. Full installation requires CLI tools, which are free.

### "Is my data safe?"

Your conversations stay with your AI provider. This repo contains only prompts and instructions — no data collection.

### "Does it work in Spanish?"

Yes. The skills respond in whatever language you use.

### "What if I'm stuck?"

Just say: "I'm stuck" or "I don't know what to do next" — Innovation Mentor will guide you through the Framework.

## Repository Structure

```
innovation-mentor/
├── README.md                   # This file
├── SKILL.md                 # Main router
├── skills/
│   ├── frame-jtbd.md        # Customer discovery
│   ├── validate-method.md   # Validation process
│   ├── discover-problem.md  # Disruption assessment
│   └── discovery-dna.md   # Discovery skills
└── research/
    └── *.md               # Book research
```

## License

MIT — Built for anyone who wants to build something.

## Credits

Based on the Innovator's Framework by Christensen, Dyer, Furr, and colleagues.

Created for entrepreneurship education — at bootcamps, universities, and for anyone with an idea.