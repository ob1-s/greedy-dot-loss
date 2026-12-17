---
name: greedy-dot-loss
description: Preserve shared ChatGPT and Codex quota by doing project work in Dot first. Use when planning or executing a project, choosing whether to delegate, or investigating which usage bucket a task might affect.
---

# greedy-dot-loss

**Dot first. Escalate only the step that needs it.**

## 1. Do what you can in Dot

- Write down the deliverable and what would prove it is done. Start the reversible work rather than proposing a handoff.
- Start with routes that do not require the shared allowance: connected apps for source material and writes, web search for public facts, and Dot's own browser or computer when available. A terminal, a repo, or a long task does not by itself require a separate Codex or Work task.
- Read just the files or records needed. Reuse existing outputs, test results, and official sources before rerunning anything.
- Finish all unblocked parts directly. Leave paused automations paused unless asked to resume them.

## 2. Scale reasoning with native Dot helpers

- Make intelligent delegation the default. On each task, look for a useful way to spend more test-time reasoning: parallel research, independent solution attempts, adversarial review, edge-case tests, or a second verification pass. Helpers can work on the same hard question from different angles; don't require independent deliverables.
- Scale with complexity, uncertainty, and stakes. Use one helper when a second look can help; as the work deepens, fan out to **up to six concurrent native helpers**, or the platform's lower limit. Reassess after each pass and use another round when disagreements or gaps remain. Don't pad trivial work with duplicate votes.
- Give each helper a clear angle, the necessary inputs, and an evidence standard. When independent judgment matters, don't lead helpers with your preferred answer. Compare reasoning and primary evidence, investigate disagreements, and verify consequential claims or changes before delivering. Agreement is not verification.
- Conserve the shared pool, **not reasoning or verification**. Native Dot helpers are not separate Work or Codex tasks. Don't substitute a shared-pool task if native helpers are unavailable without following the escalation rule.

## 3. Escalate only on a concrete blocker

Before starting a separate Work or Codex task, identify the missing capability and the smallest step that needs it. Tell the user what is already done, what the delegated step will deliver, which quota it can use, and whether the cost is unknown. Get approval unless the user has explicitly authorized that bounded delegation.

- Default to **GPT-6.3 Astra Light** (Low in the Codex CLI); use **Medium** only when the step warrants it. If neither permitted setting is available or verifiable, stop and ask instead of silently raising effort or swapping models.
- Give the task a short brief: exact inputs and paths, relevant decisions, acceptance checks, allowed changes, and stop conditions. Point to prior outputs instead of pasting full transcripts. Reuse a suitable existing task where practical; avoid duplicate threads and blind retries.
- Keep stable context stable. Reuse the same references and relevant results; do not assume a cache hit, a specific discount, or that another product's cache transfers.
- Start with a focused test, then broaden verification to cover plausible failure modes. Stop once the evidence satisfies the acceptance checks, when blocked, or when the approved scope changes. Do not restart or expand work automatically. Report results, verified changes, and remaining blockers.

## 4. Measure what you can, without inventing a price

OpenAI's [shared-usage documentation](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits) currently says direct Dot work does not draw from the shared ChatGPT/Codex allowance, but a separate task started in ChatGPT or Codex does. Direct work and native helpers may still be subject to Dot's own limits. Check current documentation if the policy is material. Do not call Dot unlimited or promise a fixed number of native helper calls.

- If the account exposes usage, record the shared windows and reset times before and after delegated work. Label the readout as rounded. Do not turn a percentage into tokens, dollars, or a number of future jobs.
- To test direct Dot work, record a baseline with no reset imminent. Keep other shared-pool activity idle if the user chooses, including scheduled tasks. Run a representative Dot-only workflow, record what ran, and recheck the same windows. Do not spend shared quota just to create a control unless authorized.
- An unchanged reading means **no visible drop**, not proof of zero use. A drop does not establish causation if other activity, delayed reporting, or a reset could explain it. Never attribute usage already missing at baseline to the test.
- If the meter is unavailable, say so. Estimate relative scope (one small check vs. a multi-step build), not an exact quota cost.

## 5. Learn from real projects

Keep a short record: `deliverable | route | blocker, if any | quota before/after | result`. Adjust the workflow when a real attempt shows it is too broad, too expensive, or missing a useful Dot route. Keep private project details, account readings, and credentials out of public revisions.
