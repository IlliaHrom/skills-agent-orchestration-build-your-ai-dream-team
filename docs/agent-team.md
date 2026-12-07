# Agent team

## Custom agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

- **Orchestrator** - Coordinates the Planner, Coder, and Designer through implementation phases. It creates file-scoped assignments, sequences dependent work, allows safe parallel work, and verifies the integrated result. Target model: **Claude Opus 5.5 (copilot)**. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** - Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with validation expectations and clear file assignments. Target model: **Claude Opus 5.5 (copilot)**. Definition: `.github/agents/planner.agent.md`.
- **Designer** - Owns UI/UX, accessibility, information hierarchy, responsive behavior, visual clarity, and Project Pulse styling, including its dashboard layout and project-card affordances. Target model: **Gemini 3.7 Flash (copilot)**. Definition: `.github/agents/designer.agent.md`.
- **Coder** - Implements the planned application logic and support configuration, keeps behavior clear and testable, and validates the runnable dashboard. Target model: **GPT-5.5 (copilot)**. Definition: `.github/agents/coder.agent.md`.
