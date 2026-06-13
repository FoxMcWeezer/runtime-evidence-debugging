name: runtime-evidence-debugging
description: Use when debugging a non-obvious bug where the root cause is unclear, especially with race conditions, silent failures, stale state, concurrency issues, or intermittent symptoms that require runtime evidence before fixing.

---

# Runtime-Evidence Debugging

Debug non-obvious bugs with runtime evidence first. Do not guess, do not jump to fixes, and do not remove instrumentation until post-fix logs prove the change worked and the user confirms the bug is gone.

## Core Rule

```text
NO FIX WITHOUT RUNTIME EVIDENCE
```

Code inspection helps generate hypotheses. It does not prove root cause.

## Instrumentation Convention

When adding debug instrumentation, follow these rules regardless of language or platform:

- Wrap every instrumentation block in a removable region comment:

```text
// #region agent log
...debug call...
// #endregion agent log
```

Adapt the comment syntax to the language (`#`, `--`, `/* */`, etc.) but keep the `#region agent log` and `#endregion agent log` markers consistent so instrumentation can be found and removed cleanly.

- If the project already has a debug logging utility, use it. Do not invent a second one.
- If no debug utility exists, use the platform's standard structured logging. Prefer structured output such as JSON or key-value pairs over free-form strings.
- Include these fields in each log entry: location, message, relevant data, hypothesis ID, and run ID.
- Keep log volume low. Do not emit dozens of lines per second.
- Be considerate of sample rate. Instrumentation should make the smallest useful sample of the execution visible, not every render/frame/tick. Prefer logging only on state changes, first occurrence per run, lifecycle boundaries, gesture begin/end, save/commit points, or throttled intervals. If a hot path must be logged, add an explicit gate such as "log only when the derived value changes by more than X", "log only every Nth event", or "log only for the first N events per run".
- Tell the user exactly how much log output you expect and ask for a bounded sample. Prefer requests like "paste 5-10 relevant lines around the first bad transition" over "paste the logs". If high-volume logs are unavoidable, instruct the user to save them to a file and provide only the relevant excerpt, counts, or a filtered slice.
- Never log secrets, tokens, passwords, API keys, or PII.

## Workflow

### 1. Understand the bug and trace the flow

If needed, ask for:

- Expected behavior
- Actual behavior
- Reproduction steps
- Visible error messages
- Whether the issue is new, intermittent, or environment-specific

Then trace the relevant call path through the codebase from entry point through data flow, state management, async boundaries, caching, dependency injection, and concurrency boundaries. Narrow the likely failure points before instrumenting.

### 2. Generate precise hypotheses

Generate as many hypotheses as the bug warrants, usually 2 to 10. Do not pad the list with filler.

Produce the hypotheses before editing code:

```text
Based on the code and symptoms, here are my hypotheses:

1. H1 - [specific failure mode and why it would create the observed behavior]
2. H2 - [specific failure mode and why it would create the observed behavior]
3. H3 - [specific failure mode and why it would create the observed behavior]
```

### 3. Instrument to test all hypotheses in parallel

Add the minimum logs needed to confirm or reject every hypothesis.

Guidelines:

- Add at least 1 log, usually 2 to 6
- Do not exceed 10 logs unless the flow is truly complex
- For render loops, layout solvers, animation frames, polling, stream callbacks, or gesture updates, define the sample rate before adding logs. Avoid per-frame/per-render output unless the hypothesis specifically requires it, and then cap it with a counter or state-change condition.
- Map every log to at least one hypothesis
- Prefer logs at function entry, before and after state mutation, before and after async boundaries, and on key branches
- Never log secrets or sensitive user data
- Wrap every instrumentation block in the `#region agent log` and `#endregion agent log` markers

### 4. Ask the user to reproduce, then stop

After instrumenting, tell the user how to capture logs and reproduce the bug. Use this exact structure:

```text
Reproduction Steps:

1. [How to start capturing logs]
2. [Exact step to get the app into the starting state]
3. [Exact action that triggers the bug]
4. [What to observe to confirm the bug occurred]
5. Come back here and paste the bounded debug-log sample requested above and any crash logs or stack traces if applicable.
```

Rules for this block:

- Start with the exact heading `Reproduction Steps:`
- Put only the heading and a numbered list in this block
- Make step 1 the log-capture step
- Make steps 2 to 4 exact, concrete actions that hit the instrumented paths
- Include what the user should look for to confirm the bug occurred
- Include the requested sample size or filter window, for example "paste the first 10 matching lines after the bug appears" or "paste one before/after pair for the bad transition"
- If the bug involves a crash, ask for the stack trace too

### 5. Read logs and evaluate every hypothesis

When the user reproduces the issue and pastes the logs:

- Read the pasted debug logs and any crash logs or stack traces
- Map each entry to a hypothesis
- Mark each hypothesis `CONFIRMED`, `REJECTED`, or `INCONCLUSIVE`
- Cite the relevant log lines or entries in the explanation

Use this diagnosis format:

```text
## Diagnosis

Root cause: [specific explanation backed by runtime evidence]

Hypothesis review:
- H1 - REJECTED: [why, with cited log evidence]
- H2 - CONFIRMED: [why, with cited log evidence]
- H3 - INCONCLUSIVE: [what is still missing]
```

If all hypotheses are rejected or the logs are inconclusive:

1. Remove speculative code changes made for rejected hypotheses.
2. Generate new hypotheses from a different subsystem if needed.
3. Add new instrumentation.
4. Ask the user to reproduce again.

### 6. Fix only the proven root cause

Once the logs prove the root cause:

- Implement the smallest precise fix
- Keep all instrumentation in place
- Do not claim success yet
- Do not remove or weaken previously added logs

Forbidden:

- Fixing based on code inspection alone
- Leaving speculative guards or defensive changes from rejected hypotheses
- Using sleeps, delays, or timing hacks as the fix

### 7. Verify with post-fix logs

Ask the user to reproduce again. Tag the new instrumentation logs with a distinct run ID such as `post-fix`.

Then compare before and after evidence:

- What log entries appeared before the fix
- What changed after the fix
- Which previously confirmed failure signal disappeared
- Which expected success path now appears

Do not declare success without both:

- Log-based proof from the verification run
- User confirmation that the issue is resolved

### 8. Remove instrumentation only after proof

If the post-fix logs prove success and the user confirms the bug is gone:

- Remove the `#region agent log` and `#endregion agent log` blocks
- Explain the root cause and the fix in 1 to 2 concise lines

If verification fails:

- Keep instrumentation
- Remove speculative changes from rejected hypotheses
- Return to hypothesis generation with the new evidence

## Non-Negotiable Rules

- Never skip instrumentation on a non-obvious bug
- Never fix without runtime evidence first
- Never remove instrumentation before post-fix verification succeeds and the user confirms
- Always keep instrumentation active during the fix and the verification run
- Never log secrets or sensitive user data
- Prefer precise, minimal changes over broad rewrites
- Rejected hypotheses must not leave code changes behind
- Crash logs and stack traces are valid supplementary evidence, but not a substitute for your own debug instrumentation

## Red Flags

If you catch yourself thinking any of these, stop and return to the workflow:

- "The code makes the bug obvious"
- "I can just patch this quickly"
- "One more guard will not hurt"
- "I will remove the logs now and trust the fix"
- "The user said it feels fixed, that is enough"
- "I do not need another verification run"

All of these mean the process is being skipped.
