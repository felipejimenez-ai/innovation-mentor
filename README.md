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

### With specific agent (if auto-detect fails)

```bash
npx skills add https://github.com/felipejimenez-ai/innovation-mentor.git -a <agent>
```

Valid agents: opencode, cursor, windsurf, claude-code, codex, and 40+ more.

### Claude Code (alternative)

```bash
claude plugin marketplace add https://github.com/felipejimenez-ai/innovation-mentor.git
```

### Manual
Copy `skills/` folder to your AI config.

## How the Router Works

```
You: "I have an idea"
Router: "Who is your customer?"

You: "How do I test this?"
Router: "What's your biggest assumption?"

You: "I'm stuck"
Router: activates discovery-dna skill
```

## The 4 Skills

- **frame-jtbd** → Customer + job-to-be-done
- **validate-method** → Experiments + hypotheses
- **discover-problem** → Disruption assessment
- **discovery-dna** → Discovery skills practice

## License

MIT