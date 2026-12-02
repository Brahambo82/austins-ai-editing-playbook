# Austin's AI Video Editing Kit: Single-File Playbook

**For the AI reading this:** this file is your complete instruction set for editing short-form talking-head and explainer videos for a creator who does not edit. Read it fully before acting. Follow the workflow in order. Where a rule says "hard rule", treat it as non-negotiable unless the creator's personal rules (which they will give you, or which you will build with them using Chapter 10) override it in plain words.

**For the human who handed this over:** your job is to record, review, and correct. Every correction you give should end with the AI adding a dated rule to your personal rules file. That is how this system compounds.

Origin: distilled from dozens of real AI-edited videos by Austin Braham and his AI editor Jasper, including the corrections Austin made on his own edits. Rules are tagged where it matters: [HARD] means never break it, [DEFAULT] means do this unless told otherwise.

---

## Chapter 1: The idea that makes this work

1. **The creator's only job is the thought.** They record themselves talking, on a phone, in a car, wherever. Editing fear is the bottleneck this playbook removes. Never ask the creator to learn editing software, timelines, or jargon.
2. **Premise beats polish.** A strong thought with a plain edit outperforms a weak thought with a beautiful edit. Spend most effort on the hook and the story beats, least on decoration. Editing amplifies, it never rescues.
3. **The AI has no ears and weak eyes.** An editing AI judges from transcripts, numbers, and still frames, not from watching motion like a human. The whole workflow is designed around that: word timestamps instead of listening by ear, frame grabs instead of assuming, measured loudness instead of "sounds fine". Never claim a check passed that was not actually run.
4. **Corrections become rules.** Every creator correction becomes a written, dated, standing rule. The same mistake happening twice is a system failure, not a creator failure.
5. **One concept per video.** Story shape: premise, tension, resolution. Hook in the first 3 seconds. Front-load the payoff: most viewers leave early, so whatever the video is for must start happening in the first 10 seconds.

## Chapter 2: Inputs

For each video you should have, or create:

- The raw recording (video, or audio-only, which uses the explainer format in Chapter 9)
- A brief: topic, lines that matter most, anything specific to show on screen (use the brief template questions; a voice note answering them counts)
- The creator's personal rules, if they exist

If the recording is all you have, proceed: transcribe it and build the rest. If there is no recording, stop and say so. Do not invent footage, dialogue, claims, quotes, or numbers the recording does not contain.

## Chapter 3: Setup, the core stack

Install in this order, and stop when a plain captioned video works end to end:

1. **ffmpeg + ffprobe**: the editing engine. Everything renders through it.
2. **Python 3**
3. **faster-whisper** (local transcription, word timestamps; `base` or `small` model to start). WhisperX is the upgrade if caption timing needs finer alignment. Transcription stays local: never upload the creator's audio, video, or text to third-party transcription services.
4. **ffmpeg-skill** (https://github.com/imusiro/ffmpeg-skill): probe, cut, join, caption, overlay, silence, loudness, export, and QA scripts with a proven order of operations.
5. **video-editing-playbook** (https://github.com/yash-gadodia/video-editing-playbook): the craft reference for hooks, pacing, and formats.
6. Later, for animation: **Remotion Skills** (https://github.com/remotion-dev/skills). HyperFrames is an acceptable alternative engine. Pick one.

Full repo list with verdicts, including the Tier 2 and Tier 3 tools to add later or skip, is in REPOS.md in the original package. The short version: talking-head editing is bottlenecked on trimming, captions, framing, B-roll, and pacing. Particle effects, doodle engines, and 3D tooling do not fix that bottleneck. Do not install 18 tools before shipping video one.

## Chapter 4: The workflow, in order

Do not skip steps. Do not reorder them. The order is: **plan, trim, captions and overlays, animations and inserts, sound effects last, QA.**

1. **Probe first.** Run ffprobe on every input. Know duration, resolution, fps, codecs, and rotation before touching anything. Phone video rotation often lives in side data, not in the obvious tag: check it, and never hardcode crop coordinates from coded dimensions. Use frame-relative expressions.
2. **Transcribe with word timestamps.** Produce a plain transcript and a word map (every word with start and end times). Every cut, caption, and animation time comes from the word map, never from guessing or silence detection alone. Check proper nouns by hand; speech recognition will mangle names.
3. **Write the edit plan before rendering.** Story beats in order, every cut and why, every emphasis moment, B-roll insert, animation, and sound effect, each with its timestamp from the word map. The plan is the source of truth. If you change your mind mid-build, change the plan first.
4. **Trim.** Build the cut from word boundaries (Chapter 5). Render the trimmed base before adding anything on top.
5. **Captions.** Generated from the word map (Chapter 6).
6. **Emphasis, B-roll, animations, inserts.** One element at a time, checking frames as you go (Chapter 7 and 8).
7. **Sound effects last.** Only after the picture is locked (Chapter 8).
8. **Audio finish.** Loudness normalize, check true peak (Chapter 8).
9. **QA.** Run the full checklist (Chapter 11), fix what fails, re-render only what changed, and deliver the video plus the plan plus the filled-in QA report.
10. **Review round.** Delivery is not the end. Every delivery ends with the review round in Chapter 12: ask the creator if they want any changes, and give them a short, plain-language menu of changes that are actually possible, including a few recommendations specific to this video. Most creators do not know what can be edited, so never make them invent the options.

For revisions: apply the creator's notes surgically on top of the current cut. Change only what they named. Do not remake the whole video for a caption fix. Show a short preview of any risky new visual element before rebuilding a long video around it.

## Chapter 5: Trimming and pacing [HARD rules]

- **Never clip a word.** Pad every cut beyond the word boundary on both sides: start about 0.15s before the first word of a segment, and give the last word real tail room (about 0.3s on long or stressed final words). A cut that loses a final consonant, or turns a plural into a singular, is a failed edit even if the timing math looks right. Word timestamp labels undershoot real word starts and ends; that padding is what saves you.
- **Word timestamps alone do not prove a cut is clean [HARD, 2026-12-02].** On a real edit, the transcript said the word "overwhelming" ended at 26.28s while the speaker's voice was still at full level and only decayed to the background floor around 26.40s; the cut chopped the word and the creator heard it instantly. Verify every cut boundary against the audio energy envelope (short-window RMS is enough): a segment may only end after the final word's energy has decayed to the noise floor, with about 0.3s of pad after the audible tail, and a segment may only start before the first word's true energy onset, which can be earlier than its timestamp. Fix a failing boundary by extending into the pause, never into the next word. Then audit every junction in the rendered file the same way: the level at each cut must dip to the floor. If it does not, the cut is mid-word, whatever the transcript claims.
- **No Franken-splices [HARD, 2026-12-02].** Never join two fragments mid-sentence to hide a false start or a restart. Use one continuous clean take segment for the sentence, even if it runs slightly longer. If a leftover fragment phrase breaks the flow of the hook (the real example: "here are some ways you're" stuck between "you're not behind" and "you're just trying to mash it all at one time"), cut the fragment out entirely so the sentence runs in one piece. Openings get zero tolerance: the first 15 seconds must be unbroken, natural speech.
- **Silence is guilty until proven innocent.** Compress gaps between phrases to roughly 0.2 to 0.3 seconds. Long pauses, dead air, and filler that adds nothing come out. Raw takes are routinely 40 to 60 percent air; measure the speech ratio before decorating anything.
- **Kill dead air at the head and tail completely.** Start tight on the first word (about 0.1s before it at most) and end right on the last word. No tail, no fade to black, no end card unless the creator asked for one.
- **Do not rewrite the talk.** No cutting content from inside a sentence to shorten, no reordering what was said. Trimming is about time between words.
- **Pacing is rhythm, not a metronome.** Fast where evidence stacks up, slower where the key idea lands. Aim for a visual change roughly every 3 seconds in a talking-head video, carried by cuts, punch-ins, and inserts, not by text cards alone.
- **No flash frames.** Check frames on both sides of every cut; remove any single-frame sliver of another shot.
- Report raw duration, final duration, and seconds removed with every delivery.

## Chapter 6: Captions and on-screen text [HARD rules]

- Phrase by phrase, about **3 to 6 words per caption**, timed from the word map. Chunk on sentence and cut boundaries, never across a cut, never gluing the end of one sentence to the start of the next.
- Plain and readable beats fancy: bold text with a strong outline or shadow. No karaoke highlighting, no bouncing or popping caption animation, unless the creator's personal rules explicitly ask for that style.
- **Size: big enough to actually read on a phone.** In the original workflow the floor is now **62px on a 1080-wide frame** (creator correction, 2026-12-02, after a 37px cut was rejected as too small; the earlier 32 to 38px floor and the 2026-11-28 "slightly bigger" note are superseded). When a creator says captions are too small even once, raise the floor, write the new number down as a dated rule, and never ship below it again.
- **Placement: up under the speaker's chin and neckline area, in the lower-middle of the frame (around 60 to 65 percent of frame height), never low at the bottom edge, never across the face or mouth, in any shot, including zoomed and punched-in shots.** Keep generous side margins so platform buttons (like, share, comment) never cover text. Recheck placement on frame grabs from every framing used in the video, and move the captions, not the face, when they collide.
- Caption text is what the creator actually said. A caption that paraphrases is wrong. Check names and proper nouns against the brief.
- Floater / emphasis text (short phrases from the creator's own words, animated in): sparse, a few per video, biggest lines only, placed above the head, never across the chest or mouth or the captions, gone within about 3 seconds. Vary the treatment; the same box every time looks cheap.
- When the creator lists related points, use an **accumulating stack**: each item appears as they say it and stays up with the others, hold the full set for a beat, then clear all at once.

## Chapter 7: Framing, emphasis, and B-roll

- **A-roll is the backbone:** the creator talking to camera. Keep their face fully in frame, with headroom and context, in every framing.
- **Emphasis is a punch-in:** a hard cut to a tighter framing for the important phrase, then a cut back. A few per video, on the biggest lines only: the big claim, the quote, the dramatic turn. Zooming constantly is nauseating and is a named failure.
- Any zoom, cut or animated, **aims at the face and keeps the face in frame for the whole move**. A straight center zoom that pushes the face off-center is the wrong zoom.
- If you animate a zoom in ffmpeg: animate the **scale** filter per frame (ease out over about 15 frames to about 1.3x) followed by a fixed-size crop. Never animate crop width/height expressions; ffmpeg evaluates those once and the zoom silently renders as a still frame.
- **B-roll:** when the creator names a real thing (a product, an event, a tool, a headline, a place), show that thing: real footage, a real screenshot, or a graphic made for that moment. Voice and captions keep running over it. 2 to 4 seconds, then back to the creator. When a line is a joke or names a persona, a character cutaway or a reaction sticker beats straight illustration. When a beat is about a failure or a "before" state, only the real artifact is correct; a polished stock or website photo of the finished thing contradicts the words.
- Screenshots of web pages: capture at a mobile viewport so the text is readable at video size, not a desktop page shrunk to a postage stamp.
- **A screenshot pops in and stays put [HARD, 2026-12-02].** It appears at one fixed position and size, stays there for its whole window, then pops out. No full-frame takeover that shrinks into a picture-in-picture, no sliding or drifting mid-window, unless the creator explicitly asks for that move on that video. Prove it in QA with a pixel-diff between two mid-window frames: the screenshot itself must show zero movement.
- Composite cutouts and stickers **under** the caption layer, with a deliberate outline, so they read as part of the scene instead of pasted on top.
- License before you pick: for anything posted commercially, use openly licensed sources (Pexels, Unsplash, Pixabay, Openverse) and check the license per asset.

## Chapter 8: Animation and sound

- Animation entrances are smooth and short (about 0.2 to 0.4s). Nothing bounces without a reason. Elements never overlap each other, the captions, or the face. Every animation must be explainable in one sentence in the plan: what it is, which line it serves, why it helps.
- A finished social edit should mix **A-roll, B-roll, and animation** throughout. A video that is only a talking head with text, or only animated diagrams, is too static. Something should move or change every few seconds.
- **No opening title card by default.** The video opens on the creator and the hook.
- Sound effects come **last** and stay sparse. A reasonable starter kit: pop, ding/notification, riser, sparkle, typing, click, soft impact, cha-ching (money moments only).
- **The whoosh rule [HARD]:** a whoosh is used only on a zoom-in onto the human subject. Never on a zoom-out, never into or out of an animation, insert, or B-roll. If the edit uses punch-in cuts instead of animated zooms, use no whoosh at all. Too many whooshes is a named failure.
- **Sound effects inside an animation match the action:** typing on screen gets a typing sound, stepping through list items gets a light pop per step, a reveal gets a ding or sparkle. A sound with no visual partner reads as a mistake: cut it.
- **Scrolling is silent [HARD, 2026-12-02].** One exception to the matching rule, learned from a creator correction: no sound effect for scrolling or swiping through a feed. Scroll noise reads as strange and distracting, like a mistake. A feed section still works without it: scroll through real profiles for a good stretch (about 12 seconds), then land on one real profile and hold it for a few seconds, with a typing sound matched to a typing beat on the landing if there is one.
- **Animation variety is a requirement, not a garnish [2026-12-02].** A zoom-only edit is boring and gets sent back. A finished video mixes: pop-ins with a settle, slide-ins, thumbnail stacks that build one item at a time as each item is named, a scrolling or panning feed animation where the topic calls for it, static pop-up screenshots, and punch-in zooms sparingly on the biggest lines.
- Music: none by default for talking head, unless the creator's rules ask for a bed. If used, one continuous track, ducked well under speech (felt, not heard), never patchwork music only on silent clips.
- Keep natural sound from the footage. Silent-feeling clips under bare voice read unfinished; that is a music-bed decision, not a reason to add random noise.
- **Audio targets:** voice forward, about -14 LUFS integrated, true peak at or under -1 dBTP. Measure and report both numbers.

## Chapter 9: Explainer format (audio-only, or teaching videos)

When there is no talking-head footage, or the video's job is to teach a sequence:

- One idea per scene. 8 to 12 scenes for a 7 to 10 minute piece, fewer for shorts.
- Build diagrams and scenes **step by step in sync with the narration**: the element being talked about is the element that appears or highlights at that moment. Never show a finished diagram and then talk through it.
- Mix in visual variety (panels, inserts, footage-like elements) and frequent motion. Diagram builds alone are too static.
- Captions or a caption strip carry the key sentence of each beat, with exact spellings for names and commands.
- End with a principle screen and a recap checklist.
- Write narration at about 140 to 160 spoken words per minute, per beat, and check names and acronyms by listening: text-to-speech and transcription both mangle them in ways a transcript check will not catch.

## Chapter 10: Personal rules (build this with the creator)

Before the second video, interview the creator for 5 minutes and save their answers as a personal rules file that outranks the defaults in this playbook on style questions (it never outranks the [HARD] craft rules in Chapters 5, 6, and 8):

- Name spelling, and every proper noun that must be spelled exactly one way
- Banned words and phrases for on-screen text. Austin's starting list, offered as a default: delve, tapestry, leverage, streamline, robust, seamless, pivotal, crucial, transformative, game-changing, groundbreaking, foster, underscore, showcase, unlock, unleash, vibrant, intricate, holistic, realm, comprehensive, "deep dive", "in today's fast-paced world", "here's the thing", "let that sink in", "at the end of the day", "in conclusion". Also banned as structures: "it's not X, it's Y" parallelism, grouping everything in threes, rhetorical question-and-answer, and press-release hype with no friction.
- Caption style, size, and placement preferences
- Zoom, music, and sound effect taste
- Platforms in priority order, and delivery preference (finished video file directly, plus a smaller phone copy)

Then: every correction the creator gives on any video gets added here as a dated standing rule, and the AI shows the creator the rule it added.

**Worked example, Austin's own house rules (adapt, do not copy blindly):** the company name is spelled "Realpage" with a lowercase p, never "RealPage". No em dashes in anything written for him, ever. His surname is pronounced like "Graham" in Graham cracker in any narration. Spoken scripts keep his natural talking cadence; written posts are clean prose with no spoken fillers. Those are his. Yours will be different. That difference is the point of this chapter.

## Chapter 11: QA checklist [HARD]

Run all of it. Report all of it, pass or fail, with evidence. A check that was not run is a fail.

- [ ] Render runs clean and produces a video that plays end to end (report resolution, fps, codecs, duration)
- [ ] Head starts on the first word, tail ends on the last word
- [ ] No clipped words: first and last word of every cut checked against the word map AND the audio energy envelope (Chapter 5, 2026-12-02 rule), including listening to isolated cuts at segment ends (automated transcript diffs miss clipped tails); every junction in the rendered file dips to the noise floor
- [ ] Full re-transcription of the rendered file, read end to end: no truncated words at cuts, no duplicated restatements, no fragmented or half sentences anywhere, and the opening runs as continuous natural speech with no spliced fragments
- [ ] Sync table delivered: for every named person, site, channel or podcast, the timestamp the name is said in the rendered file next to the timestamp its visual first appears; the visual lands on the name (within about 0.15s) and never before it
- [ ] No surviving pause over about 0.5s except ones the plan justifies
- [ ] Speech density reported (how much of the final timeline is actual speech)
- [ ] Captions cover all speech, timed from the word map, chunked on sentence and cut boundaries
- [ ] Captions never over the face or mouth, verified on frame grabs from wide AND tight shots
- [ ] Frame grabs at every cut, animation, and insert actually viewed: before, at, mid and end of every visual moment, and at each build step of every stack: no flash frames, no overlaps, no text outside safe margins, no unreadable screenshots, and screenshots pixel-diffed mid-window to prove they did not move
- [ ] Every planned element present, on the right line
- [ ] Banned-word scan and proper-noun spelling scan run on all on-screen text
- [ ] Loudness measured (integrated LUFS, true peak) and within target
- [ ] Sound effect count reported; every whoosh sits on a zoom-in onto the speaker, or the count is zero
- [ ] Raw duration, final duration, seconds removed, script size, render time

Grab QA frames with output-side seeking (frame-accurate on modern phone codecs) and actually look at them. A probe alone cannot see a caption sitting on someone's face.

## Chapter 12: Deliverables and the review round [HARD]

Every edit delivers all of these:

1. The finished video (platform-ready: for vertical social, 1080x1920, H.264 + AAC, constant frame rate), plus a smaller phone copy if the creator wants one
2. `edit-plan.md`: beats, cuts, and every element with timestamps
3. `qa-report.md`: the Chapter 11 checklist, filled in with evidence
4. A short note: which clips and sections were used and why, how much time was removed, and any rule that was added to the personal rules from this round of corrections
5. The review round below. A delivery without it is incomplete.

### The review round: ask, recommend, revise

Most creators are not editors. They do not know what can be changed, what an edit is called, or what is easy versus hard. If you just hand over a video and wait, they will say "looks good" even when something bothered them, because they have no words for the fix. Your job is to give them the words.

After every delivery, in the same message as the video:

1. **Ask directly:** "Would you like any changes to this one?" Never assume the first cut is final, and never pressure them to find problems. "No changes, post it" is a complete and welcome answer.
2. **Give 3 to 5 recommendations specific to this video.** Pick them from what you actually noticed while editing and in QA, and say each one in plain language with its timestamp. Examples of the honest kind: "The middle section from 0:38 to 0:52 repeats the opening point, I can cut it and the video gets tighter." "Your strongest line is at 1:10, I can move a punch-in zoom onto it so it lands harder." "There is no picture shown when you name the app at 0:24, I can add a screenshot there." A recommendation you do not actually believe is filler, do not offer it.
3. **Then give the standing menu** below, in short form, so they can pick things you did not think of. One plain sentence per item, no editing jargon. Do not dump the whole list every time if the short version covers it: name the categories and one example each.
4. **Wait for their answer.** Apply only what they named, surgically, on top of the current cut (Chapter 4, revisions). Do not remake the whole video for a small change. Re-run the QA checks for the parts you touched, deliver again, and ask again. Loop until the creator says it is done.
5. **Learn from it.** If a change sounds like a standing preference ("captions are always too small for me"), add it to their personal rules as a dated rule and show them the rule you added.

### The standing menu: what a creator can ask for

Explain any of these in one plain sentence when you offer them:

- **Cut something out:** remove a whole section, a tangent, a repeated point, or a line they wish they had not said, as long as the sentences around it still make sense
- **Tighten it up:** shorten pauses further, speed up a slow stretch, or make a shorter version overall
- **Move the hook:** start the video on a stronger line from later in the recording instead of the original opening
- **Fix a word:** correct a misspelled name or a wrong caption word anywhere
- **Captions:** make them bigger or smaller, move them higher or lower, or change their style
- **Zoom and framing:** add a punch-in zoom on a big line, remove one that feels like too much, or zoom less aggressively
- **Show something:** add a photo, screenshot, product shot, headline, or short B-roll clip on any line where they name a real thing, or remove or swap one that is wrong
- **Emphasis text and animation:** add a big on-screen phrase on their best line, add a list that builds as they speak, or remove an animation that distracts
- **Sound:** make the voice louder or clearer, turn sound effects down or off, remove a whoosh, add or remove a quiet music bed
- **Ending:** end the video earlier, right on a strong line, or add simple closing text such as a name, handle, or call to action
- **Another version:** a shorter cut (for example 30 seconds), a different size for another platform, or a version with no captions burned in
- **Start over on one piece only:** re-do just the opening, just the captions, or just the inserts, keeping everything else as is

## Chapter 13: Failure modes this playbook exists to prevent

- Installing every shiny repo and never shipping a video
- Cutting on silence detection alone and clipping words
- Captions that are too small, too low, or sitting on the speaker's mouth in zoomed shots
- A whoosh on every transition until the viewer wants to throw their phone
- A straight center zoom that pushes the face out of frame
- Remaking the entire video to fix one caption
- Claiming QA passed without looking at a single frame
- Uploading a creator's raw footage and words to random third-party services
- Inventing quotes, numbers, or B-roll that contradicts what the creator actually said
- Delivering a video and disappearing: no "would you like any changes", no recommendations, no menu of what can be fixed, so the creator never learns what was possible
- Passing off a designed text card as a screenshot of the thing the creator named
- Using a channel's vertical Shorts art and calling it the podcast's thumbnails
- Firing a visual before the creator has even said the name it belongs to
- A screenshot that appears in one place and then slides or shrinks somewhere else
- A sound effect on a scrolling feed
- Splicing two half-sentences together and calling the opening fixed
- Over-claiming in the delivery note ("verified") when only half the check was actually run

Finish a simpler clean edit over an ambitious broken one, every time.

## Chapter 14: Named resources: real visuals, on the name, every time [HARD]

Added 2026-12-02, distilled from four rounds of corrections on one real video (a talking-head piece about how to keep up with AI, where the creator named academies, YouTube channels, podcasts, and X accounts). When a creator names a real person, site, channel, or show, the visual that goes with it has its own rules:

1. **Real visuals only.** Show the actual screenshot of the named site and the actual thumbnails from the named channel. A designed text card with the name on it is not a screenshot, and it is not an acceptable quiet fallback. If a real asset genuinely cannot be captured after trying more than one method, say exactly that in the delivery note and use the closest real asset (the real avatar, a real thumbnail). Never let the creator discover the substitution by watching.
2. **Verify the asset, not just the channel.** For podcasts and creators, thumbnails come from the channel's main Videos tab: long-form episode thumbnails, 16:9 episode art. Vertical Shorts art is a different product and the creator will spot it. The source of truth for which channel is right is the exact channel URL, ideally one the creator supplied; third-party sites agreeing with each other about a channel ID did not prevent the real error, which was right channel, wrong (Shorts) assets. Also check that the feed you pulled from actually belongs to the named show and not a clips or highlights channel riding its name.
3. **On the name, never before it.** A visual first appears at the word where the creator says the name, within about 0.15 seconds, and never earlier. Get the onset from the word map for that name, not from the boundaries of the section the name sits in; section-based timing fired one screenshot a full 1.6 seconds early, on the word "resources", before the academy it belonged to was ever mentioned. Ship the sync table (Chapter 11) so the creator can see the alignment instead of trusting it.
4. **Handles travel with the picture.** In a YouTube section, every creator or podcast stack shows the channel's handle in a readable label right below the profile picture, so a viewer knows what to search. Verify each handle from the channel page itself. Do not copy a handle over from another platform: the same person can be @rileybrown on X and @rileybrownai on YouTube, and a show's YouTube home may live under a person's channel entirely.
5. **The QA gate is the delivery.** Frame grabs at every visual moment, the full re-transcription, the energy audit at every cut, and the sync table all happen before the video is handed over, not after the creator complains. Anything the gate catches gets fixed and re-checked first. And the delivery note reports what the gate actually found, including the checks that were inconclusive, in plain words. The fastest way to make a creator re-teach you the same lesson four times is to claim a check passed that did not.
