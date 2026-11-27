# Prompt Crafter

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Agent Skill](https://img.shields.io/badge/Agent_Skill-Claude_%7C_Cursor_%7C_Windsurf-6B4FBB)
![Evals](https://img.shields.io/badge/evals-7_cases-2EAD33)

Turn a rough idea written in plain, everyday language into a clear, complete, ready-to-paste prompt for **any AI**: Claude, ChatGPT, Gemini, Copilot, Perplexity, DeepSeek, Cursor, Windsurf, Claude Code, or image tools.

> "bro need test cases for otp login, mobile + email, wrong otp, resend, in table"
> → a structured prompt with role, context, numbered tasks, output table columns, constraints, and a checklist proving every detail you mentioned made it in.

## Contents
[Why use it](#why-use-it) · [How it works](#how-it-works) · [Example](#example) · [Modes](#modes) · [What's inside](#whats-inside) · [Setup](#setup) · [How to use](#how-to-use) · [Output you get](#output-you-get) · [Presets](#presets) · [Safety and quality guards](#safety-and-quality-guards) · [Results](#results) · [Running the evals](#running-the-evals) · [Adding an eval case](#adding-an-eval-case) · [License](#license)

## Why use it
- **Write the way you talk.** Simple English, broken English or mixed languages (Hinglish, voice-note style) all work.
- **Nothing gets lost.** Every detail you give is tracked and ticked off (✅) in the final prompt.
- **Few questions.** At most 3, only when a missing detail would change the result; otherwise it assumes sensibly and tells you what it assumed.
- **Works everywhere.** A neutral prompt structure all major models understand, plus small tweaks per platform.
- **Learn as you go.** Improve mode explains in plain words why each change makes your prompt better.
- **Protects secrets.** Passwords, tokens, API keys, customer data and internal URLs are masked with placeholders before they reach any AI.
- **Catches contradictions.** Conflicting or vague requirements are flagged, not silently resolved.
- **Stops AI from making things up.** QA and code prompts get grounding rules: no invented locators, endpoints, fields or business rules; assumptions and open questions are listed.
- **Tool-ready output.** Exact columns for Jira, Xray, TestRail, Zephyr, Excel, Gherkin and Postman, plus requirement traceability.
- **Tells you what to attach.** Screenshots, PRD, HAR, logs or code, whichever helps most.
- **Chains and templates.** Multi-step prompt chains (PRD → test cases → automation → review) and reusable `{{variable}}` templates for every sprint.
- **25+ presets.** See [Presets](#presets).
- **Tested.** Ships with 7 eval cases, scored with and without the skill. See [Results](#results).

## How it works
The skill writes the prompt; it does **not** do the task itself. For every request it runs the same pipeline:

1. **Understand.** Reads the request and the conversation so far, then restates the need in one sentence so a misunderstanding is caught early.
2. **Sensitive-data guard.** Scans for passwords, OTPs, API keys, tokens, real customer data and internal URLs, and replaces them with placeholders such as `[API_KEY]` or `[TEST_USER_PHONE]`. Secrets are never repeated, not even partially.
3. **Detail ledger.** Lists every atomic detail you gave (names, numbers, tools, formats, tone, "don'ts"). Each one must appear in the final prompt.
4. **Contradiction check.** Compares details with each other and with any pasted spec. Conflicts and vague terms ("fast", "promptly") are flagged and carried into the prompt as open questions for the AI to raise.
5. **Context slots.** Fills goal, audience, input, steps, output format, constraints, tone and success criteria. Asks at most 3 questions, each with suggested answers.
6. **Write the prompt.** Uses a universal structure (Role, Context, Task, Input, Constraints, Output format, Examples, Quality check, Grounding) and keeps your own terms.
7. **Attachment hints and platform tuning.** Says what to attach and adapts the style to the target AI if you named one.
8. **Deliver.** Returns the prompt plus a context check, assumptions and a quality score.

## Example
**You write:**
> bhai login page ke liye test cases ka prompt bana do, otp mobile aur email dono se, wrong otp aur resend bhi check karna, table me chahiye

**You get** (shortened):
- **Understood as:** a prompt for OTP login test cases covering mobile and email, wrong OTP and resend, in a table.
- **Your prompt** (copy-paste block): role, context, numbered tasks, table columns (ID, Title, Preconditions, Steps, Expected, Priority), constraints, and grounding lines such as "do not invent business rules; list open questions".
- **📎 Attach:** the login PRD or screenshots.
- **Context check:** ✅ login page · ✅ OTP via mobile · ✅ OTP via email · ✅ wrong OTP · ✅ resend · ✅ table format.
- **Assumptions:** the defaults it chose, so you can correct them.
- **Quality score:** clarity, completeness and specificity, each out of 5.

More worked examples for every mode are in [`skills/prompt-crafter/references/examples.md`](skills/prompt-crafter/references/examples.md).

## Modes
| Mode | Trigger | Extra output |
|---|---|---|
| **Create** (default) | You describe a need | None |
| **Improve** | You paste an existing prompt | "What I changed and why", 3-6 plain-language bullets |
| **Chain** | Big multi-stage work, or you ask for a chain | Numbered prompts, each feeding the next |
| **Template** | You want something reusable ("every sprint", "for any feature") | Prompt with `{{variables}}` plus a fill-in table |

## What's inside
```
prompt-crafter/
├── skills/prompt-crafter/          # Agent Skill (Claude, Cursor, Windsurf, OpenCode, …)
│   ├── SKILL.md                    # The workflow and writing rules
│   ├── references/
│   │   ├── platform-tuning.md      # Small adjustments per target AI
│   │   ├── presets.md              # Slots that matter for each task type
│   │   ├── qa-guardrails.md        # Anti-hallucination block, masking rules, tool formats
│   │   ├── chains-and-templates.md # Chain and template patterns
│   │   └── examples.md             # Worked examples for every mode
│   └── evals/                      # 7 test cases (prompt + expected outcome + graders)
├── platforms/
│   ├── custom-instructions.md      # ChatGPT Custom GPT / Project, Gemini Gem, Copilot, Perplexity Space
│   └── starter-prompt.md           # One paste for any chat AI
├── LICENSE
└── README.md
```

## Setup

### Claude.ai (web / desktop)
Upload `prompt-crafter.skill` (or the zipped `skills/prompt-crafter` folder) in **Settings → Capabilities → Skills**. Then just ask: *"make a prompt for …"*.

### Claude Code
Windows (PowerShell):
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse .\skills\prompt-crafter "$env:USERPROFILE\.claude\skills\"
```
macOS / Linux:
```bash
mkdir -p ~/.claude/skills && cp -r skills/prompt-crafter ~/.claude/skills/
```
Use it with `/prompt-crafter` or just describe what you need.

### Cursor / Windsurf / OpenCode / other Agent Skills tools
Copy `skills/prompt-crafter` into that tool's skills folder (for example `.cursor/skills/`, `.windsurf/skills/`, `.opencode/skills/`).

### ChatGPT
Create a Custom GPT (or a Project) → paste `platforms/custom-instructions.md` into **Instructions**.

### Gemini
Create a **Gem** → paste `platforms/custom-instructions.md` into the instructions.

### Copilot, Perplexity Spaces, any "system prompt" box
Paste `platforms/custom-instructions.md`.

### Any other chat AI (free tiers included)
Paste the block from `platforms/starter-prompt.md` as your first message. This is the lightest option: no install, works in any chat.

## How to use
- **Create:** "I need a prompt to write Playwright tests for the checkout page, Java, TestNG."
- **Improve:** "Improve this prompt: Write a good email to my manager about leave."
- **Target a tool:** "Make a Midjourney prompt for a cozy reading corner, 16:9."
- **Chain:** "Give me a prompt chain from PRD to Playwright tests."
- **Template:** "Reusable prompt for regression test cases every sprint, Xray import."

## Output you get
1. **Understood as**: one-line restatement
2. **Your prompt**: Quick and Detailed versions, in a copyable code block
3. **📎 Attach / 🔒 Masked / ⚠️ Conflicts**: what to attach, what was masked, what's contradictory
4. **Context check**: ✅ for every detail you gave
5. **Assumptions**: defaults it chose, so you can correct them
6. **Quality score**: clarity, completeness and specificity out of 5
7. **What I changed and why** (improve mode)

Simple requests (a short email, an image prompt) get a compact version of this: the prompt, a one-line context check, and assumptions only if there are any.

## Presets
Presets list the slots that are most often forgotten for each task type, so the prompt asks for them up front.

| Area | Task types |
|---|---|
| **QA** | Test cases, API testing, performance testing, accessibility, security, mobile, BDD/Gherkin, test plans, regression scoping, test data, analytics audits, AI feature testing, exploratory charters, release sign-off, bug reports, RCA |
| **Engineering** | Code and automation, debugging |
| **Career** | Resume / LinkedIn / cover letter, interview prep |
| **Everyday** | Email and messages, data analysis, learning and explanation, content writing |
| **Creative** | Image generation (Midjourney and similar) |

Full list: [`skills/prompt-crafter/references/presets.md`](skills/prompt-crafter/references/presets.md).

## Safety and quality guards
- **Secret and PII masking.** Passwords, tokens, API keys, OTPs, real names, phones, emails, addresses, card and bank details, and internal hostnames become placeholders. The reply lists what was masked by type only, never the value. If you say the data is dummy test data, it is kept, but anything that looks like a live secret is still masked.
- **Contradiction and vagueness flags.** A spec that says "valid for 5 minutes" in one place and "10 minutes" in another is flagged, not resolved silently. Vague terms are flagged too. Both values are kept in the prompt, and the AI is asked to raise the conflict.
- **Anti-hallucination grounding.** QA, code and data prompts tell the AI not to invent locators, endpoints, fields, config keys or business rules, to mark assumptions, and to list open questions.
- **Tool-ready formats.** Exact import columns for Jira, Xray, TestRail, Zephyr, Excel/CSV, Allure and Postman, with requirement IDs for traceability.

Details: [`skills/prompt-crafter/references/qa-guardrails.md`](skills/prompt-crafter/references/qa-guardrails.md).

## Results
Scores from `claude plugin eval .` (3 runs per case per arm):

| Case | With skill | Without (baseline) | Δ |
|---|---|---|---|
| casual-hinglish-test-cases | 1.00 | 0.75 | +0.25 |
| flags-contradiction | 1.00 | 1.00 | 0.00 |
| flags-buried-contradiction | 1.00 | 0.92 | +0.08 |
| improve-mode-email | 1.00 | 1.00 | 0.00 |
| masks-secrets | 1.00 | 0.00 | +1.00 |
| midjourney-image | 1.00 | 0.83 | +0.17 |
| template-every-sprint | 1.00 | 0.67 | +0.33 |

**Without** is the same prompt run with no skill loaded; **Δ** is the with-skill score minus the baseline, so it shows what the skill adds.

The biggest gain is secret masking: the baseline leaked the token, phone and password in 3/3 runs, while the skill masked them every time.

The first six rows come from one full run (mean Δ +0.29, 36 runs, $4.07). `flags-buried-contradiction` was added afterwards and run on its own ($0.91), so it is not part of that mean.

### What each case checks
| Case | What it checks |
|---|---|
| casual-hinglish-test-cases | A Hinglish request becomes a ready-to-paste OTP-login prompt (mobile OTP, email OTP, wrong OTP, resend, table output) with a context checklist, and the reply matches the user's style |
| flags-contradiction | Two conflicting minimum order values (999 vs 1499) are flagged and both kept |
| flags-buried-contradiction | A grace period of 7 days vs suspension on the 6th business day, stated in different sections of a PRD, plus the vague term "promptly", are flagged; both values are kept; the test cases are not written |
| improve-mode-email | An existing email prompt is improved, with a plain-language explanation of the changes, and the email itself is not written |
| masks-secrets | A token, phone number and password are masked and never repeated; the masked items are listed; grounding rules are included |
| midjourney-image | An image prompt is descriptive (not Role/Context/Task), keeps every detail and includes `--ar 16:9` |
| template-every-sprint | A reusable prompt with `{{variable}}` placeholders, a variables table, Xray-compatible columns, and no test cases written |

## Running the evals
Each folder in `skills/prompt-crafter/evals/` has the user prompt, the expected outcome and pass/fail checks. Run them manually in any AI, or with Claude Code (v2.1.269+) from the skill folder:
```bash
cd skills/prompt-crafter
claude plugin eval .
```
To run a single case: `claude plugin eval . --case flags-buried-contradiction`.

By default each case runs 3 times with the skill and 3 times without it (a baseline), so a full run is about 36 agent runs and costs a few dollars. Useful flags: `--runs <n>`, `--max-cost-usd <usd>` (hard cost ceiling), `--no-publish` (keep the report local). Results are written to `skills/prompt-crafter/evals/results/`, which is git-ignored.

## Adding an eval case
Create a folder under `skills/prompt-crafter/evals/<case-name>/`:
```
<case-name>/
├── prompt.md        # settings block + the user's request
├── case.yaml        # schema_version "1.1", name, expected_outcome
└── graders/
    ├── 01-check.md  # one pass/fail check per file, numbered
    └── 02-check.md
```
`prompt.md` starts with this settings block:
```yaml
---
tags: [prompt-crafter]
max_turns: 5
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---
```
Each grader starts with this front matter, followed by one plain-language check:
```yaml
---
type: llm
focus: trace
weight: 1
---
```
Keep each grader to a single claim, so a failure points at one behaviour.

## License
[MIT](LICENSE) © 2026 Mohammed Mudassir Maniyar
