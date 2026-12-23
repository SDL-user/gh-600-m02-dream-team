# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agents that will build Mona's Project Pulse dashboard.

## Team

| Agent | Model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Coordinates the specialists, assigns file scopes, and verifies the result. | .github/agents/orchestrator.agent.md |
| Planner | Claude Opus 5.5 | Researches the repository and writes an ordered implementation plan. | .github/agents/planner.agent.md |
| Designer | Gemini 3.7 Flash | Designs the accessible dashboard UI: cards, status badges, priority cues. | .github/agents/designer.agent.md |
| Coder | GPT-5.5 | Implements the app files and support files such as .vscode/launch.json. | .github/agents/coder.agent.md |

## How the team works together

1. The Orchestrator asks the Planner for a plan.
2. The Planner defines phases, dependencies, and file ownership.
3. The Designer and Coder work only on their assigned files.
4. The Orchestrator verifies the Project Pulse dashboard. I control all git commits and pushes.