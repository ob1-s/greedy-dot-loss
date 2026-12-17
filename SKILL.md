---
name: greedy-dot-loss
description: Preserve shared ChatGPT and Codex quota by doing project work in Dot first. Use when planning or executing a project, choosing whether to delegate, or investigating which usage bucket a task might affect.
---

# greedy-dot-loss

**Dot first. Escalate only the step that needs it.**

## 1. Do what you can in Dot

- Write down the deliverable and what would prove it is done. Start the reversible work rather than proposing a handoff.
- Try the least expensive route that can finish it: connected apps for source material and writes, web search for public facts, and Dot's own browser or computer when available. A terminal, a repo, or a long task does not by itself require a separate Codex or Work task.
- Read just the files or records needed. Reuse existing outputs, test results, and official sources before rerunning anything.
- Use native Dot helpers only for genuinely independent slices when permitted. Give each a distinct deliverable, an evidence requirement, and a stop condition. Integrate the answers yourself. A native helper is not the same as a separate Work or Codex task. Do not create a subtask just because another agent is available.
- Finish all unblocked parts directly. Leave paused automations paused unless asked to resume them.

## 2. Escalate only on a concrete blocker

Before starting a separate Work or Codex task, identify the missing capability and the smallest step that needs it. Tell the user what is already done, what the delegated step will deliver, which quota it can use, and whether the cost is unknown. Get approval unless the user has explicitly authorized that bounded delegation.

- Default to **GPT-6.3 Astra Light** (Low in the Codex CLI); use **Medium** only when the step warrants it. If neither permitted setting is available or verifiable, stop and ask instead of silently raising effort or swapping models.
- Give the task a short brief: exact inputs and paths, relevant decisions, acceptance checks, allowed changes, and stop conditions. Point to prior outputs instead of pasting full transcripts. Reuse a suitable existing task where practical; avoid duplicate threads and blind retries.
- Keep stable context stable. Reuse the same references and relevant results; do not assume a cache hit, a specific discount, or that another product's cache transfers.
- Start with the narrowest useful test. Stop once evidence satisfies the acceptance checks, when blocked, or when the approved scope changes. Do not restart or expand work automatically. Report results, verified changes, and remaining blockers.

## 3. Measure what you can, without inventing a price

OpenAI's [shared-usage documentation](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits) currently says direct Dot work does not draw from the shared ChatGPT/Codex allowance, but a separate task started in ChatGPT or Codex does. Direct work and native helpers may still be subject to Dot's own limits. Check current documentation if the policy is material. Do not call Dot unlimited or promise a fixed number of native helper calls.

- If the account exposes usage, record the shared windows and reset times before and after delegated work. Label the readout as rounded. Do not turn a percentage into tokens, dollars, or a number of future jobs.
- To test direct Dot work, record a baseline with no reset imminent. Keep other shared-pool activity idle if the user chooses, including scheduled tasks. Run a representative Dot-only workflow, record what ran, and recheck the same windows. Do not spend shared quota just to create a control unless authorized.
- An unchanged reading means **no visible drop**, not proof of zero use. A drop does not establish causation if other activity, delayed reporting, or a reset could explain it. Never attribute usage already missing at baseline to the test.
- If the meter is unavailable, say so. Estimate relative scope (one small check vs. a multi-step build), not an exact quota cost.

## 4. Learn from real projects

Keep a short record: `deliverable | route | blocker, if any | quota before/after | result`. Adjust the workflow when a real attempt shows it is too broad, too expensive, or missing a useful Dot route. Keep private project details, account readings, and credentials out of public revisions.
