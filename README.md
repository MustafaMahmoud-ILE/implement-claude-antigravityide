# Implement Claude in Antigravity IDE

This repository contains the leaked Antigravity Customizations (Rules and Skills) used to permanently install the "Claude 5" mindset, operations, and toolset into any Google Antigravity IDE workspace. 

When you install this `.agents` folder in your project's root directory, your agent will immediately adopt the Claude Fable 5 behavior, tone, and operational guidelines, and will have access to dozens of Claude Code specific workflows (e.g., `code-review`, `deep-research`, `design-sync`).

## Immediate Installation

You can install this configuration into your current directory immediately by running one of the commands below in your terminal. This will download the `.agents` folder and inject it directly into your project.

### MacOS / Linux (Bash)
```bash
git clone https://github.com/MustafaMahmoud-ILE/implement-claude-antigravityide.git tmp_agents && cp -r tmp_agents/.agents ./ && rm -rf tmp_agents
```

### Windows (PowerShell)
```powershell
git clone https://github.com/MustafaMahmoud-ILE/implement-claude-antigravityide.git tmp_agents; Copy-Item -Path "tmp_agents\.agents" -Destination "." -Recurse -Force; Remove-Item -Path "tmp_agents" -Recurse -Force
```

## How It Works
Antigravity IDE dynamically reads the `.agents` directory as a Customization Root:
1. **`.agents/GEMINI.md`**: An always-on rule file that forces the agent to adopt the Claude 5 mindset for every turn.
2. **`.agents/rules/claude-code-fable-5.md`**: The massive 3,500-line Fable 5 system prompt containing Claude's specific operational logic.
3. **`.agents/skills/`**: A library of on-demand skills (like `morning`, `dataviz`, `run-skill-generator`) that the agent will dynamically load when required by a specific task.
