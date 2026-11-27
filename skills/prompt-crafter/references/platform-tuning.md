# Platform tuning

Apply only the adjustments for the target platform. The universal structure stays the same.

| Platform | Adjustments |
|---|---|
| **Claude** (claude.ai, API) | Wrap long inputs in XML tags (`<document>`, `<code>`, `<requirements>`). Put long documents *above* the instructions. Ask for reasoning in `<thinking>` tags only for hard analytical tasks. Claude follows instructions literally, so state everything you want, including "go beyond the basics" if you want extras. |
| **ChatGPT / OpenAI** | Use Markdown headers (`## Task`, `## Constraints`). Put the key instruction at the start and repeat the most important constraint at the end for long prompts. For reasoning models (o-series), keep it short and direct and skip "think step by step". |
| **Gemini** | Markdown headers or clear labels. State the output format early. Mention if it should use Google Search / current info. Works well with explicit examples. |
| **Microsoft Copilot** | Keep it shorter and conversational; state the M365 file or app context (Word, Excel, Outlook) if relevant. |
| **Perplexity** | Frame as a research question; specify source types, recency ("last 12 months") and that citations are required. |
| **DeepSeek / Llama / open models** | Simpler, explicit numbered steps; avoid deeply nested instructions; give an example of the output format. |
| **Cursor / Windsurf / Claude Code / Copilot Chat (coding agents)** | Name the files, language, framework and versions. State acceptance criteria and how to verify (tests to run, commands). Say what NOT to touch. Ask for a plan before large edits. |
| **Image tools** (Midjourney, DALL·E, Imagen, Firefly, Ideogram) | Not a full prompt structure. One descriptive paragraph: subject, setting, style, lighting, composition, colour, mood, aspect ratio. Midjourney: comma-separated phrases plus parameters like `--ar 16:9`. Avoid negations ("no people") where the tool supports a separate negative prompt. |
| **Video tools** (Sora, Veo, Runway) | Describe shot by shot: subject, action, camera movement, duration, style. |
| **Unknown / multiple** | Keep the neutral structure with Markdown headers and ``` delimiters. |
