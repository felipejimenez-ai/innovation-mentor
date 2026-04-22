# Innovation Mentor

Your AI-powered entrepreneurship mentor — built on Harvard, Stanford, MIT Sloan, INSEAD, Brigham Young University, Deloitte Research, and Marriott School.

## What Is It?

An installable AI skill with a **Router** that auto-selects the right question based on your answer.

- You don't select skills — the Router knows which one to use
- Based on 4 books that define how top startups are built
- Same framework taught at Harvard, Stanford, top business schools

## The Research (What Makes It Different)

| Book                     | Authors                                          | Institutions                                           |
|--------------------------|--------------------------------------------------|--------------------------------------------------------|
| **The Innovator's Dilemma**  | Clayton M. Christensen                           | Harvard Business School                                |
| **The Innovator's Solution** | Clayton M. Christensen; Michael E. Raynor        | Harvard Business School; Deloitte Research             |
| **The Innovator's DNA**      | Jeff Dyer; Hal Gregersen; Clayton M. Christensen | Brigham Young University; MIT Sloan; Harvard Business School |
| **The Innovator's Method**   | Nathan Furr; Jeff Dyer                           | INSEAD; Brigham Young University Marriott School       |

This isn't generic advice. It's structured methodology from 4 foundational books.

## Installation

```bash
npx skills add https://github.com/felipejimenez-ai/innovation-mentor.git
```

### With specific agent (optional)

```bash
npx skills add https://github.com/felipejimenez-ai/innovation-mentor.git -a <agent>
```

Valid agents: amp, antigravity, augment, bob, claude-code, openclaw, cline, codebuddy, codex, command-code, continue, cortex, crush, cursor, deepagents, droid, firebender, gemini-cli, github-copilot, goose, junie, iflow-cli, kilo, kimi-cli, kiro-cli, kode, mcpjam, mistral-vibe, mux, opencode, openhands, pi, qoder, qwen-code, replit, roo, trae, trae-cn, warp, windsurf, zencoder, neovate, pochi, adal, universal

### Manual
Copy `skills/` folder to your AI config.

## How It Works

The **Router** is the main skill (SKILL.md) that auto-activates when you mention startup-related topics. It's not a separate agent — it's built into the skill's trigger system.

- "I have an idea" → "Who is your customer?"
- "How do I test this?" → "What's your biggest assumption?"
- "I'm stuck" → activates discovery skills

You don't pick skills — the skill auto-detects what you need.

## The 4 Skills

- **frame-jtbd** → Customer + job-to-be-done
- **validate-method** → Experiments + hypotheses
- **discover-problem** → Disruption assessment
- **discovery-dna** → Discovery skills practice

## License

MIT