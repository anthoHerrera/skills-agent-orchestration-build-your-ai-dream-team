# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer, breaks the request into phases, assigns non-overlapping file scopes, resolves dependencies, and verifies the integrated result. It does not implement the work itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and relevant documentation, identifies dependencies and edge cases, and produces an implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the assigned application code and support configuration, follows repository patterns, adds testable behavior, and validates the result. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, and styling, with deterministic hooks and a polished Project Pulse frontend. | `.github/agents/designer.agent.md` |
