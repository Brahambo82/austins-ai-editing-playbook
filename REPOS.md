# Repos: what to install, what each one does, what to skip

Verdicts come from actually using this stack on real talking-head edits, plus a review on 2026-11-23 of an 18-repo list that circulated on X (@0xsoul, "18 GitHub repos replaced After Effects"). Do not install everything. The core stack is small on purpose.

## Tier 1: The core stack (install these)

| Repo | What it does | Why it is core |
|---|---|---|
| FFmpeg - https://github.com/FFmpeg/FFmpeg (install via your OS package manager, not by building from source) | The actual video engine: cut, join, crop, captions burn-in, overlays, loudness, export | Every edit in this playbook runs on ffmpeg. There is no edit without it. |
| ffmpeg-skill - https://github.com/imusiro/ffmpeg-skill | An agent skill that teaches an AI to drive ffmpeg properly: probe, cut, join, captions, overlays, silence removal, loudness, platform exports, QA checks, with scripts for each job | This is the difference between an AI guessing ffmpeg flags and an AI following a proven workflow. Python standard library only, no API keys. |
| video-editing-playbook - https://github.com/yash-gadodia/video-editing-playbook | Reference playbook: short-form editing rules, a viral formula, case studies, Instagram growth research | The craft layer: hooks, pacing, caption and proof-cutaway rules measured from real reels. |
| faster-whisper - https://github.com/SYSTRAN/faster-whisper (or OpenAI Whisper) | Local transcription with word-level timestamps | Word timestamps are the foundation of the whole workflow: cuts, captions, and animation timing all come from the word map. Local only, so footage and text never leave your machine. |
| Remotion + Remotion Skills - https://github.com/remotion-dev/skills (framework: https://github.com/remotion-dev/remotion) | Programmatic video in React: animated graphics, titles, diagrams, data-driven scenes, rendered to MP4 | Use when a video needs real animation beyond ffmpeg overlays. The official skills repo teaches a coding agent the current Remotion API. |

## Tier 2: Worth it when you need them

| Repo | What it does | When |
|---|---|---|
| WhisperX - https://github.com/m-bain/whisperX | Even tighter word alignment for captions, timed to the millisecond | If faster-whisper caption timing ever feels loose. Same job, finer alignment. |
| HyperFrames - https://github.com/heygen-com/hyperframes (HeyGen) | HTML/CSS/GSAP compositions rendered to MP4: embedded captions, talking-head recuts, motion graphics | A second animation engine, good for HTML-native graphics and reference-reel style matching. Heavier setup than Remotion; pick one animation engine to start, not both. |
| motion-design-skill - https://github.com/LottieFiles/motion-design-skill | Motion timing and easing like a trained animator | Animation polish: entrances, easing, and timing that do not look robotic. |
| mg-styles-15 - https://github.com/Vincentwei1021/mg-styles-15 | 15 motion-graphic styles, one prompt each | Fast way to give on-screen graphics a consistent, designed look. |
| reanimate - https://github.com/NiazMorshed2007/reanimate | Rebuild an animation you saw, frame by frame | When you have a reference animation and want your AI to recreate the move, not invent one. |
| blender-skills - https://github.com/EL4CTEO/blender-skills | Agent-usable Blender techniques | Only if you do 3D. Powerful, easy to over-invest in. |
| Manim - https://github.com/ManimCommunity/manim | Math, formulas, and diagrams as smooth animation | Explainer videos where a diagram needs to build step by step. |
| Openverse API - https://api.openverse.org/v1/ | Free, openly licensed sounds, music, and images | Sourcing B-roll and audio without licensing risk. Check each asset's license. |
| librosa - https://github.com/librosa/librosa | Audio analysis, including beat detection | Music-driven edits where cuts and motion should land on the beat. Most talking-head videos never need it. |

## Tier 3: Skip for talking-head content (cool, wrong bottleneck)

These are real tools. They solve art, doodle, particle, and post-processing problems. A beginner talking-head workflow is bottlenecked on trimming, captions, framing, B-roll, and pacing, not on particles.

- huashu-art-motion - https://github.com/alchaincyf/huashu-art-motion - paintings that move in 35 art styles
- anidoodle - https://github.com/alexgreensh/anidoodle - doodles and loops in code
- cinetic - https://github.com/Leonxlnx/cinetic - launch films from code
- motionmaxxing - https://github.com/Tejashmakwana/motionmaxxing - claims to turn AI motion into designer-level motion; unverified in this workflow
- three.quarks - https://github.com/Alchemist0823/three.quarks - particle effects
- react-postprocessing - https://github.com/pmndrs/react-postprocessing - cinematic post-processing for React Three Fiber scenes
- Tweakpane - https://github.com/cocopon/tweakpane - parameter sliders for tweaking visuals
- EffectCraft - https://github.com/storytold/effectcraft - fast compositing, built in Rust

## Install order for a brand-new setup

1. ffmpeg (and ffprobe, it ships with it)
2. Python 3
3. faster-whisper, with the `base` or `small` model to start (fast, accurate enough for English talking head on a normal computer)
4. ffmpeg-skill and video-editing-playbook as agent skills (see SKILLS-INDEX.md)
5. Only when the first plain edit works end to end: add Remotion Skills for animation

Rule from experience: get one boring, correct, captioned video out the door before installing any Tier 2 or Tier 3 tool. Tool collecting is the most common way this workflow dies.
