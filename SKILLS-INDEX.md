# Skills index: how an AI learns this workflow

A "skill" here means a folder of instructions (usually a SKILL.md plus scripts and references) that an AI agent loads so it follows a proven procedure instead of improvising. Different AI platforms load skills differently: Claude and Muse use skill folders, Codex and other coding agents can be pointed at the same markdown, and a plain chat AI can simply be pasted the SINGLE-FILE-PLAYBOOK.md from this package. The knowledge is portable because it is plain text.

## The skills behind this playbook

| Skill | Source | Teaches the AI |
|---|---|---|
| ffmpeg-skill | https://github.com/imusiro/ffmpeg-skill | The full ffmpeg editing workflow: probe first, plan with dry runs, cut/join/caption/overlay in the right order, loudness, platform export checks, and visual QA with contact sheets. |
| video-editing-playbook | https://github.com/yash-gadodia/video-editing-playbook | Short-form craft: hook rules, pacing measured from real reels, caption and graphics rules, proof cutaways, sound rules, format recipes (talking head, testimonial, explainer, cutout). |
| Remotion Skills | https://github.com/remotion-dev/skills | Official Remotion guidance for coding agents: components, animation, captions, transitions, rendering. |
| Remotion MCP | `@remotion/mcp` (npm, official) | Documentation search only: lets an agent check the current Remotion API while writing code. It does not render anything by itself. |
| HyperFrames skills | https://github.com/heygen-com/hyperframes | HTML-to-video workflows: embedded captions, talking-head recuts, motion graphics, reference style matching. Optional second engine. |
| motion-design-skill | https://github.com/LottieFiles/motion-design-skill | Timing and easing principles so agent-made animation moves like an animator made it. |

## Skills and instruction files inside this package

| File | Use |
|---|---|
| `SINGLE-FILE-PLAYBOOK.md` | The master document. Any AI, any platform: give it this file and it has the workflow, the rules, the repo list, and the deliverables. |
| `agent-instructions/EDITING-AGENT.md` | A literal, follow-it-exactly instruction file for an editing agent doing one video. Proven in production: it was used to brief editing agents who had never edited for the creator before, and to score their work. Hand it to the AI together with each raw clip, its transcript, its word timestamps, and a short brief. |

## How to load these, by platform (general guidance)

- **Claude / Muse / Muse:** put skill folders where your setup loads skills from, or paste SINGLE-FILE-PLAYBOOK.md into the project instructions. 
- **ChatGPT / Codex:** add SINGLE-FILE-PLAYBOOK.md to the project files or paste it at the start of the session, then use the prompts in PROMPT-TO-GIVE-YOUR-AI.md.
- **Grok / other agents:** same pattern: the single file first, then the recording, then the starter prompt.
- **Any AI without file or code access:** it can still write your edit plan, your captions from a transcript you paste, and your QA checklist. It cannot render. Be honest about that line instead of pretending a chat window edited a video.

## The rule that makes skills work

When the creator corrects a video, the correction is not complete until it is written into the skill or personal rules as a standing rule, with a date. "Captions covered my mouth in the zoomed shot" becomes "Captions must never sit across the face or mouth in any framing; recheck in zoomed shots." That one habit is the whole compounding advantage of this system.
