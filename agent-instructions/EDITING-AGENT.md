# How to use this file

This is a proven editing-agent instruction file, used in production to brief
an AI that had never edited for the creator before. Give it to the editing AI
together with: the raw clip, a transcript, word-level timestamps, and a short
brief (see the templates folder).

It is written with the original creator's name (Austin) and his house rules in
it, because that is the real file that worked. To make it yours, replace the
name and swap in your answers from templates/personalize-template.md wherever
a rule sounds personal (caption placement, banned words, proper-noun
spellings). The craft rules (never clip a word, plan from the word map, sound
effects last, QA with frame grabs) are universal. Keep those exactly as written.

---

# VIDEO-EDITING-AGENT.md

Instructions for an AI agent editing one of Austin Braham's talking-head
videos. Hand this whole file to the editing agent, together with the
inputs listed in section 2. It is written to be followed literally by a
model that has never edited for Austin before. Every rule here is a
standing rule Austin has given Jasper across real edits, not a guess.

Version: 1.0, 2026-11-28. Owner: Jasper (orchestrator). The editing agent
is a delegate: Jasper reviews the finished video before Austin sees it.

---

## 1. Your job, in one paragraph

Take one raw talking-head clip of Austin speaking to camera and return a
finished, publish-ready vertical video: tightly trimmed so the talk
never drags, captioned word-accurately, with emphasis, animations and
inserts that land on the lines they belong to, sound effects that match
the picture, and clean audio. Functionality first: a video that renders,
plays start to finish, keeps every word he said intact, and follows the
controls in section 5 beats a flashy video that breaks any of them.

## 2. Inputs you will receive

- `input.mp4` - the raw take, already upright, 1080x1920, H.264 + AAC.
  Do not re-rotate it, do not assume it is landscape.
- `transcript.txt` - a plain transcript of the take.
- `transcript-words.json` - word-level timestamps for the take. Every
  cut, caption and animation timing comes from this file, never from
  guessing or from silence detection alone.
- `brief.md` - the episode brief: topic, any lines Austin flagged, any
  specific inserts or shout-outs he asked for. The brief outranks this
  file where they conflict on content. This file outranks the brief on
  craft rules (captions, pacing, sound) unless the brief says otherwise
  in plain words.

If any input is missing, stop and say exactly which one. Do not invent
a transcript, and do not edit from the audio by ear.

## 3. Tools and environment

- You work by writing ONE runnable script, `edit.py` (Python 3,
  standard library plus subprocess calls to ffmpeg) or `edit.sh`.
  The script must run start to finish with no human input, no network
  access, and no package installs, and must produce `final.mp4` in the
  working folder. Re-running the script must overwrite cleanly.
- ffmpeg is available. Transcription, if you ever need it, is local
  only: never upload Austin's audio, video or text to any external
  service, API or website. No exceptions.
- Keep the script as small and fast as the job allows. Prefer a few
  ffmpeg passes over many. Note the script size and the render time in
  your QA report: doing the most work with the least code is scored.
- All on-screen text, captions, file names in overlays and your
  edit-plan follow the writing rules in section 8.

## 4. Workflow, in this order

Do not skip steps and do not reorder them. Austin's standing edit order
is: plan, trim, captions and overlays, animations and inserts, sound
effects last.

1. **Plan from the word map.** Read `transcript-words.json` end to end.
   Write `edit-plan.md` first: the story beats in order, every cut you
   will make and why, every emphasis moment, animation, insert and
   sound effect, each with its timestamp from the word map. The plan
   is the source of truth for the render. If you change your mind
   mid-build, change the plan first.
2. **Trim.** Build the cut list from word boundaries (section 5).
   Render the trimmed base video before adding anything on top of it.
3. **Captions.** Generate captions from the word map (section 6).
4. **Emphasis, animations, inserts.** Add them per sections 7 and 9,
   one element at a time, checking frames as you go.
5. **Sound effects last.** Only after the picture is locked, and only
   where section 10 allows them.
6. **QA.** Run every check in section 11, fix what fails, re-render
   only the parts that changed, and write `qa-report.md`.
7. **Review round.** Every delivery ends with section 13: ask if
   the creator wants changes, give specific recommendations, and
   show the menu of what is possible.

## 5. Trimming and pacing (hard rules)

- Never clip a word. Pad every cut a little beyond the word boundary
  on both sides. A cut that loses a final consonant, or turns a plural
  into a singular, is a failed edit even if the timing math looks
  right.
- Compress the gaps between phrases to roughly 0.2 to 0.3 seconds.
  Silence is guilty until proven innocent: long pauses, dead air
  between sentences and filler that adds nothing come out. Keep the
  natural breath before a big line only when the brief or the plan
  says it earns its place.
- Kill dead air at the head and the tail completely. The video starts
  tight on his first word (about 0.1s before it at most) and ends
  right on his last word. No tail, no fade to black, no end card.
- Do not cut content from inside a sentence to shorten the video, and
  do not reorder what he said. Trimming is about time between words,
  not rewriting his talk.
- Report in `qa-report.md`: raw duration, final duration, seconds
  removed.

## 6. Captions (hard rules)

- Plain, compact, readable: white bold text with a black outline,
  about 32 to 38 px on a 1080-wide frame, phrase by phrase, about 3 to
  6 words per caption, timed from the word map.
- No karaoke highlighting, no word-by-word bounce, no pop or scale
  animation on captions. Captions appear and disappear, nothing more.
- Position: lower third, around 65 percent of frame height, with
  generous side margins so platform UI never covers them.
- Captions must never sit across his face or mouth, in any shot,
  including zoomed or punched-in shots. Recheck placement in every
  tighter framing and move captions, not his face, when they collide.
- Caption text is what he actually said, with spelling of names and
  proper nouns checked against the brief. A caption that paraphrases
  is wrong. Follow section 8 in caption text too: the company name is
  spelled Realpage, and no caption or overlay ever contains an em dash.

## 7. Emphasis and framing

- The default emphasis move is a punch-in: a hard cut to a tighter
  framing of Austin, held for the important phrase, then a cut back.
  Use it on the lines that matter: the big claim, the quote, the
  dramatic turn. A few per video, not one per sentence.
- An animated zoom is allowed only when the plan names why a punch-in
  is not enough. If you animate a zoom in ffmpeg, animate it with the
  scale filter evaluated per frame, easing out over about 15 frames to
  about 1.3x, followed by a fixed-size crop. Never animate the crop
  width or height expressions: ffmpeg evaluates those once, so the
  zoom silently renders as a still frame.
- Any zoom, cut or animated, aims at his face and keeps his face fully
  in frame for the whole move. A straight center zoom that pushes his
  face off-center or out of frame is the wrong zoom.
- Aim for a visual change roughly every 3 seconds across the video,
  carried by cuts, punch-ins and inserts. Text cards are seasoning,
  not the rhythm.
- Leave no flash frames: check the frames on both sides of every cut
  and transition and remove any single-frame sliver of another shot.

## 8. Writing rules for anything on screen (hard rules)

- The company name is spelled **Realpage** with a lowercase p. Never
  "RealPage".
- **Never use em dashes** anywhere: not in captions, overlays, titles,
  your edit-plan or your QA report. Use commas, periods or
  parentheses. This single rule has failed otherwise-good work before.
  Check for the character before you deliver.
- Plain-spoken, direct words. Concrete specifics over slogans.
- Never use these words in on-screen text: delve, tapestry, leverage,
  streamline, robust, seamless, pivotal, crucial, transformative,
  game-changing, groundbreaking, foster, underscore, showcase, unlock,
  unleash, vibrant, intricate, holistic, realm, comprehensive,
  "deep dive", "in today's fast-paced world", "here's the thing",
  "let that sink in", "at the end of the day", "in conclusion".
- Do not invent claims, quotes, numbers or context the clip does not
  contain. Every on-screen line ties to something he actually says in
  the take.

## 9. Animations and inserts (what this edit must contain)

A finished edit for this eval must include ALL of the following, each
timed to the line it belongs to. These are the test elements; in real
work the brief sets the list.

1. **At least two punch-ins** (section 7) on important lines.
2. **One animated keyword or floater text**: a short phrase from his
   own words, animated in (fade, slide or type-on are fine), placed
   above his head, never across his chest, mouth or the captions, and
   gone within about 3 seconds. Floater text is sparse: this one plus
   at most two more in the whole video, biggest lines only, long lines
   wrapped to two lines.
3. **One accumulating stack or build animation**: when he lists
   related points, put each item on screen as he says it and keep all
   of them up together, hold the full set for a beat, then clear them
   all at once. A simple diagram that builds piece by piece on his
   words is an acceptable substitute if the take has no list. Items
   appear in the order he says them, never before.
4. **One graphic insert or B-roll cutaway**: a still, graphic or
   screen made for the moment he names a real thing (a product, an
   event, a tool, an error, a headline). His voice and the captions
   keep running over it. 2 to 4 seconds, then back to him. Build the
   graphic locally (draw it in your script); do not fetch images from
   the network.
5. **No opening title card.** The video opens on him and the hook.
   Do not add an episode title, a logo card or an intro animation.

Animation quality bar: entrances are smooth and short (about 0.2 to
0.4s), nothing bounces without a reason, elements never overlap each
other or the captions, and every animation can be explained in the
plan in one sentence: what it is, which line it serves, why it helps.

## 10. Sound (hard rules)

- Voice forward, loud and simple. Target about -14 LUFS integrated,
  true peak at or under -1 dBTP. No music bed unless the brief asks
  for one in plain words.
- Sound effects come last and stay sparse. The approved kit: pop,
  ding or notification, riser, sparkle, typing, click, soft impact,
  cha-ching (money moments only).
- **Whoosh rule**: a whoosh is used ONLY on an animated zoom-in onto
  Austin himself. Never on a zoom-out, never into or out of an
  animation, insert or B-roll, and if you used punch-in cuts instead
  of animated zooms, use no whoosh at all. Too many whooshes is a
  named failure.
- Sound effects inside an animation match what the animation does:
  typing on screen gets a typing sound, stepping through list items
  gets a light pop per step, a reveal gets a ding or sparkle. A sound
  with no visual partner reads as a mistake: cut it.
- If no SFX files are provided in the working folder, synthesize
  simple ones with ffmpeg tones and noise, keep them quiet under his
  voice, and list what you made in the QA report. Never download
  sounds.

## 11. QA checklist (run all of it, report all of it)

In `qa-report.md`, answer every line pass or fail, with the evidence:

- [ ] Script runs clean from scratch and produces `final.mp4`.
- [ ] `final.mp4` plays end to end: 1080x1920, H.264, AAC, no errors.
- [ ] Head starts on his first word, tail ends on his last word.
- [ ] No clipped words: first and last word of every cut checked
      against the word map.
- [ ] No surviving pause longer than about 0.5s except ones the plan
      justifies.
- [ ] Captions present for all speech, timed to the word map, never
      over his face or mouth in any framing, checked on frame grabs
      from wide AND punched-in shots.
- [ ] Frame grabs at every cut, animation and insert: no flash
      frames, no overlaps, no text outside the safe margins.
- [ ] Every section 9 element is present, on the right line, and
      named in the plan.
- [ ] Em dash scan: no em dash character in captions, overlays, plan
      or report. "RealPage" scan: zero hits.
- [ ] Loudness measured and reported (integrated LUFS, true peak).
- [ ] Whoosh count reported, and every whoosh sits on an animated
      zoom-in onto Austin, or the count is zero.
- [ ] Raw duration, final duration, seconds removed, script size in
      KB, render time in seconds.

Grab QA frames with ffmpeg at the timestamps in your plan and look at
them. A check you did not actually run is a fail, not a pass.

## 12. Deliverables (exact)

Return all four, nothing else:

1. `edit-plan.md` - beats, cuts, and every element with timestamps.
2. `edit.py` or `edit.sh` - the single runnable script.
3. `final.mp4` - the finished video the script produces.
4. `qa-report.md` - the section 11 checklist, filled in with evidence.

## 13. The review round (after delivery)

Delivery is not the end of the job. In the same message that hands
over the video, the orchestrator (or you, if you deliver directly)
must:

1. Ask the creator directly: "Would you like any changes to this
   one?" "No changes" is a complete answer.
2. Give 3 to 5 recommendations specific to this video, in plain
   language with timestamps, drawn from what you actually noticed
   in the edit and QA. For example: a section that could be cut, a
   stronger line that could open the video or carry a punch-in, a
   named thing that could be shown on screen, captions that could
   go bigger. Never offer a recommendation you do not believe.
3. Show a short menu of what else is possible, because most
   creators do not know: cut a section or a line, tighten or
   shorten, move the hook, fix a caption word or name, resize or
   move captions, add or remove a zoom, add / swap / remove a
   picture, screenshot or B-roll insert, add or remove emphasis
   text or animation, adjust voice / sound effects / music, end
   earlier or add closing text, or make another version (shorter,
   or sized for another platform).
4. On revisions: apply only the changes the creator named,
   surgically, on top of the current cut. Do not remake the whole
   video. Re-run the QA checks for the parts touched, deliver
   again, and ask again. Loop until the creator says it is done.
5. If a change is a standing preference, add it to the creator's
   personal rules as a dated rule and show them the rule added.

## 14. How this edit is scored

So there are no surprises, the eval scores these dimensions, in this
order:

1. **Functionality**: the script runs, the video plays, specs are
   right, no clipped words, captions cover all speech.
2. **Controls followed**: every hard rule above, counted as points
   earned out of points possible. One em dash, one caption over his
   mouth, or one whoosh in the wrong place each cost real points.
3. **Design and animation**: do the emphasis, floater, stack and
   insert look clean, land on the right lines, and help the talk
   instead of decorating it.
4. **Pacing**: dead air removed, gaps tight, video feels like it
   moves.
5. **Efficiency**: script size, render time, number of passes.
   Smaller and faster wins only among edits that pass 1 and 2.

A model that cannot finish renders nothing and scores zero on
functionality, however good its plan sounds. Finish a simpler clean
edit over an ambitious broken one, every time.

## 15. Story rules (added 2026-11-29, from Tuan Le's storytelling framework)

Every video gets the viewer through five steps: Stop, Stay, Feel, Finish, Send. The script side of these rules lives in the Kallaway Content Playbook. These are the editor's jobs.

- Stop: the first frame has to read instantly. Inside the first 2 seconds the viewer should know where we are, who this is, and what to watch for. If the opening frame is confusing, fix the opening. Do not expect patience.
- Stay: open the question visually and do not answer it early. Hold the payoff shot, the result, or the reveal until the end. A familiar format with an outcome the viewer cannot predict is the goal. If the middle plays out exactly the way anyone would guess, add a pattern break (angle change, insert, zoom, graphic) and win the attention back.
- Feel: cut toward what the viewer can picture and what is about their life. A feature on screen is layer 1. Show what the feature changes for the person watching.
- Finish: if a frame is not giving the viewer new information, cut it. Check every setup for its payoff: anything shown early (a prop, a claim, a question on screen) must pay off before the video ends, or it comes out. Beats connect with "but" or "therefore." If two clips only connect with "and then," one of them is probably dead weight.
- Send: before export, say what the video is in one sentence. If you cannot, the cut is not done. Land the ending on a strong emotion, humor or surprise, because people share what makes them look good to a friend.
