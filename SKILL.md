---
name: music-edit
description: Compose original electronic scores, loops, jingles and frame-timed cues, or edit and remix recordings. Use the local synthesiser and sequencer alongside WAV, MP3 and FLAC takes for beat-aligned cuts, pitch or tempo changes, stem separation and scoring to picture.
---

# Music Edit

Use the launcher at `scripts/music` relative to this skill. Keep project files beside the source recordings or in a dedicated project directory. Keep source audio intact. The synthesiser runs on CPU. It can supply a whole instrumental or play alongside recordings. Picture cues use elapsed frames or seconds.

## Compose or add a part

- For an original instrumental, use [the score reference](references/synth.md). Set the duration, tempo, motif and picture cues in JSON. Program the notes and percussion directly. Use a fixed seed for revisions. No model or source recording is needed.
- Start from `scripts/music synth orbital PROJECT/loop` for the 24-second Glimmer score, `scripts/music synth ident PROJECT/logo` for an eight-second sting or `scripts/music synth blue-hour PROJECT/ride` for synths under two recorded piano takes. Pick a fresh folder. These examples are starting points for edits.
- Revise a copy of the saved `recipe.json` beside it. Use `scripts/music render` for the next mix. A project-level `layers` array carries a part across several edits. `synth-cues.csv` gives trigger times relative to each synth source. Check offsets, crossfades and final frame positions separately.

## Work with recorded takes

1. Identify the source takes, what must survive the edit, and exact picture cues or target duration. Prefer a lossless source. For dialogue, mark where the music should recede. For a club mix, agree on the beat count of the intro and outro.
2. Run `scripts/music doctor` on a new setup. Run `scripts/music analyze FILE --bars` and `scripts/music inspect FILE` for each take. Treat tempo, phase and changes as clues. Verify the first downbeat, the last downbeat and the phrase around each transition. Check half and double time. A change of kick pattern can sound like a tempo change.
3. For expressive keys or drifting time, use seconds or independent grids. Keep decays, pickups and consonants. When combining takes, check key and phrasing. Test the join in a short cut before building the full edit.
4. If a vocal would repeat in a loop, find an instrumental passage or use [optional separation](references/stems.md). Listen for bleed when possible. Adding an extracted part over its original mix can double that part.

## Arrange and verify

- Read [the recipe reference](references/recipe.md) for precise units. Copy an arrangement into a new revision. For an editable piano cue, see [the 30-second ride](examples/piano/edit.json) and its [late reveal](examples/piano/late.json). Use [the ACE walkthrough](docs/piano.md) when working from generated takes. The bundled audio is sufficient to render both edits offline. The [extended](examples/system/extended.json) and [club](examples/system/club.json) examples show stem layering and timed vocal repeats.
- Render with `scripts/music render PROJECT/edit.json PROJECT/builds/v1`. Use a fresh output name. For a frame cue, divide the elapsed frame count by the actual frame rate. Set `target_seconds` and check individual marker positions in `cues.csv`.
- Inspect `report.json` for duration, loudness, true peak and `join_alerts`. A flagged onset deserves an audition. An empty list cannot establish musical continuity. Check for clipped words, ambience tails, drum flams and phase when playback is available. Say which checks you performed.
- Give the listener paths to the WAV and MP3, the timings of the key decisions and any compromises. Keep the recipe and cue sheet with the project. Use `scripts/music deliver DEST BUILD [BUILD ...]` to make a local listening folder when requested. Publishing music requires separate authorization.
