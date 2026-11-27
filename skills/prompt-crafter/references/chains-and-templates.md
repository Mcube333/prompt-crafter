# Chains and templates

## Chain mode

Use when one prompt would be too big or the work has natural stages. Each step's output becomes the next step's input.

Format:
```
Step 1 – [name]
Goal: …
Prompt: (full prompt)
Output to carry forward: …

Step 2 – [name]
Prompt: … Use the output from Step 1, pasted here: [paste Step 1 output]
```

Rules:
- 2–5 steps. Each step is a complete, standalone prompt (the user may run steps in different chats or tools).
- Each step states exactly what to carry forward and where to paste it.
- Put a human review point after any step whose errors would multiply (e.g. review test cases before automating them).
- Run the detail ledger across the whole chain: every user detail lands in at least one step.

Common QA chains:
| Chain | Steps |
|---|---|
| Feature QA | PRD review (gaps, contradictions, questions) → test cases → automation code → review automation vs test cases |
| Bug to fix verification | Reproduce + isolate → RCA from logs → regression scope → retest checklist |
| API | Spec/cURL analysis → positive/negative/contract test cases → REST Assured / Postman tests → coverage matrix |
| Release | Change list → regression scope → smoke checklist → sign-off message |
| Analytics | Tracking spec → expected events table → captured events comparison → audit findings |

## Template mode

Use when the user will reuse the prompt (every sprint, every feature, every bug).

- Replace changing parts with `{{snake_case_variables}}`: `{{feature_name}}`, `{{platforms}}`, `{{prd_text}}`, `{{test_types}}`, `{{output_tool}}`.
- Keep fixed rules (format, grounding, tone) as plain text so they never change between uses.
- Give sensible defaults inside the variables table so the user only fills what changes.
- Below the template, add a table:

| Variable | What to fill | Example | Default |
|---|---|---|---|
| `{{feature_name}}` | Feature under test | OTP login | — |

- Add one line on where to save it: a notes app, a Custom GPT / Gem, a Claude Project, a text-expander snippet, or a `prompts/` folder in the repo.
