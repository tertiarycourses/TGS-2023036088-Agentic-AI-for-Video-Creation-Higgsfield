# Agentic AI for Video Creation — Claude + Higgsfield edition

Turn an idea into a published short video in two days. You set up Claude Desktop as your video studio, let Claude drive Higgsfield to shoot every scene, cut the episode in LahLah Video, and publish it to TikTok or YouTube with the AI label on. One story runs through every lab: Kopi & Coins, a Singapore studio that makes 60-second money micro-dramas.

| Course detail | Information |
|---|---|
| Course code | `TGS-2023036088` |
| Programme | WSQ |
| TSC | Video Editing-4 (`MED-MPN-4005-1.1`), Skills Framework for Media |
| Duration | 2 days, 16 hours (14 training hours + 2 assessment hours) |
| Class time | 9:30 AM – 6:30 PM |
| Version | v6.1, Claude + Higgsfield edition, 9 November 2026 |
| Other edition | v5.0, Flova + Hermes — [TGS-2023036088-Agentic-AI-for-Video-Creation](https://github.com/tertiarycourses/TGS-2023036088-Agentic-AI-for-Video-Creation) |
| Registration | [View course details and register](https://www.tertiarycourses.com.sg/wsq-agentic-ai-for-video-creation.html) |
| Funding | Up to 70% SkillsFuture funding for eligible Singapore Citizens and PRs (50% baseline; 70% for SMEs and learners aged 40 and above). Eligibility and terms apply. |

## The flow you build

**Idea → prompt → storyboard → script and cinematic prompts → Higgsfield → LahLah Video (or CapCut) → TikTok or YouTube**

| Stage | What does the work | You approve |
|---|---|---|
| Idea and story | Claude + the `storytelling` skill, started from a Prompt Builder template | The brief and script |
| Storyboard | The `storyboard` skill, as an HTML artifact beside the chat | The storyboard (reply APPROVED) |
| Script and prompts | The `video-script` skill: shots, asset descriptions, image-to-video prompts with Higgsfield camera presets | The script (reply APPROVED) |
| Generate | The `higgsfield-video` skill calls Higgsfield over MCP: reference stills, **low-res drafts first, then 1080p upgrades of approved drafts**; every asset filed in one Higgsfield folder | The credit budget and each batch |
| Edit | LahLah Video opens Claude's `lahlah-edit.json`; voice commands; or CapCut with the `.srt` | The cut |
| Check and publish | The `kopi-compliance-review` and `platform-publish` skills; private or draft upload with the AI label on | The upload |

## Labs: one studio, seven labs

Open [`labs/index.html`](labs/index.html) for the labs home page (Higgsfield sign-up, the LahLah Video install prompt, every lab's prompt page) and [`labs/prompt-builder.html`](labs/prompt-builder.html) to build any prompt: pick a stage, a genre (micro-drama, product ad, explainer, UGC, music video and more) and a platform (TikTok, YouTube, Shorts, Reels, micro-drama apps, LinkedIn), tick as many camera presets, angles, lenses, lighting and grades as you like, and copy the prompt into Claude.

| Lab | Day | What you do | K & A |
|---|---|---|---|
| 01 · Set Up Your Claude Video Studio | 1 | Upload five skills, connect Higgsfield (`https://mcp.higgsfield.ai/mcp`), create the project, install LahLah Video with Claude | K5 (preview) |
| 02 · Plan the Story with Claude and the Storytelling Skill | 1 | Brief, 60-second script, script review for edits, quality-issue forecast | K1, A1 |
| 03 · Storyboard Artifact, Editing Standards and Work Plan | 1 | Asset bible, storyboard artifact you approve, standards, work plan | A2, A3 |
| 04 · Create Episode 1 with Claude and Higgsfield | 1 | Scene and cinematic prompts, budget, reference stills, low-res drafts, 1080p upgrades, hand-off | K2, A4 |
| 05 · Edit, Review and Refine in LahLah Video | 2 | Cut by voice, story review, technical QC, three fixes, v2 (mock clips included) | K2, K3, A4, A5 |
| 06 · Build a Compliance Skill and Plan Remedial Actions | 2 | Your own skill, findings, remedial action plan, v3 | K4, A6 |
| 07 · Mini Capstone: Your Own Short Film, Idea to Upload | 2 | Your own short film through the whole skill chain, private upload with the AI label, adoption plan | K5, A7 |

Each lab folder holds a README (PDF), a prompt page with one-click copy, the prompts as PDF, mock assets (templates, samples, skill ZIPs, practice clips) and an evidence checklist. No Markdown is needed to run a lab.

## Tools

- **Claude Desktop** with code execution on, a custom connector and skills.
- **Higgsfield**: start with the free 3-day Plus trial — 100 credits, used through the Claude connector — at [higgsfield.ai?fpr=alfred-d0d32b](https://higgsfield.ai?fpr=alfred-d0d32b) (the trainer's affiliate link; the trainer may earn a commission). A card is needed and the trial renews to Plus unless cancelled within 3 days. Every MCP generation spends credits.
- **[LahLah Video](https://github.com/alfredang/LahLahVideo)** — free, CapCut-style desktop editor for Mac and Windows that opens Claude's hand-off file and takes voice commands. Lab 1 installs it by asking Claude:

  > Install LahLah Video on this computer. Detect whether I am on macOS or Windows. On macOS run: `curl -fsSL https://raw.githubusercontent.com/alfredang/LahLahVideo/main/install/install.sh | bash` . On Windows run in PowerShell: `irm https://raw.githubusercontent.com/alfredang/LahLahVideo/main/install/install.ps1 | iex` . Show me each command before you run it, then confirm that LahLah Video opens.

- **CapCut desktop** works too: import the clips in filename order and `captions.srt`.

## Learning outcomes

- **LO1:** Develop editing strategies and work plans to achieve creative vision.
- **LO2:** Assess edited footage to enhance storytelling and ensure technical compliance.
- **LO3:** Develop remedial actions to ensure industry compliance and facilitate the adoption of new technologies in visual editing.

## Topics

1. **Creative Strategy and End-to-End Video Production with Agentic AI** — AI history and its impact on video; use cases (AI movies, micro-dramas, singers, influencers, marketing videos) with YouTube examples; Higgsfield basics (characters, locations and props, Cinema Studio, Supercomputer); storytelling and storyboard principles; your Claude studio (skills, connector, project); installing LahLah Video; the *Ah Ma's Love Letter* demo (embedded); quality issues, script review, standards, work plans.
2. **AI-Assisted Video Editing, Storytelling and Quality Assurance** — the production run through Claude, references, camera presets, the scene prompt formula, draft low-res then upgrade, micro-drama, platforms, the case study *过来人 The OGs* (embedded), story and technical review, LahLah Video and CapCut.
3. **Workflow Optimisation, Industry Compliance and Emerging Video Technologies** — Claude Skills, industry standards, remedial actions, publishing with AI labels, emerging technology and adoption.

## Courseware

- [Slide deck (PPTX)](courseware/PPT-Agentic%20AI%20for%20Video%20Creation-v6.1.pptx) · [PDF](courseware/PPT-Agentic%20AI%20for%20Video%20Creation-v6.1.pdf) — the YouTube examples play in PowerPoint Slide Show after **Enable Content**; the *Ah Ma's Love Letter* demo is embedded and plays offline.
- [Learner Guide (DOCX)](courseware/LG-Agentic%20AI%20for%20Video%20Creation.docx) · [PDF](courseware/LG-Agentic%20AI%20for%20Video%20Creation.pdf)
- [Lesson Plan (DOCX)](courseware/LP-Agentic%20AI%20for%20Video%20Creation.docx) · [PDF](courseware/LP-Agentic%20AI%20for%20Video%20Creation.pdf)

## Assessment

Day 2, 4:30 to 6:30 PM, open book, Competent or Not Yet Competent:
- **Written Assessment (SAQ):** 5 questions on K1–K5, 1 hour.
- **Practical Performance:** 3 tasks on A1–A7, 1 hour. Evidence is screenshots of your lab work plus the video files you upload to the LMS.

## Public package boundary

Published here: the slide deck, the Learner Guide, the Lesson Plan and the lab pack. Kept private (Google Drive and the TMS only): assessment papers and answer keys, the Facilitator Guide, the Assessment Plan, build tooling and credentials.

## Provider

Tertiary Infotech Academy Pte Ltd, UEN 201200696W.
