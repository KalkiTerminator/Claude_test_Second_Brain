# Claude Code Executive Assistant — Second Brain

An AI-powered executive assistant and "second brain" built entirely on [Claude Code](https://docs.anthropic.com/en/docs/claude-code). It manages priorities, tracks goals, runs deep research, coordinates team tasks, and connects to tools like Notion, Slack, and Gamma — all from your terminal.

This isn't a traditional app with a UI. It's a **structured workspace** that turns Claude Code into a persistent, context-aware executive assistant that gets smarter over time.

## What It Does

| Capability | How |
|---|---|
| **Priority & goal tracking** | Context files (`context/`) keep the assistant aware of what matters right now |
| **Deep research** | `/research <topic>` runs multi-round research via Perplexity API and saves findings |
| **Team task tracking** | Proactively reminds you to log delegated tasks and follow up |
| **Decision logging** | Append-only decision log captures the *why* behind important calls |
| **Connected tools** | Notion, Slack, and Gamma via MCP connectors — read, write, and create from the terminal |
| **Persistent memory** | Claude Code remembers preferences, patterns, and learnings across sessions |
| **Project management** | Structured project folders with status tracking |

## Architecture

```
.
├── CLAUDE.md                  # Main system prompt — defines assistant behavior
├── context/                   # Who you are, what you're working on, current goals
│   ├── me.md                  # About you
│   ├── work.md                # Business / career context
│   ├── team.md                # Key people and when to loop them in
│   ├── current-priorities.md  # What matters right now (update often)
│   └── goals.md               # Quarterly goals and milestones
├── projects/                  # Active workstreams, each with a README.md
├── decisions/
│   └── log.md                 # Append-only decision log
├── references/                # Research outputs, SOPs, examples
├── templates/                 # Reusable templates (session summaries, etc.)
├── archives/                  # Old material — nothing gets deleted, just filed
├── .claude/
│   ├── skills/                # Custom skills (like /research)
│   └── rules/                 # Behavioral rules (communication style, team tracking)
├── .env.example               # Required environment variables
└── .gitignore                 # Keeps secrets and local files out of git
```

## Getting Started

### Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- Python 3.12+ (for the project scaffold — not strictly required for the assistant)
- A [Perplexity API key](https://docs.perplexity.ai/) (for the `/research` skill)

### Setup

1. **Clone the repo**
   ```bash
   git clone git@github.com:KalkiTerminator/Claude_test_Second_Brain.git
   cd Claude_test_Second_Brain
   ```

2. **Set up your environment variables**
   ```bash
   cp .env.example .env
   # Edit .env and add your Perplexity API key
   ```

3. **Personalize your context files**

   Edit the files in `context/` to match your own situation:
   - `context/me.md` — your name, role, timezone, priorities
   - `context/work.md` — what you do, your tools, career focus
   - `context/team.md` — key people you work with
   - `context/current-priorities.md` — what you're focused on right now
   - `context/goals.md` — quarterly goals and milestones

4. **Launch Claude Code**
   ```bash
   claude
   ```

   That's it. Claude Code reads `CLAUDE.md` automatically and becomes your executive assistant.

### Optional: Connect MCP Tools

To connect Notion, Slack, or Gamma, configure them as MCP servers in your Claude Code settings. See the [Claude Code MCP docs](https://docs.anthropic.com/en/docs/claude-code/mcp) for setup instructions.

## Usage

Once running, just talk to your assistant naturally:

```
> What are my current priorities?
> /research AI hardware supply chain trends in India
> Remind me to follow up with Mark about the vendor contracts
> Draft a Slack message to Julie about the Q2 revenue target
> Log a decision: we're switching to monthly billing cycles because annual contracts slow down onboarding
```

### Key Commands

| Command | What It Does |
|---|---|
| `/research <topic>` | Runs deep research via Perplexity and saves results to `references/` |
| Natural language | Everything else — ask questions, delegate tasks, draft messages, update priorities |

### How Memory Works

Claude Code automatically remembers your preferences, patterns, and corrections across sessions. You can also explicitly ask it to remember things:

```
> Remember that I prefer bullet points over long paragraphs
> Remember that Mark handles all vendor communications
```

## Customizing for Your Own Use

This project is designed to be forked and personalized. Here's what to change:

1. **`context/` files** — Replace with your own info (this is the most important step)
2. **`CLAUDE.md`** — Adjust the system prompt if you want different assistant behavior
3. **`projects/`** — Replace with your own active workstreams
4. **`.claude/rules/`** — Add or modify behavioral rules
5. **`.claude/skills/`** — Build new skills as recurring workflows emerge
6. **`decisions/log.md`** — Start fresh with your own decisions

### Building New Skills

Skills are created organically when you notice a recurring workflow. Each skill lives in `.claude/skills/<skill-name>/SKILL.md` and defines:
- What triggers it
- Step-by-step instructions for Claude Code
- Output format and where to save results

See [.claude/skills/research/SKILL.md](.claude/skills/research/SKILL.md) for a complete example.

## Security Notes

- **API keys** are stored in `.env` which is gitignored — never committed
- **`CLAUDE.local.md`** is for private local overrides — also gitignored
- **`.claude/settings.local.json`** contains local Claude Code settings — gitignored
- The assistant always **asks for confirmation** before sending external messages or creating public content

If you fork this repo, double-check that your `.env` file is not tracked before pushing.

## License

MIT — fork it, personalize it, make it yours.
