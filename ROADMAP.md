# tool-finder roadmap

Where this skill goes next. Order: fix the pain first, then save more tokens, then automate. v1.1 is the priority — do not jump to v2 before memory is working.

## v1.0.1 — Fast discovery (done, 2026-12-08)

- Ranked fast discovery integrated from skill-router (SKRT): candidates scored 0–3 on task fit (+1 from memory), bilingual Chinese/English matching, just-in-time loading of the winning class only.
- Still zero-infrastructure: no binary, no vector index, no hook. Vector retrieval stays a v2.0 direction.

## v1.0.2 — DSH feedback fix (done, 2026-12-09)

- Multi-stage tasks are routed per stage, not forced into one winner. Scoring happens once, with no re-scoring or winner flipping. Step 2 diagram fetch is Muse-only; other hosts skip it instead of trying another tool. A tie after one pass is declared in one line and the user is asked which sub-action comes first, instead of inventing a winner. Invocation takes precedence over other start-of-turn skills.
- Feedback came from a DSH test on 2026-12-09: a three-stage Douyin skincare video task tied 2-2-2 on the first stage, the agent looped and flipped scores for minutes, and the diagram fetch was unavailable on DSH.

## v1.0.3 — Index refresh to 117 items (done, 2026-12-10)

- Index updated to the current diagram: GitHub 77→79, HF 35→38, total 117. New items indexed: yt-dlp, Agent Reach, Remotion, hindsight, HiggsQi/essay-humanizer, rico03 and lordx64 GGUFs.
- The three pain points written into the skill description: tool accumulation, full-diagram token cost, no memory.
- Pushed to GitHub; not yet submitted to Agensi, so the live listing stayed at v1.0.2.

## v1.0.4 — Index refresh to 118 items (done, 2026-12-12)

- Diagram grew to 118 after Leo approved recording vpngate-home (Skill 一、调研与搜索抓取, 134 stars, with the commenters' OpenVPN security warning) and Antigravity (platform Harness layer). GitHub 79→80, whole diagram 354→356 cards.
- Only the index and counts changed; routing protocol unchanged. Pushed to GitHub and submitted to Agensi on 2026-12-12; approved and live the same day.

## v1.0.5 — Index refresh to 132 items (done, 2026-12-22)

- Index updated to the current diagram: GitHub 80→90, HF 38→42, total 132. New items indexed: muse-skill-manager, cf-borrowed-exit, openai/plugins, langcore-live2d-studio, HiggsQi/novel-humanizer, MOSS-Base-Distill-4step-LoRA, cinetic, gemini-skills, blender-anything. Six more collected items count toward the total without index rows.
- Only the index and counts changed; routing protocol unchanged.

## v1.1 — Make memory actually work (first priority)

- `MEMORY.md` is still empty, so the preferred-tools table has no data and the skill cannot get smarter yet.
- After every project, log one entry: date, task, tool chosen, whether it worked, one line on why.
- Add the rule: a tool that fails twice for the same task type gets deprecated for that type and a backup is tried instead.
- Done when: after 5–10 real projects, the preferred table covers 10+ task types, so most tasks hit at step 0 without reading the index.

## v1.2 — Auto-sync the index

- The index is a 2026-12-07 snapshot. Every new tool added to the diagram (for example the recent Chinese models) makes it stale.
- Sync rule: when a daily / weekly list run collects a new tool, update only that class in the index, and keep the index under 2,000 tokens.
- Star counts are not re-checked daily — only when a count would change the choice.

## v1.3 — Add a verification step

- Routing today trusts a one-line description, which can pick the wrong tool.
- Add one lightweight check: before settling on a candidate, look at its README / install method and confirm it still works and is not abandoned.
- Log failures in memory. Mark classes with low success rates in the index.

## v2.0 — From hand-written index to automatic retrieval

- When the library grows to 500–1,000 cards, a hand-written index stops working. Switch to vector retrieval (RAG): search the task description, return the 3–5 most relevant cards, then pick with the current protocol.
- Memory stays. RAG solves "can it be found", memory solves "did it work last time".

## v2.1 — Share across agents

- Today the skill only runs on Leo's side. Next, let WorkBuddy, Codex, Claude Code and other agents read the same index and the same memory, so tool choice is consistent instead of one agent picking A and another picking B.
- Memory lives in the private leo-knowledge repo, shared with other AIs. JA writes it, other AIs read it.

## v3.0 — Publish as a generic template

- Replace Leo's diagram with a blank template: anyone fills in their own classes and favourite tools, and the routing protocol and memory rules work unchanged for any tool library.
- Only then consider listing it in a skill marketplace / awesome list, with a demo video: same task, ~40,000 tokens without the skill, ~1,200 with it.

## Status

- Current version: v1.0.5 (index refresh to 132 items, 2026-12-22; v1.0.4 index refresh to 118 items went live on Agensi 2026-12-12).
- Next up: v1.1 — fill memory from real projects.
