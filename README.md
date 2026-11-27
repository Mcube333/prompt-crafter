# Prompt Crafter

Turn a rough idea written in plain, everyday language into a clear, complete, ready-to-paste prompt for **any AI**: Claude, ChatGPT, Gemini, Copilot, Perplexity, DeepSeek, Cursor, Windsurf, Claude Code, or image tools.

> "bro need test cases for otp login, mobile + email, wrong otp, resend, in table"
> → a structured prompt with role, context, numbered tasks, output table columns, constraints, and a checklist proving every detail you mentioned made it in.

## Why use it
- **Write the way you talk.** Simple English, broken English or mixed languages all work.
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
- **25+ presets.** Test cases, API, performance, accessibility, security, mobile, BDD, test plans, regression scoping, test data, analytics audits, AI feature testing, exploratory charters, release sign-off, bug reports, RCA, code, emails, resume, interview prep, data analysis, learning, image generation.
- **Tested.** Ships with 7 eval cases covering casual Hinglish input, secret masking, contradictions (obvious and buried), improve mode, image prompts and templates.

## What's inside
```
prompt-crafter/
├── skills/prompt-crafter/          # Agent Skill (Claude, Cursor, Windsurf, OpenCode, …)
│   ├── SKILL.md
│   └── references/
│       ├── platform-tuning.md
│       ├── presets.md
│       ├── qa-guardrails.md
│       ├── chains-and-templates.md
│       └── examples.md
│   └── evals/                     # 7 test cases (prompt + expected outcome + graders)
└── platforms/
    ├── custom-instructions.md     # ChatGPT Custom GPT / Project, Gemini Gem, Copilot, Perplexity Space
    └── starter-prompt.md          # One paste for any chat AI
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
Paste the block from `platforms/starter-prompt.md` as your first message.

## How to use
- **Create:** "I need a prompt to write Playwright tests for the checkout page, Java, TestNG."
- **Improve:** "Improve this prompt: Write a good email to my manager about leave."
- **Target a tool:** "Make a Midjourney prompt for a cozy reading corner, 16:9."
- **Chain:** "Give me a prompt chain from PRD to Playwright tests."
- **Template:** "Reusable prompt for regression test cases every sprint, Xray import."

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

The biggest gain is secret masking: the baseline leaked the token, phone number and password in 3/3 runs, while the skill masked them every time.

The first six rows come from one full run (mean Δ +0.29, 36 runs, $4.07). `flags-buried-contradiction` was added afterwards and run on its own ($0.91), so it is not part of that mean.

## Running the evals
Each folder in `skills/prompt-crafter/evals/` has the user prompt, the expected outcome and pass/fail checks. Run them manually in any AI, or with Claude Code (v2.1.269+) from the skill folder:
```bash
claude plugin eval .
```
To run a single case: `claude plugin eval . --case flags-buried-contradiction`.

## Output you get
1. **Understood as**: one-line restatement
2. **Your prompt**: Quick and Detailed versions, in a copyable code block
3. **📎 Attach / 🔒 Masked / ⚠️ Conflicts**: what to attach, what was masked, what's contradictory
4. **Context check**: ✅ for every detail you gave
5. **Assumptions**: defaults it chose, so you can correct them
6. **Quality score**: clarity, completeness and specificity out of 5
7. **What I changed and why** (improve mode)

## License
MIT
