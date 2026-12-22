# tool-finder — Detailed Usage Guide (English)

This guide explains, step by step, how to use `tool-finder` in a real project, how the token saving actually works, how long-term memory works, and what to do when it fails. It is the long version of `README.md`. If you only need the 30-second version, read the README instead.

---

## 1. Who this is for

You have a large, personally collected library of tools — in Leo's case, the AI model planning diagram with 132 indexed Skill/HF items — and you ask an AI to do projects with it. You want the AI to pick the right tool every time, without paying 30,000–50,000 tokens just to *look at the list*.

If your library is small (under ~30 tools), you do not need this skill. Just paste the list. This skill pays off when the list is too big to read every time.

## 2. The core idea in one paragraph

**Never read the whole library. Read a small index, pick a class, then read only that class.**

The index is a table: 14 GitHub skill classes + 7 HF groups + 12 model groups, each with a one-line "when to use" and 3–5 top tools. It costs ~1,170 tokens. A full diagram read costs ~30,000–50,000 tokens. The index is enough to route ~90% of tasks. The remaining ~10% need one class lookup, which costs a few hundred to ~2,000 tokens. Total per project: ~1,200–3,000 tokens, instead of 30,000–50,000.

## 3. Setup

### 3.1 Install

```bash
git clone https://github.com/jessealexander3263-dot/tool-finder.git
```

Copy the `tool-finder` folder into your agent's skills directory. There is no build step, no dependency to install, no API key, no server to run. The skill is three text files plus the docs in this repo.

### 3.2 Tell your agent to use it

`tool-finder` is not automatic. Your agent will not know to use it unless you (or your agent's system prompt) say so. Add one line to your project instructions, or say it at the start of a project:

> Before picking any tool, skill, or model for this project, use the tool-finder skill. Follow its routing protocol in SKILL.md.

If your agent supports skill invocation by name, `tool-finder` is the name. If it does not, paste the first line of `SKILL.md` ("Use this skill when…") into the conversation — that is enough to trigger the protocol.

### 3.3 Point it at your own library (optional)

Out of the box, the index routes over Leo's diagram (`aimo-xing-gui-hua-tu`). If your library is different, replace the "Compact index" table in `SKILL.md` with your own classes and top tools, and keep the routing protocol, token budget, and memory rules unchanged. Those three are the reusable part; the index is just data.

Keep the index small. The rule of thumb: **if the index is over 2,000 tokens, it is too big.** Cut tools per class to 3, cut descriptions to one line, or split a class in two.

## 4. The routing protocol, step by step

### Step 0 — Check memory first (before the index)

Open `MEMORY.md` and look at the **Preferred tools** table.

- If there is a preferred tool for this task type, **start with it**. Do not re-route from scratch.
- Only if there is no preferred tool, or the preferred tool does not fit this specific task, go to Step 1.

This is the cheapest step of all: the preferred table is a few dozen lines. It is also how the skill gets smarter — every project that ends well writes a preferred tool here.

### Step 1 — Read only the compact index

Read the "Compact index" table in `SKILL.md` (about 1,170 tokens). Do not open the diagram.

Match the task in two hops:

1. **Task → class.** Read the "When to use" column. Pick the *one* class that fits best. If two classes fit, note both, but pick the better one first.
2. **Class → 1–3 candidate tools.** From the "Top tools" column of that class, pick up to 3 candidates. Rank them by fit, not by star count. Stars are a popularity snapshot (2026-12-07), not a quality ranking. Match bilingually: a Chinese task matches Chinese class names and English tool names and descriptions, and an English task matches them the same way. Score each candidate 0–3 on task fit; if MEMORY.md says it worked well for this task type, add 1 point. The highest score wins — write the score next to each candidate.

Write the answer in this format:

```
Task: <one line>
Class: <class name>
Candidates:
1. <tool> — <what it does, one line> — <why it fits, one line> — score: <0–4>
2. <tool> — …
3. <tool> — …
```

If one candidate is clearly right, stop here. Do not fetch more detail "just to be safe" — that is exactly the token waste this skill exists to prevent.

### Step 2 — Fetch one class only, if needed

Fetch more detail **only** when:

- The index does not settle the choice (e.g. two candidates look equally good, or the top tools do not cover a specific requirement), or
- You need a fact the index does not have (e.g. an exact install command, a price, a licence, a link).

When you do fetch, fetch **one class only** from the diagram artifact `aimo-xing-gui-hua-tu` — for example, "only class 十、逻辑与工程方法". Never ask for the whole diagram. Never ask for "all cards". Never list all the cards in the answer.

After the fetch, pick the winner and write it down in the same format as Step 1, plus one line saying what the fetch added ("Checked class X: tool A supports Y, tool B does not").

### Step 3 — If no class matches, say so

If no class in the index matches the task:

1. Say so in one line: "No class in the index matches <task>."
2. Ask the user what kind of tool is needed, or suggest searching the web for a new tool.
3. Do **not** guess a tool. Do **not** invent a tool name, a star count, or a link. An invented tool is worse than no tool — it wastes the whole project.

If the user then points you at a new tool, record it in `MEMORY.md` (see §6) so the next similar task routes to it.

### Step 4 — Pick a model separately (if the task needs one)

Model choice and skill choice are routed **separately**. Do not load the Model column to pick a skill, and do not load the Skill column to pick a model.

- General coding / agent task → Claude Fable 5.2, GPT-6 Astra, Gemini 4 Carbon, or Grok 4.7.
- Cheap open-weight task → DeepSeek V4 Pro / V4.1 Flash, or Kimi K3.1 Pro.
- Recent Chinese model → the "Chinese recent models, Autumn–Winter 2026" group: MiniMax M2.1, MiniMax M3.1 Flash, MiniMax M4, GLM-5.4 / GLM 4.7, Qwen4-Max, Step 5, Tencent Hy4, ERNIE 5.5 Flash Base.
- Audio / vision / image / video generation → the corresponding multimodal group.
- SubQ Savant is an observation item only. Do not pick it without asking Leo first.

## 5. Hugging Face vs GitHub — do not mix them

This is the most common routing mistake, so it gets its own section.

- **GitHub items are SKILL.md skills.** They are installed into an agent (Claude Code, Codex, Cursor, Gemini CLI, Pi, …) and the agent *uses* them.
- **Hugging Face items are models, datasets, or Spaces.** They are run, fine-tuned, or opened in a browser. They are **not** skills. Do not call an HF item a skill, and do not try to "install" one into an agent as a skill.

Routing rule:

- Task needs a skill to install → GitHub index (14 classes).
- Task needs a model to run / fine-tune, training data, or a web demo → HF index (7 groups).
- Task needs both (e.g. "distill a model, then use it as a skill") → route twice, once per index, and say so.

## 6. Long-term memory — how it works

`MEMORY.md` has three parts. All three are plain text, human-editable, and append-only in spirit (never delete a record; mark it superseded instead).

### 6.1 Preferred tools table

One row per task type:

| Task type | Preferred tool | Why | Since |
|---|---|---|---|
| e.g. "long video → short clips" | autoclip | Worked 3 times, one link in, clips out | 2026-12-07 |

Rules:

- A preferred tool **wins over the index**. If the table has one for this task type, start with it.
- A preferred tool is only set from a **real project outcome**, never from a guess or a star count.
- If Leo explicitly says "use X for this", record X as preferred immediately, even if the project has not finished yet. Leo's explicit choice is never overwritten.
- If Leo corrects a pick ("no, use Y instead"), record the correction the same day, with Y as preferred.

### 6.2 Project log

One entry per project, appended after the project ends:

```
2026-12-07 — Task: cut a 40-min livestream into shorts. Tool: autoclip. Worked: yes. Why: one link, 6 usable clips, no manual editing.
2026-12-08 — Task: … Tool: … Worked: no. Why: …
```

Keep it to one line per project plus one "why" line. If the log gets long, that is fine — it is only read when routing a similar task, and the preferred table (not the full log) is what Step 0 reads.

### 6.3 Deprecation rule

- A tool that **fails twice for the same task type** is marked deprecated *for that task type* in `MEMORY.md` and is no longer suggested first for it.
- Keep the record. Do not delete it. A future version of the tool may fix the problem, and the history is useful.
- Deprecation is per task type, not global. A tool can be deprecated for "long video → shorts" and still be preferred for "transcribe a meeting".

### 6.4 What memory does NOT do

- It does not store chat content, personal data, or the content of Leo's projects. Only: task type, tool, outcome, one-line reason.
- It does not auto-update. Someone — the AI or Leo — has to append the entry after the project. If no one writes it down, the skill does not learn. Make "append to MEMORY.md" the last step of every project checklist.
- It does not override Leo. See §6.1.

## 7. Worked examples

### Example 1 — "Cut this livestream into short videos"

1. **Memory first:** `MEMORY.md` preferred table has "long video → shorts → autoclip". Start with autoclip.
2. **Index (if memory were empty):** task → class 三、视频制作 → candidates: autoclip — score: 3, hyperframes — score: 1, hypit — score: 1. autoclip fits ("one link, long video to short video"), hyperframes is for generating motion video, hypit is Video-as-Code. Pick autoclip.
3. **Fetch?** No. The index settles it. Tokens used: ~1,200.
4. **After:** append to `MEMORY.md`: date, task, autoclip, worked yes/no, why.

### Example 2 — "I need a Chinese model that can code, cheap, open weights"

1. **Memory first:** no preferred model for this task type yet.
2. **Index:** this is a *model* task, not a skill task → model routing (§4, Step 4). "Cheap open-weight" → DeepSeek V4.1 Flash or Kimi K3.1 Pro. "Chinese" → both qualify. Pick DeepSeek V4.1 Flash for lowest cost, note Kimi K3.1 Pro as the stronger-coding alternative.
3. **Fetch?** Only if the user needs exact pricing or context limits — then fetch only the model group, not the whole Model column.
4. **After:** if it worked, record it as the preferred model for "cheap Chinese open-weight coding".

### Example 3 — "Distill how Lin Wen talks into a skill"

1. **Memory first:** no entry.
2. **Index:** task → class 十三、蒸馏 → candidates: Nuwa (distill a public figure into a SKILL.md), Distilly (distill a colleague), distilabel (synthetic data). Nuwa fits the "distill a person" part.
3. **Fetch?** The index says what Nuwa does, but not its exact method. Fetch only class 十三 to get the method, then follow it.
4. **After:** record Nuwa as preferred for "distill a person into a skill", with a note on what worked.

### Example 4 — No match

Task: "Find a tool that turns a Figma file into a WeChat Mini Program."

1. **Memory:** no entry. **Index:** no class covers Figma → Mini Program. Design & visual is close, but none of its top tools do this.
2. **Say so:** "No class in the index matches Figma → Mini Program."
3. **Ask / search:** ask Leo, or search the web for a maintained tool, and record whatever is found in `MEMORY.md` for next time.

## 8. Token math (so you can check the claim)

| What you read | Approx. tokens |
|---|---|
| Full diagram (10 columns) | 30,000–50,000 |
| Compact index in SKILL.md | ~1,170 |
| One class detail (on demand) | ~300–2,000 |
| MEMORY.md preferred table | <200 |
| **Typical project (index + memory)** | **~1,200–1,400** |
| **Typical project (index + memory + one class)** | **~1,500–3,000** |

Saving vs a full read: roughly **90–97%**. The exact number depends on the class fetched; the point is that the index, not the diagram, is the default read.

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| AI still loads the whole diagram | The agent was not told to use tool-finder, or its system prompt overrides it | Say "use tool-finder first" at the start of the project; add it to the project instructions |
| AI picks a tool that does not exist | It guessed instead of saying "no match" | Remind it of Step 3; check that the index it read is the current one in SKILL.md |
| AI picks an HF model as if it were a skill | GitHub/HF confusion | Point it at §5; HF items are models/datasets/Spaces, not skills |
| Memory never improves routing | No one appends to MEMORY.md after projects | Make "append one MEMORY.md entry" the last checklist item of every project |
| Index is out of date (new tool in the diagram, not in the index) | Diagram updated, index not synced | Update the index table in SKILL.md from the diagram; keep it under 2,000 tokens — drop the weakest tool in a class if you must add one |
| A preferred tool stops working | Tool updated, broke, or the task changed slightly | Record the failure in the project log; after the second failure for that task type, deprecate it (§6.3) and re-route |

## 10. Updating the skill

- **Diagram changes → index changes.** When Leo adds a tool to the diagram, add it to the index only if it belongs in a class's top 3–5. Otherwise leave the index alone; the class lookup in Step 2 will still find it.
- **Keep the index under 2,000 tokens.** If it grows past that, you have added too much detail. Cut descriptions to one line, or drop the weakest tool per class.
- **Star counts are a snapshot (2026-12-07).** They go stale. Do not re-verify them every day; verify a number only when it would change the pick.
- **Version the skill.** Bump the version in `skill.yaml` when the index or the protocol changes, and note what changed in `MEMORY.md` or the repo's commit message.

## 11. FAQ

**Q: Why not just use RAG / embeddings over the diagram?**
A: That also works, and for a very large library it is the right next step. But it needs an index server, embeddings, and maintenance. tool-finder is the zero-infrastructure version: a hand-kept table and a text file for memory. If your library grows past ~1,000 tools, graduate to RAG — and keep the memory file, which RAG does not replace. Vector retrieval is the v2.0 direction; the current scoring plus just-in-time loading already ranks candidates without any infrastructure.

**Q: Can I use this with a different AI (not Muse)?**
A: Yes. SKILL.md is plain Markdown with a protocol any instruction-following model can follow. The only Muse-specific part is the reference to the `aimo-xing-gui-hua-tu` artifact; replace that with wherever your diagram lives.

**Q: Does the skill call any API or send data anywhere?**
A: No. It is text files. It reads the diagram artifact only when Step 2 says to, and it writes only to `MEMORY.md` in this folder.

**Q: What if two tools in the same class are equally good?**
A: Pick the one with the better `MEMORY.md` record. If neither has a record, pick the one whose one-line description matches the task more closely, note the runner-up in one line, and record the outcome after the project — that is how the tie gets broken next time.
