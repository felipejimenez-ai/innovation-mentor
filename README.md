# Innovation Mentor

Your AI-powered entrepreneurship mentor for startup bootcamps.

## What Does Innovation Mentor Do?

Innovation Mentor transforms any AI chatbot (ChatGPT, Claude, Perplexity, or even free apps on your phone) into an **entrepreneurship mentor** that guides students through the complete startup journey — from defining their customer to validating their MVP.

Think of it as adding "superpowers" to any AI: it now understands the Innovator's Framework and guides students through building a startup step by step.

## Why Is It Different?

| Typical AI | Innovation Mentor |
|-----------|---------------|
| Generic advice | Framework-backed guidance |
| "Follow your passion" | Jobs-to-be-Done structured questions |
| "Build something great" | Specific experiments to run |
| One-size-fits-all | Router routes to the right skill |
| No context | Remembers your stage in the bootcamp |

## Two Ways to Use Innovation Mentor

### Way 1: Quick Start (Anyone — Works Everywhere)

**Best for:** Non-technical users, phone users, first-time users

**What you need:** Any AI app on your phone (ChatGPT, Claude, Perplexity, or even the free versions)

**How it works:**

1. Open any AI app on your phone
2. Copy and paste the prompt below
3. Start chatting about your startup idea

**The Router Prompt (copy and paste):**

> Act as an Innovation Mentor. I'm working on a startup idea for a bootcamp. Guide me through defining my customer, validating my problem, and designing experiments. Ask me one question at a time. Start with: Who is your primary customer and what problem do they have?

That's it. Now the AI guides you through the Framework. Each session starts fresh, but it works immediately.

---

### Way 2: Full Installation (Maximum Potential)

**Best for:** Technical users who want the full experience

**What you need:** Claude Code, OpenCode, Codex, Cursor, or Windsurf

**How it works:**

1. Install the skill once
2. Every new chat automatically loads Innovation Mentor
3. Router remembers context across sessions
4. Can switch between skills seamlessly

**Installation:**

```bash
# OpenCode
npx skills add your-repo/innovation-mentor

# Claude Code
claude plugin marketplace add your-repo/innovation-mentor

# Cursor / Windsurf
npx skills add your-repo/innovation-mentor -a cursor
```

Or manually copy the `skills/` folder to your AI's configuration folder.

**Full potential:**
- Router auto-selects the right skill based on your question
- Context preserved between sessions
- All 4 skills working together
- No need to paste prompts each time

## The Four Skills

| Skill | Purpose | What It Gives You |
|-------|---------|----------------|
| **frame-jtbd** | Customer Discovery | Your customer's job-to-be-done in their own words |
| **validate-method** | Testing | Experiments to run, hypotheses to test |
| **discover-problem** | Market Analysis | Disruption risk assessment |
| **discovery-dna** | Idea Generation | Discovery skills practice |

### How the Router Works

The main `SKILL.md` acts like a smart assistant:

```
Student: "I don't know what to do next"
Router: "What stage are you in?"

Student: "I have an idea but don't know my customer"
Router → routes to frame-jtbd
→ asks: "Who is your primary customer?"

Student: "How do I validate my idea?"
Router → routes to validate-method
→ asks: "What's your biggest assumption?"

Student: "I'm stuck on ideas"
Router → routes to discovery-dna
→ activates questioning/associating skills
```

## The Bootcamp Journey

Designed for 9-week entrepreneurship bootcamps:

| Week | Stage | What You Do | Skill to Use |
|------|-------|-----------|-------------|
| 1-2 | Problem | Define your customer | frame-jtbd |
| 3-4 | Validation | Run experiments | validate-method |
| 5-6 | Solution | Build prototype | discovery-dna |
| 7-8 | Iteration | Generate + test | validate-method |
| 9 | Disruption | Market check | discover-problem |

## The Research Behind It

Innovation Mentor is based on four foundational books:

| Book | Author | Skill |
|------|--------|-------|
| **The Innovator's Dilemma** | Clayton Christensen | discover-problem |
| **The Innovator's Solution** | Christensen & Raynor | frame-jtbd |
| **The Innovator's DNA** | Dyer, Gregersen & Christensen | discovery-dna |
| **The Innovator's Method** | Furr & Dyer | validate-method |

### What is the Innovator's Framework?

It's a structured approach to entrepreneurship that combines:
- Jobs-to-be-Done (understand the customer's job)
- Discovery skills (question, observe, network, experiment, associate)
- Validation process (build-measure-learn loop)
- Disruption assessment (understand market dynamics)

### Why These Books?

These are the same frameworks taught at:
- Harvard Business School
- Stanford's Technology Ventures Program
- Top entrepreneurship programs worldwide

Now students access this knowledge through AI.

## For Bootcamp Leaders

### How to Demo Tomorrow

**Quick demo (2 minutes):**

1. Open ChatGPT on your phone
2. Paste the router prompt
3. Use a student's real challenge
4. Show how AI guides them through Framework

**Full demo (10 minutes):**

1. Show both approaches (phone + CLI)
2. Run through all 4 skills
3. Show skill switching
4. Leave with copy-paste prompts for students

### What to Tell Students

> "This is Innovation Mentor — your AI-powered entrepreneurship guide. Use it on your phone for quick help, or install it for full capabilities. It knows the Innovator's Framework and will guide you through building your startup."

## Common Questions

### "Do I need to pay for anything?"

No. The phone approach works with free AI plans (ChatGPT free, Claude free, etc.).

### "Is my data safe?"

Your conversations stay with your AI provider. This repo contains only prompts and instructions.

### "Does it work in Spanish?"

Yes. The skills work in both English and Spanish. The AI will respond in whatever language you use.

### "What if I'm stuck?"

Just tell the AI: "I'm stuck" or "I don't know what to do next" — it will guide you through the Framework.

## Quick Reference: Copy-Paste Prompts

### Full Router (recommended)
> Act as an Innovation Mentor. I'm working on a startup idea for a bootcamp. Guide me through defining my customer, validating my problem, and designing experiments. Ask me one question at a time. Start with: Who is your primary customer and what problem do they have?

### Customer Discovery Only
> Act as a JTBD (Jobs-to-be-Done) coach. Help me define my customer's job-to-be-done using the format: "When [context], I want to [progress], so I can [outcome]". Ask about: customer segment, triggering situation, functional/emotional/social goals.

### Validation Only
> Act as an Innovator's Method coach. Help me validate my startup idea. First ask: What's your biggest untested assumption? Then design an experiment to test it.

### Discovery Skills Only
> Act as an Innovator's DNA coach. Help me practice the five discovery skills: questioning, observing, networking, experimenting, associating. Start with a self-assessment.

## Repository Structure

```
innovation-mentor/
├── README.md                   # This file
├── SKILL.md                 # Main router (for installations)
├── skills/
│   ├── frame-jtbd.md        # Customer discovery skill
│   ├── validate-method.md   # Validation skill
│   ├── discover-problem.md  # Disruption skill
│   └── discovery-dna.md   # Idea generation skill
└── research/
    └── *.md               # Book research
```

## License

MIT — Built for entrepreneurship education.

## Credits

Created for:
- Uniandes Achievers Lab
- EAN Entrepreneurship Bootcamp
- Any startup program

Based on the Innovator's Framework by Christensen, Dyer, Furr, and colleagues.