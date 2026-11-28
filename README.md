# Austin's AI Video Editing Kit

**Open-sourced by Austin Braham. The system that turns a raw voice or video recording into a finished social video, without the creator ever touching editing software.**

Built from real edits: dozens of talking-head videos edited end to end by an AI agent (Jasper, Austin's Muse) using local, free, open-source tools. Every rule in here was learned from a real correction on a real video. Nothing is theory copied from a blog post.

## Who this is for

You have thoughts worth sharing. You do not make content because editing feels like the hard part.

With this package, your only jobs are:
1. Record yourself talking (phone video, or even just a voice recording).
2. Hand the recording, plus this package, to an AI.
3. Review the finished video and give plain-language notes ("that caption covered my mouth", "too slow in the middle").

The AI does the editing. And when it hands you a video, it does not just drop it and leave: it must ask if you want any changes, recommend a few specific improvements it noticed itself, and show you a menu of what can be changed, because most people have no idea what is even possible to ask for. That review round is a required step in the playbook, not a nice extra. Your corrections become new rules in your copy of the playbook, so it gets better every video.

## How to use this package

### If you are the human
1. Pick an AI that can run code and use a terminal / files on your computer. That is the kind that can actually edit video: for example Muse / Muse, ChatGPT with Codex, Grok Build, or a local agent setup. A plain chat window that cannot run programs can still plan an edit and write scripts, but it cannot render video by itself.
2. Give the AI the file **SINGLE-FILE-PLAYBOOK.md** from this package. That one file contains everything.
3. Then paste the starter prompt from **PROMPT-TO-GIVE-YOUR-AI.md**, and attach or point it at your recording.
4. The first time, ask the AI to fill in **templates/personalize-template.md** with you: your caption style, your words to avoid, how you like zooms and sound effects. That takes 5 minutes and makes every later video sound and look like you.

### If you are the AI reading this
Read **SINGLE-FILE-PLAYBOOK.md** completely before doing anything. It contains:
- The exact workflow, in order, with no steps skipped
- The hard editing rules (trimming, captions, framing, sound, export)
- The repos and skills to install, and which ones to skip, in **REPOS.md** and **SKILLS-INDEX.md**
- Templates for the brief, the edit plan, and the QA report you must deliver with every video

## What is in the package

| File | What it is |
|---|---|
| `SINGLE-FILE-PLAYBOOK.md` | Everything in one file. Give this to an AI. |
| `PROMPT-TO-GIVE-YOUR-AI.md` | Copy-paste starter prompts for a first video and for later videos |
| `REPOS.md` | Every repo in the stack, what it does, install or skip verdicts |
| `SKILLS-INDEX.md` | The agent skills that teach an AI this workflow, and where to get them |
| `agent-instructions/EDITING-AGENT.md` | A proven, literal instruction file for an editing agent, ready to hand off as-is |
| `templates/brief-template.md` | Fill this in (or just answer its questions out loud) before each video |
| `templates/edit-plan-template.md` | The plan the AI must write before it renders anything |
| `templates/qa-report-template.md` | The checklist the AI must fill in and prove, not just claim |
| `templates/personalize-template.md` | Your personal rules layer: style, banned words, caption placement, sound |

## The honest limits

- The AI needs a computer it can run code on (ffmpeg at minimum). A phone-only chat app cannot render video.
- The first video will need corrections. That is normal and it is the system working: every correction you give becomes a written rule, and the same mistake should never happen twice.
- Transcription should stay local (Whisper / faster-whisper / WhisperX on your own machine). Do not upload your raw footage or transcripts to random third-party services just to get captions.
- Editing amplifies a good thought, it does not rescue a weak one. Spend most of your effort on what you say in the first 3 seconds. The playbook says this too, in Chapter 1.

## License and sharing

Share this package freely. It is Austin's playbook, open-sourced so people who have something to say can stop being blocked by editing. Credit is appreciated, not required. The third-party repos listed keep their own licenses; check each repo before using it commercially.
