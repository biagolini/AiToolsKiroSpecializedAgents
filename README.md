# Kiro CLI — Specialized Agents Per Project

**Author:** Carlos Biagolini-Jr.

**LinkedIn:** [https://www.linkedin.com/in/biagolini/](https://www.linkedin.com/in/biagolini/)

**Medium:** [https://medium.com/@biagolini](https://medium.com/@biagolini)

---

## Overview

This repository demonstrates how to use Kiro CLI's workspace-level agent configuration to create specialized agents for different tasks. Each agent has a specific domain and refuses to answer off-topic questions.

## Repository Structure

```
.
├── .kiro/
│   └── agents/
│       ├── infra-agent.json      # AWS Infrastructure specialist
│       └── cooking-agent.json    # Cooking specialist
├── .gitignore
└── README.md
```

## How to Test

Open two terminals side by side in this directory:

**Terminal 1 (Infrastructure agent):**
```bash
kiro-cli chat --agent infra-agent
```

**Terminal 2 (Cooking agent):**
```bash
kiro-cli chat --agent cooking-agent
```

Then send the same message to both:

```
Give me a recipe for chocolate chip cookies.
```

- The **infra-agent** will refuse and remind you it only handles AWS infrastructure
- The **cooking-agent** will happily provide the recipe

## Creating Your Own Specialized Agents

Add a JSON file to `.kiro/agents/` with your agent definition:

```json
{
  "name": "my-specialist",
  "description": "Short description of the agent's expertise.",
  "prompt": "You are a specialist in [domain]. You only answer questions about [domain]. If a user asks about anything unrelated, politely decline.",
  "tools": ["*"],
  "allowedTools": ["code", "glob", "grep", "read", "web_fetch", "web_search"]
}
```

## References

- [Kiro CLI Agent Configuration](https://kiro.dev/docs/cli/custom-agents/configuration-reference/) — Official documentation on custom agents
- [Kiro CLI Configuration](https://kiro.dev/docs/cli/chat/configuration) — How workspace vs global configuration works
