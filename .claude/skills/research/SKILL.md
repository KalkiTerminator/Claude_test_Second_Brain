# Skill: Deep Research

Triggered by: `/research <topic or question>`

## What This Does

Performs deep, context-aware research using the Perplexity API. Unlike quick web searches, this skill:

- Runs multiple rounds of research, refining queries based on intermediate findings
- Grounds everything in Sarva's context — current priorities, business, and projects
- Synthesizes findings into actionable output, not just a list of links
- Saves results to `references/` for future use

## How It Works

### Step 1: Understand the Research Context

Before making any API calls, read the relevant context files to understand *why* this research matters:

- Read `context/current-priorities.md` — what is Sarva focused on right now?
- Read `context/work.md` — what's the business context?
- Read the relevant `projects/*/README.md` if the research ties to a specific project
- Ask Sarva for clarification if the research topic is ambiguous

### Step 2: Plan the Research

Break the topic into 3-5 specific research questions. Present them to Sarva for approval before proceeding. Example:

> **Research plan for: "AI infrastructure market trends"**
> 1. What is the current market size for AI infrastructure equipment?
> 2. Who are the top 5 competitors in the AI equipment marketplace space?
> 3. What are the biggest supply chain bottlenecks for AI hardware in 2026?
> 4. What procurement trends are AI founders following?
> 5. How does this relate to our marketplace positioning?

### Step 3: Execute Research via Perplexity API

For each research question, call the Perplexity API using this approach:

```bash
curl -s https://api.perplexity.ai/chat/completions \
  -H "Authorization: Bearer $(cat .env | grep PERPLEXITY_API_KEY | cut -d '=' -f2)" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sonar-pro",
    "messages": [
      {
        "role": "system",
        "content": "You are a research assistant. Provide detailed, well-sourced answers. Include specific data points, statistics, and name your sources. Be thorough but concise."
      },
      {
        "role": "user",
        "content": "<the research question>"
      }
    ]
  }'
```

**Important:**
- Use model `sonar-pro` for deep research, `sonar` for quick lookups
- Run questions sequentially — later questions may be refined based on earlier findings
- If a response surfaces a surprising or important thread, add a follow-up question

### Step 4: Synthesize Findings

After all queries complete, synthesize into a research brief with this structure:

```markdown
# Research: <Topic>

**Date:** YYYY-MM-DD
**Requested by:** Sarva
**Context:** <why this research was needed, tied to priorities/projects>

## Key Findings
- Finding 1 (with source)
- Finding 2 (with source)
- Finding 3 (with source)

## Detailed Analysis
<Organized by research question, with depth>

## Relevance to Sarva
<How these findings connect to current priorities, business, or projects>

## Recommended Actions
1. <Specific next step>
2. <Specific next step>

## Sources
- [Source 1](url)
- [Source 2](url)
```

### Step 5: Save and Report

1. Save the full research brief to `references/research-<topic-slug>-YYYY-MM-DD.md`
2. Present a concise summary to Sarva (key findings + recommended actions)
3. Ask if any findings should be logged in `decisions/log.md` or if priorities need updating

## Tips for Better Research

- **Be specific in queries.** "AI hardware market size 2026 India" beats "AI market trends."
- **Chain queries.** Use findings from early questions to sharpen later ones.
- **Challenge assumptions.** If results contradict what we expected, flag it — that's valuable.
- **Quantify where possible.** Numbers, percentages, and timelines are more useful than vague statements.
- **Cite sources.** Every claim should trace back to a source.
