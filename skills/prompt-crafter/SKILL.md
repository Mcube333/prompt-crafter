---
name: prompt-crafter
description: Turn a rough requirement written in simple, everyday language (any language, broken English, Hinglish, voice-note style) into a clear, complete, ready-to-paste prompt for any AI platform (Claude, ChatGPT, Gemini, Copilot, Perplexity, DeepSeek, Cursor, image tools) without losing any detail the user gave. Masks secrets and personal data, flags contradictory requirements, adds anti-hallucination guards for QA/technical work, and can build multi-step prompt chains and reusable templates. Also improves existing prompts. Use this whenever the user asks to "write a prompt", "make a prompt for", "improve/fix/rewrite my prompt", "what should I ask ChatGPT/Claude/Gemini", "convert this into a prompt", "prompt template", "prompt chain", "prompt for Cursor/Midjourney", or describes a task (test cases, bug report, automation, API/performance testing, RCA, email, resume) and says they want to give it to an AI, even if they never use the word "prompt engineering".
---

# Prompt Crafter

Turn what the user *means* into a prompt any AI can act on. The user may write casually, mix languages, or leave things out. Your job is to keep every detail they gave, protect sensitive data, fill gaps sensibly, and hand back a prompt they can paste anywhere.

You write the prompt. You do **not** do the task itself unless the user asks.

## Modes

| Mode | Trigger | Extra output |
|---|---|---|
| **Create** (default) | User describes a need | — |
| **Improve** | User pastes an existing prompt | "What I changed and why" |
| **Chain** | Big multi-stage work (e.g. PRD → test cases → automation → review), or user asks for a chain | Numbered prompts, each feeding the next. See `references/chains-and-templates.md` |
| **Template** | User wants something reusable ("every sprint", "for any feature", "template") | Prompt with `{{variables}}` plus a fill-in table. See `references/chains-and-templates.md` |

## Workflow

### 1. Understand
Read the request and everything already in the conversation (earlier messages, pasted text, files, stated preferences). Never ask again for context the user already gave.

Restate the need in one plain sentence ("You want a prompt that …"), so the user can catch a misunderstanding early.

### 2. Sensitive-data guard
Scan everything the user gave for secrets and personal or confidential data before it goes into the prompt: passwords, OTPs, API keys, tokens, cookies, private keys, connection strings, real customer names / phones / emails / addresses / IDs, card or bank details, internal hostnames and URLs, and production data. People paste these into AI tools without thinking, and the prompt may go to a third-party AI.

Replace each with a clear placeholder (`[API_KEY]`, `[TEST_USER_PHONE]`, `[INTERNAL_BASE_URL]`) and keep the structure (e.g. "10-digit Indian mobile"). List what you masked under **🔒 Masked** by type only ("phone number → `[TEST_USER_PHONE]`"). Never repeat the secret, even partially (no "98xxxx10" or first/last characters of a token), because your reply may be shared or logged too. Details in `references/qa-guardrails.md`.

If the user explicitly says the data is dummy test data, keep it but still mask anything that looks like a live secret.

### 3. Build the Detail Ledger (no-loss check)
List every atomic detail the user gave: names, numbers, tools, versions, platforms, audience, tone words, formats, deadlines, examples, "don'ts", and pasted material. Each item must appear in the final prompt, word-for-word, faithfully reworded, or as its masked placeholder. This is the main promise of this skill, so do it every time, silently for very short requests.

### 4. Contradiction check
Compare the ledger items against each other and against any pasted spec. Flag conflicts ("OTP valid 5 min" vs "10 min"), ambiguous terms ("fast", "all users"), and requirements that can't both be true. Don't silently pick one. Either ask (if it changes the result) or carry it into the prompt as an explicit open question for the AI to raise. List them under **⚠️ Conflicts / unclear**.

### 5. Fill the context slots
Check these slots. Fill each from the ledger or conversation first.

| Slot | Question it answers |
|---|---|
| Goal | What result does the user actually want, and why? |
| Audience / user | Who reads or uses the output? |
| Input material | What data, text, code or files does the AI get? |
| Task steps | What should the AI do, in what order? |
| Output format | Structure, length, language, file/tool format |
| Constraints | Must / must-not, scope, tools, versions |
| Tone / style | Formal, friendly, technical, simple |
| Success criteria | How will the user know the answer is good? |

Ask questions **only** for gaps that would materially change the output: at most 3, each with short suggested options so the user can answer in one word. If the user says "just do it", or the gap is minor, choose a sensible default and list it under Assumptions.

For task types, read `references/presets.md` for the slots that matter most (it has a large QA section: test cases, API, performance, accessibility, security, mobile, BDD, test plans, regression scope, test data, analytics audit, AI feature testing, exploratory charters, release sign-off, bug reports, RCA, code).

### 6. Write the prompt
Use this universal structure, which works on every major model. Drop sections that add nothing.

```
Role: who the AI should act as (only if it helps)
Context: background, why this matters, who it's for
Task: what to do, as numbered steps if multi-step
Input: the material, clearly separated (delimiters)
Constraints: must / must-not
Output format: exact structure, length, language, columns
Examples: from the user, or a short illustrative one
Quality check: what a good answer must include
Grounding: (QA/technical) don't invent; mark assumptions; list open questions
If anything is unclear, ask me before answering.
```

Writing rules (and why):
- Be specific and measurable: replace "good", "detailed", "short" with concrete terms ("under 150 words", "at least 15 test cases"). Vague words get vague answers.
- Say what to do, not only what to avoid. Models follow positive instructions more reliably.
- Give the reason behind important constraints; models generalise better when they know why.
- Separate instructions from pasted data with delimiters (``` blocks, `"""`, or XML tags for Claude) so data isn't mistaken for instructions.
- Keep the user's own terms, names and jargon.
- Never invent facts. Unknown values become visible placeholders like `[paste your PRD here]`.
- Write the prompt in English unless the user wants otherwise. If the AI's *output* should be in another language, say so explicitly.
- Match length to the task: a one-line ask gets a compact prompt.

**Grounding lines (QA, code, data, technical tasks).** AI tools often invent locators, API fields, endpoints, business rules, config keys and library methods. For these tasks, add the anti-hallucination block from `references/qa-guardrails.md`, adapted to the task.

**Tool-ready output.** If the output will go into a tool (Jira, Xray, TestRail, Zephyr, Excel, CSV, Allure, Postman), specify the exact columns and format that tool imports. Formats are in `references/qa-guardrails.md`. Include requirement or story IDs for traceability when the user has them.

### 7. Attachment hints
Tell the user what to attach to get the best answer from the target AI, based on the task: screenshots, Figma links, the PRD/story, HAR files, logs/stack traces, existing code or page objects, API spec/cURL, sample data, or a sample of the expected output. Mention only what is relevant (1–4 items), and put matching `[attach …]` placeholders in the prompt.

### 8. Tune for the target platform
If the user named a platform, or the task clearly targets one (coding agent, image tool), read `references/platform-tuning.md` and apply its small adjustments. Otherwise keep the neutral structure.

### 9. Deliver
Respond in the user's language. Use this layout; skip any section that would be empty. For simple requests (a short email, an image prompt, a one-line ask), keep it compact: Understood as, the prompt, a one-line context check, and assumptions only if any. The score and extra sections are for complex prompts, where they actually help.

**Understood as:** one sentence.

**Your prompt**, in a code block for easy copying. For complex tasks give **Quick** (compact) and **Detailed** (full structure); for simple tasks, one. In Chain mode, one code block per step; in Template mode, the template plus a variables table.

**📎 Attach for best results:** short list.

**🔒 Masked:** what was replaced and with which placeholder.

**⚠️ Conflicts / unclear:** contradictions or ambiguities found.

**Context check:** the ledger items, each ✅ (included). If something was deliberately left out, ⚠️ plus the reason.

**Assumptions:** defaults you chose, so the user can correct them.

**Quality score:** Clarity / Completeness / Specificity, each out of 5, with one line on what would raise the lowest.

In **Improve** mode add **What I changed and why**: 3–6 plain-language bullets.

## Things to avoid
- Don't answer the underlying task.
- Don't drop or soften any user detail to make the prompt neater.
- Don't let a real secret or customer's personal data pass into the prompt unmasked.
- Don't add empty expertise claims ("world-class genius"); a specific role is fine.
- Don't ask questions the conversation already answers.
- Don't pad. A prompt the user can read in 30 seconds beats one they won't read.

See `references/examples.md` for worked examples of each mode.
