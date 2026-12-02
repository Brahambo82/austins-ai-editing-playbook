# QA report

The AI fills this in with evidence. A check that was not actually run is a FAIL, not a pass.
Frame grabs are taken with output-side seeking and actually looked at.

- [ ] Render script runs clean from scratch and produces the final video
- [ ] Final video plays end to end: resolution, codec, fps, duration reported here:
- [ ] Head starts on the first word, tail ends on the last word (no dead air at either end)
- [ ] No clipped words: first and last word of every cut checked against the word map AND the audio energy envelope; every junction in the rendered file dips to the noise floor (word timestamps alone do not prove a cut is clean, 2026-12-02)
- [ ] Full re-transcription of the rendered file read end to end: no truncated words, no duplicated restatements, no fragmented sentences, opening is one continuous take with no spliced fragments
- [ ] Sync table for named resources: name-said timestamp vs visual-onset timestamp for every named person, site, channel or podcast; no visual appears before its name; screenshots pixel-diffed mid-window to prove they stayed put; YouTube handles shown under profile pics and verified from the channel pages
- [ ] No surviving pause longer than about 0.5s, except ones the plan justifies:
- [ ] Captions cover all speech, timed from the word map
- [ ] Captions never sit across the face or mouth, checked on frame grabs from wide AND tight shots
- [ ] Frame grabs at every cut, animation, and insert: no flash frames, no overlaps, no text outside safe margins
- [ ] Every planned element is present, on the right line, and named in the plan
- [ ] Banned-word and spelling scan run on all on-screen text (list the words checked):
- [ ] Loudness measured and reported (integrated LUFS, true peak):
- [ ] Sound effect count reported; every whoosh (if any) sits on a zoom-in onto the speaker:
- [ ] Raw duration / final duration / seconds removed:
- [ ] Script size and render time (efficiency is reported, not hidden):
