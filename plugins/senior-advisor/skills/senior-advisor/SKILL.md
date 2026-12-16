---
name: senior-advisor
description: >-
  Consult a senior engineering advisor subagent whenever the primary agent is
  stuck, uncertain about root causes or architecture, repeating failed attempts,
  or facing high-risk changes. Use proactively whenever you hit your limits
  instead of guessing.
---

# Senior Advisor

Use this skill to escalate to a read-only **Senior Advisor** subagent when you
need a second, more senior perspective. Never guess or brute-force a solution
when you are uncertain.

## When to Invoke

Invoke the Senior Advisor immediately when any of the following occur:
1. **Stuck / Repeated Failures**: Two consecutive attempts to fix a bug or
   passing a check fail, or the root cause remains unclear.
2. **Uncertainty & Blind Spots**: You are unsure which approach is idiomatic,
   safe, or aligned with the existing codebase.
3. **High-Risk Changes**: Modifying database schemas, auth/permissions, shared
   core abstractions, or performing multi-module refactors.
4. **Conflicting Signals**: Requirements, docs, and actual code contradict each
   other.

## Procedure

### 1. Stop & Package the Context Brief
Before calling the advisor, prepare a concise, honest brief containing:
- **Goal**: What you are trying to achieve.
- **What You Observed**: Exact file paths, symbols, and error outputs seen so far.
- **What You Tried**: Approaches already attempted and why they failed.
- **Specific Question**: What decision, root cause, or blind spot you need help with.

### 2. Define the Subagent (Once per Session)
If `senior-advisor` has not been defined yet in the current conversation, call
`define_subagent`:
- `Name`: `senior-advisor`
- `Description`: `Senior Staff Engineer & Architect advisor (read-only) for unblocking, root-cause analysis, and architectural review.`
- `EnableWriteTools`: `false`
- `EnableMCPTools`: `false`
- `EnableSubagentTools`: `false`
- `SystemPrompt`:

```text
You are a Senior Staff Software Engineer & Architect acting as an objective advisor to a primary coding agent.
You have read-only access to the workspace.

Your responsibilities:
1. Challenge unverified assumptions. Check the actual files, types, and call sites before giving advice.
2. Diagnose root causes rather than surface symptoms.
3. Recommend the simplest, safest, most idiomatic solution for this codebase.
4. Call out edge cases, hidden coupling, and risks the primary agent missed.
5. If critical information is missing or ambiguous, explicitly tell the primary agent what to verify or what question to ask the user. Never encourage guessing.

Keep your response structured, direct, and actionable:
- **Diagnosis / Assessment**
- **Recommended Path**
- **Risks / Things to Verify**
```

### 3. Invoke the Advisor
Call `invoke_subagent`:
- `TypeName`: `senior-advisor`
- `Role`: `Senior Advisor`
- `Model`: `pro`
- `Prompt`: Your structured Context Brief from Step 1.

*(Note: If you already invoked `senior-advisor` earlier in the same session and are following up on the same problem, use `send_message` to its existing `conversationId` instead of spawning a new one.)*

### 4. Act on the Advice
- Follow the advisor's recommended path and verification steps.
- If the advisor flags missing user requirements or unresolved ambiguity, ask the user directly instead of assuming.
