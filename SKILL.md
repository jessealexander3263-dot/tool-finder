---
name: tool-finder
description: "Pick the right tool, skill, model, or HF asset from Leo's collected diagram with the least tokens, with ranked fast discovery, and remember what worked. Solves the pain that tools keep piling up in the diagram (132 and growing) while nobody can remember which one to call when a real task arrives."
---

# Tool Finder

Use this skill when the user asks an AI to do a project and the AI needs to pick a tool, skill, model, or HF asset from Leo's collected diagram. Use it before loading any part of the diagram.

## The pain it solves

Leo's diagram keeps growing — 132 Skill-column items and counting — but when a real task arrives, nobody can remember which tool to call. That is three pains in one:

1. **Too many to remember.** No one memorizes 132 tools. The fix is not to memorize: match the task to a type (only ~14 types), then to 1–3 candidates in that type. The user only has to say what they want to do, never a tool name.
2. **Reading the whole diagram costs too much.** A full read is about 30,000–50,000 tokens per project. The fix is a compact index (~1,200 tokens) read first, then one class only if needed — about 95% saved.
3. **No memory of what worked.** The same task gets re-picked from scratch every time, and a tool that failed once gets suggested again. The fix is `MEMORY.md`: a preferred-tools table that wins over the index, a project log after each use, and a twice-failed tool is deprecated for that task type. The tools you actually use become a short "most used" list; the other 100+ stay in the index for when they are needed, not in your head.

The source of truth is the AI model planning diagram artifact `aimo-xing-gui-hua-tu`. The diagram has 10 columns. The columns are 平台, Agent, 模型, Skill, 插件, 数据, 工具, 环境, 机器人, and 视频制作. The Skill column holds 80 GitHub cards in 14 classes plus 38 HF items in 7 groups (index updated 2026-12-12). The Model column holds 12 groups.

## Routing protocol

- Step 0. Split a multi-stage task into stages first, then route each stage separately. A task like "find material, transcribe a video, write a script" is three stages in three classes, and no single tool covers all of them. Do not force one winner for the whole workflow. Route the current stage only, name the other stages and their classes in one line each, and route them when the user reaches them. When `/tool-finder` is invoked, follow this protocol first and skip other start-of-turn skills.

- Step 1. Read only the compact index below. Match the current stage to one class, then to 1 to 3 candidate tools in that class. Do not open the diagram yet. Match bilingually: a Chinese task matches Chinese class names and English tool names and descriptions, and an English task matches them the same way. Score each candidate once, 0 to 3 on how well it fits the stage; if MEMORY.md says it worked well for this task type, add 1 point. Take the highest score; write the score next to each candidate. Do not re-score, do not revisit a score after writing it, and do not flip a winner after scoring. Stars are reference only, never the deciding factor.

- Step 2. Only if the index does not settle the choice, fetch details for that one class from the diagram artifact `aimo-xing-gui-hua-tu`. This is just-in-time loading: fetch detail for the winning class only, never the whole diagram. Use `artifact.inspect` with a question naming that one class only. Never list all cards. This step is Muse-only: on hosts without `artifact.inspect` (DSH, Claude Code, and other hosts), skip it. Do not try to fetch the diagram from the workspace or any other tool instead.

- Step 3. If no class matches, or if the candidates tie after one scoring pass and Step 2 is unavailable on this host, say so in one line and ask the user what is needed next. Do not guess a tool name, a star count, or a link, and do not invent a winner from a tie. For a tie, ask which sub-action comes first in one line, for example research, collect, or scrape.

- Fast discovery here is inspired by skill-router (SKRT): ranked candidates, bilingual matching, just-in-time loading. But this skill needs no binary, vector index, or hook — the text index is the fast path. Vector retrieval is a v2.0 direction, not a current requirement.

## Token budget

- Never load the full diagram. A full read costs about 30000 to 50000 tokens.

- Cap the candidate list at 3 tools. Give one line of reason per candidate.

- Keep every answer short. Name the tool, say what it does in one line, and say why it fits this task in one line.

- Check the preferred tool table in `MEMORY.md` first, before the index. If a preferred tool exists for this task type, start with it.

## Compact index

Stars are a 2026-12-21 snapshot from the diagram. Some are author-quoted and unverified, marked with an asterisk.

| Class | When to use | Top tools |
|---|---|---|
| 一、调研与搜索抓取 | Find material, research a topic, scrape a page | yt-dlp 214255 stars, download video/audio/subtitles from 1000+ sites, no DRM. Agent Reach 119090 stars, read-only access to logged-in sites and Chinese platforms via own Chrome cookies. firecrawl 204217 stars, Agent search and scrape infra. vpngate-home 134 stars, VPN Gate home-broadband node pool, filter dangerous OpenVPN directives and force --script-security 0 first. cf-borrowed-exit, borrow residential exits via Cloudflare, unknown third-party exit, Cloudflare-fronted targets only, abuse-ban risk. deer-flow 85503 stars, long horizon research agent. 虫虫神器 104K stars*, fast data collection skill. |
| 二、语音转写 | Transcribe audio or video to text | video-use, timestamped transcription plus video editing. video-editing-skill, transcription with word level timestamps. |
| 三、视频制作 | Make, cut, or break down a video | hyperframes 86000 stars, web to motion video. Remotion 78668 stars, write videos as React code, data-driven batch rendering. hypit 32120 stars, Video-as-Code, 100 variants per command. autoclip 11213 stars, long video to short video in one link. cinetic 6865 stars, motion-design skill, launch/demo films from a brief. |
| 四、多模态理解 | Read PDFs, docs, images, or audio with a model | anthropics/skills 197273 stars, official document skills for PDF and Office files. multimodal-llm, vision audio and video integration. gemini-skills 7438 stars, official Gemini API/SDK skills incl. Nano Banana 3, Apache-2.0. |
| 五、编程开发与代码评审 | Write code, review code, or run an engineering workflow | addyosmani/agent-skills 118983 stars, production engineering skills. open-code-review 55416 stars, line level code review. cursor/plugins 17557 stars, Cursor official plugin spec. |
| 六、设计与视觉 | Design a page, a diagram, or a visual | taste-skill 118514 stars, art direction for agents. impeccable 115021 stars, design skill that removes AI looking design. archify 97801 stars, ideas to interactive architecture diagrams. langcore-live2d-studio 3092 stars, Live2D studio, AGPL-3.0 code, character assets CC BY-NC-ND, needs Nano Banana 3. blender-anything 1606 stars, phone video of a real space rebuilt to scale in Blender, MIT, needs Blender 5 + ffmpeg + Python 3.10+, not one-click. |
| 七、营销与电商 | SEO, social, or ecommerce content | claude-seo 33619 stars, SEO suite with 29 sub skills. instagram-agent-skill 10708 stars, 13 skills run one Instagram account, human posts. seo-skills, SEO skill group. |
| 八、写作与文案 | Write or de-AI text, Chinese or English | humanizer 72553 stars, de-AI writing skill with 26 rules. Humanizer-zh 23611 stars, Chinese version. stop-slop 19143 stars, removes AI cliche tone. |
| 九、安全、合规与评测 | Find bugs, reverse engineer, or pass app review | REA 330000 stars*, binary reverse engineering. Claude-BugHunter 17792 stars, 82 skills for 24 vulnerability types. app-store-compliance 1835 stars, 117 app store rejection patterns. |
| 十、逻辑与工程方法 | Plan a project, design a workflow, or structure logic | superpowers 324162 stars, engineering discipline library. icm-architect 7296 stars, design any process as an ICM workspace skill. mattpocock/skills, real engineering workflow collection. |
| 十一、提示词工程与技能合集 | Write prompts or pick from a large skill collection | ai-flavor-remover 1209 stars, Chinese de-AI prompt. De-AI-Prompt-Enhancer 995 stars, Chinese de-AI prompt plus style cloning. awesome-claude-skills, large skill collection. openai/plugins, OpenAI official Codex plugin examples, successor of deprecated openai/skills. |
| 十二、Agent 基础设施与效率 | Make agents faster, cheaper, or able to call desktop software | ECC 306000 stars, agent performance optimization system. caveman 121347 stars, token saving minimal replies. hindsight 68345 stars, Agent memory that learns, 21 SKILL.md files, memory product not a pure skill repo. CLI-Anything 60551 stars, auto generate CLIs for desktop software. muse-skill-manager, inventory installed skills, find unused/conflicting ones. |
| 十三、蒸馏 | Distill a person, a colleague, or a model into a skill or dataset | Nuwa 38867 stars, distill a public figure into a SKILL.md. distilly 26697 stars, distill a departed colleague into a skill. distilabel 3461 stars, synthetic data plus AI feedback framework. |
| 十四、游戏开发 | Make a game | opengame 3548 stars, Super Game Agent, 20 plus coding agents as a game studio. |

## HF index

HF items are models, datasets, or Spaces. They are not SKILL.md skills. Do not call an HF item a skill.

| HF group | When to use | Top items |
|---|---|---|
| HF 一、蒸馏模型 | Need a distilled model to run or fine tune | DeepSeek-R1-Distill series, official R1 distillation. gpt-oss-120b-Distill-Llama3.1-8B-v2, GPT-oss reasoning distilled into Llama 3.1 8B. rico03/Qwen4-35B reasoning-distilled GGUF, 81,402 downloads, 3 straight days top 3. lordx64/Qwen3.6-35B reasoning-distilled Q8_0 GGUF, spike ended (149→2,204, then flat). MOSS-Base-Distill-4step-LoRA, pairs with collected MOSS-SFT. |
| HF 二、蒸馏数据集 | Need reasoning training data | AM-DeepSeek-R1-Distilled-1.4M, 1.4M R1 reasoning records. Bespoke-Stratos-17k, 17k R1 reasoning records. |
| HF 三、蒸馏工具、教程、Space | Learn or run distillation | TRL GOLD Trainer, cross tokenizer online distillation. Transformers distillation tutorial, ViT teacher to MobileNet student. |
| HF 四、去味检测模型 | Check whether text looks AI written | tropa-mini-ai-text-detector, 93 percent recall at 0.5 percent false positive. tmr-ai-text-detector, RoBERTa detector, RAID AUROC 99.28 percent. |
| HF 五、去味改写模型 | Rewrite AI text to sound human | humanizer, 12B Chinese and English de-AI rewriting, local offline. Humanize-Ai, OPT-1.3B LoRA rewriting. HiggsQi/essay-humanizer, English essay de-AI model, 3 days of double-digit download growth. HiggsQi/novel-humanizer, novel-text de-AI rewriting. |
| HF 六、去味 Space | Detect or rewrite in a web app | AI_Detector, ModernBERT ensemble detector. AI Text Humanizer and Detector Pro, detection plus rewriting app. |
| HF 七、其他能力类资产指针 | Speech transcription and other pointers | whisper-large-v3, ASR model, about 5.35M downloads. whisper-large-v3-turbo, faster transcription variant. |

## Model routing

Route model choice separately from skill choice, with the same minimal token rule. Do not load the Model column to pick a skill, and do not load the Skill column to pick a model.

- For a general coding or agent task, start from Claude Fable 5.2, GPT-6 Astra, Gemini 4 Carbon, or Grok 4.7 in the Model column.

- For a cheap open weight task, start from DeepSeek V4 Pro or V4.1 Flash, or Kimi K3.1 Pro.

- For a recent Chinese model, start from the 中国近期新模型 2026 秋冬批次 group. It holds 8 real cards. The cards are MiniMax M2.1, MiniMax M3.1 Flash, MiniMax M4, GLM-5.4 and GLM 4.7, Qwen4-Max, Step 5, 腾讯 Hy4, and ERNIE 5.5 Flash Base.

- For audio, start from the 多模态听觉 group. For vision, start from 多模态视觉理解. For image generation, start from 多模态图像生成. For video generation, start from 多模态视频生成.

- SubQ Savant is an observation item only, not a chosen model. Do not pick it without asking Leo first.

## Long term memory

- After each project, append one entry to `MEMORY.md` in this skill folder. Record the date, the task, the tool chosen, whether it worked, and one line on why.

- Before picking a tool, read the preferred tool table in `MEMORY.md`. A preferred tool for this task type wins over the index, unless Leo says otherwise in this conversation.

- If a tool fails twice for the same task type, mark it deprecated for that task type in `MEMORY.md` and stop suggesting it first. Keep the record, do not delete it.

- Never overwrite a choice Leo made explicitly. If Leo said use a specific tool, record it as a preferred tool and use it next time for the same task type.

- If Leo corrects a pick, record the correction in `MEMORY.md` the same day, with the tool Leo preferred instead.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
