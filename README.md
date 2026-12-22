# tool-finder

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.5-blue.svg)](SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/jessealexander3263-dot/tool-finder?style=social)](https://github.com/jessealexander3263-dot/tool-finder)

**Stop paying 30,000+ tokens every time your AI picks a tool.**

Also available free on Agensi: [Tool Finder on Agensi](https://agensi.io/skills/tool-finder)

tool-finder routes any project to the right skill, model, or Hugging Face asset from a large collected library — using a ~1,170-token index instead of reading the whole library. Same routing decision, **~95% fewer tokens**. It also remembers what worked, so it gets smarter with every project.

Works with any agent that reads `SKILL.md` skills: Claude Code, Cursor, Codex CLI, Gemini CLI, Pi, and others. No build step, no dependencies, no API keys, no server.

| Routing one project | Full library read | tool-finder |
|---|---|---|
| Tokens | ~30,000–50,000 | ~1,170 |
| Remembers what worked | No | Yes (`MEMORY.md`) |
| Setup | — | Copy one folder |

## Who it's for

- **Developers running coding agents** — the right tool picked for every project without burning context.
- **Builders with a large collected tool library** — stop re-reading a 300+ item list on every project.
- **Anyone paying per token for agent runs** — cut the cost of choosing a tool to about 1,200 tokens a project.

## The problem

Leo's AI model planning diagram (`aimo-xing-gui-hua-tu`) spans **10 columns**: 90 GitHub skills in 14 classes, 42 Hugging Face items in 7 groups (132 indexed items), plus models, agents, platforms, plugins, data, tools, environments, robots, and video production.

Reading the whole diagram every time an AI does a project costs roughly **30,000–50,000 tokens per read**. Most of those cards are irrelevant to the task at hand. That is expensive, slow, and it crowds out the actual work in the context window.

There is a second, quieter pain: the tools keep piling up, but when a real task arrives, nobody can remember which one to call. The library grows; recall does not. And without memory, the same task gets re-picked from scratch every time, and a tool that failed once gets suggested again.

`tool-finder` fixes that with a two-layer design:

1. **A compact index (~1,170 tokens)** — class names, when to use each class, and the top 3–5 tools per class. The AI reads this first.
2. **On-demand detail** — only if the index does not settle the choice, the AI fetches details for *that one class only*, never the whole diagram.

Result: about **95% fewer tokens** than a full diagram read, for the same routing decision.

## What is inside

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself: routing protocol, token budget, compact index, HF index, model routing, long-term memory rules. Read this first. |
| `skill.yaml` | Skill metadata (name, version, description). |
| `MEMORY.md` | Long-term memory: preferred tools per task type, project log, deprecation rules. This is what makes the skill smarter over time. |
| `README.md` | This file (English). |
| `README.zh-CN.md` | Chinese version of this README. |
| `USAGE.md` | Detailed usage guide (English). |
| `USAGE.zh-CN.md` | Detailed usage guide (Chinese). |

## Quick start

### 1. Install

Copy this folder into your agent's skills directory, or point your agent at this repository. No build step, no dependencies, no API keys.

```bash
git clone https://github.com/jessealexander3263-dot/tool-finder.git
```

### 2. Use it

When you (or your AI) start a project, tell the AI:

> Use the tool-finder skill first. Read its compact index, pick 1–3 candidate tools, and only then look up details for the winning class.

That is the whole workflow. See `USAGE.md` for the full protocol.

### 3. Let it remember

After each project, append one entry to `MEMORY.md`:

- Date
- Task
- Tool chosen
- Did it work? (yes / no)
- One line on why

Next time a similar task comes up, the skill checks `MEMORY.md` *before* the index. A tool that worked before wins. A tool that failed twice for the same task type is deprecated for that task type — the record is kept, it is just no longer suggested first.

## Routing protocol (summary)

**Step 1 — Read only the compact index.**
Match the task to one class, then to 1–3 candidate tools in that class. Do not open the diagram yet. Score each candidate 0–3 on task fit (+1 if MEMORY.md says it worked well for this task type); highest score wins.

**Step 2 — Fetch one class only, if needed.**
If the index does not settle the choice, fetch details for that one class from the diagram artifact `aimo-xing-gui-hua-tu`. Never load the whole diagram. Never list all the cards.

**Step 3 — If no match, say so.**
If no class matches, say so in one line and ask what kind of tool is needed. Do not guess a tool. Do not invent a tool name, a star count, or a link.

## Fast discovery

Candidates are ranked, not just listed. Step 1 scores each candidate 0–3 on task fit; a tool MEMORY.md says worked well for this task type gets +1. Highest score wins, and the score is written next to each candidate. Matching is bilingual: a Chinese task matches Chinese class names and English tool names and descriptions, and vice versa. Detail is loaded just-in-time: only the winning class is fetched, never the whole diagram.

The idea comes from skill-router (SKRT, https://www.agensi.io/skills/skill-router-1), a free Agensi skill for fast discovery over large SKILL.md libraries. tool-finder takes the ranking, bilingual matching, and just-in-time loading — but stays zero-infrastructure: no binary, no vector index, no hook. The text index is the fast path.

## Token budget

- Never load the full diagram (~30,000–50,000 tokens).
- Cap the candidate list at **3 tools**.
- One line of reason per candidate.
- Check `MEMORY.md` preferred tools first, before the index.

## Compact index at a glance

| Class | When to use |
|---|---|
| 1. Research & search / scraping | Find material, research a topic, scrape a page |
| 2. Speech transcription | Transcribe audio or video to text |
| 3. Video production | Make, cut, or break down a video |
| 4. Multimodal understanding | Read PDFs, docs, images, or audio with a model |
| 5. Coding & code review | Write code, review code, run an engineering workflow |
| 6. Design & visual | Design a page, a diagram, or a visual |
| 7. Marketing & ecommerce | SEO, social, or ecommerce content |
| 8. Writing & copy | Write or de-AI text, Chinese or English |
| 9. Security, compliance & evaluation | Find bugs, reverse engineer, pass app review |
| 10. Logic & engineering method | Plan a project, design a workflow, structure logic |
| 11. Prompt engineering & skill collections | Write prompts or pick from a large skill collection |
| 12. Agent infrastructure & efficiency | Make agents faster, cheaper, or able to call desktop software |
| 13. Distillation | Distill a person, a colleague, or a model into a skill or dataset |
| 14. Game development | Make a game |

Plus 7 Hugging Face groups (distilled models, distilled datasets, distillation tools/tutorials/Spaces, de-AI detection models, de-AI rewriting models, de-AI Spaces, other asset pointers) and 12 model groups — including the **Chinese recent models, Autumn–Winter 2026 batch**: MiniMax M2.1, MiniMax M3.1 Flash, MiniMax M4, GLM-5.4 / GLM 4.7, Qwen4-Max, Step 5, Tencent Hy4, ERNIE 5.5 Flash Base.

Full index with top tools per class: see `SKILL.md`.

## Hugging Face vs GitHub

HF items are **models, datasets, or Spaces. They are not SKILL.md skills.** Do not call an HF item a skill. Route them separately: if the task needs a model to run or fine-tune, look at the HF index; if it needs a skill to install in an agent, look at the GitHub index.

## Model routing

Route model choice separately from skill choice, with the same minimal-token rule.

- General coding / agent task: start from Claude Fable 5.2, GPT-6 Astra, Gemini 4 Carbon, or Grok 4.7.
- Cheap open-weight task: start from DeepSeek V4 Pro / V4.1 Flash, or Kimi K3.1 Pro.
- Recent Chinese model: start from the Chinese recent models group (see above).
- Audio / vision / image / video generation: use the corresponding multimodal group.
- SubQ Savant is an observation item only — do not pick it without asking Leo first.

## Long-term memory

`MEMORY.md` is the skill's memory. It holds:

- **Preferred tools** — one per task type, chosen from real project outcomes.
- **Project log** — every project, what was picked, whether it worked.
- **Deprecation** — a tool that fails twice for the same task type stops being suggested first.
- **Leo's explicit choices** — never overwritten. If Leo said "use X", that is recorded as preferred and used next time.

The memory starts nearly empty (only the skill's creation is logged). It gets useful after a few projects. That is by design — it records *your* outcomes, not someone else's guesses.

## Source of truth

The diagram artifact `aimo-xing-gui-hua-tu` is the source of truth. Star counts in the index are a **2026-12-10 snapshot** from the diagram. Some are author-quoted and unverified (marked with `*` in `SKILL.md`). If a number matters for a decision, verify it against the diagram or the repo before acting.

## License

MIT — use it, fork it, adapt the index to your own tool library. If you adapt it, replace the index with your own classes and top tools, and keep the routing protocol and memory rules; those are the part that saves tokens.

## Author

Built for Leo by JA (JesseAlexander), 2026-12-07. The diagram it routes over is Leo's collected AI model planning diagram.
