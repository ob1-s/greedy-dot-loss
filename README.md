# greedy-dot-loss

**Dot first. Escalate only the step that needs it.**

A portable [Agent Skill](https://agentskills.io/specification) for getting project work done in OpenAI Dot without opening a separate Work or Codex task by default. It scales reasoning and verification with up to six native Dot helpers as tasks get harder. It also covers narrow Work/Codex handoffs and how to measure quota without mistaking an unchanged meter for proof of zero use.

## Use it

In a Dot chat, share the link to [SKILL.md](./SKILL.md) and say:

> Read greedy-dot-loss and use it for this project. Start in Dot. If a step truly needs Work or Codex, show me the blocker before opening a separate task.

In a client that supports Agent Skills, place the entire `greedy-dot-loss` directory in a skill location that your client scans. No scripts or installation are needed to use it as a linked workflow.

Built to be tested on real projects. When you find a step Dot can handle directly, save the route. When it can't, save the exact blocker.
