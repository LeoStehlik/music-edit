---
name: music-edit
description: Edit existing recordings into a soundtrack, remix or shorter cut. Use for beat-aligned cuts, loops, stem separation, combining takes, tempo and pitch changes, and matching music to video cues. Handles local WAV and MP3 through an editable JSON arrangement.
---

# Music Edit

Use the launcher at `scripts/music` relative to this skill. Keep project files beside the source recordings or in a dedicated project directory. Keep source audio intact. This tool arranges existing music. It has no song-generation or video editor connection.

## Map the brief to the music

1. Identify the source takes, what must survive the edit, and exact picture cues or target duration. Prefer a lossless source. For dialogue, mark where the music should recede. For a club mix, agree on the beat count of the intro and outro.
2. Run `scripts/music doctor` on a new setup. Run `scripts/music analyze FILE --bars` and `scripts/music inspect FILE` for each take. Treat tempo, phase and changes as clues. Verify the first downbeat, the last downbeat and the phrase around each transition. Check half and double time. A change of kick pattern can sound like a tempo change.
3. For expressive keys or drifting time, use seconds or independent grids. Keep decays, pickups and consonants. When combining takes, check key and phrasing. Test the join in a short cut before building the full edit.
4. If a vocal would repeat in a loop, find an instrumental passage or use [optional separation](references/stems.md). Listen for bleed when possible. Adding an extracted part over its original mix can double that part.

## Arrange and verify

- Read [the recipe reference](references/recipe.md) for precise units. Copy an arrangement into a new revision. For an editable piano cue, see [the 30-second ride](examples/piano/edit.json) and its [late reveal](examples/piano/late.json). Use [the ACE walkthrough](docs/piano.md) when working from generated takes. The bundled audio is sufficient to render both edits offline. The [extended](examples/system/extended.json) and [club](examples/system/club.json) examples show stem layering and timed vocal repeats.
- Render with `scripts/music render PROJECT/edit.json PROJECT/builds/v1`. Use a fresh output name. For a frame cue, divide the elapsed frame count by the actual frame rate. Set `target_seconds` and check individual marker positions in `cues.csv`.
- Inspect `report.json` for duration, loudness, true peak and `join_alerts`. A flagged onset deserves an audition. An empty list cannot establish musical continuity. Check for clipped words, ambience tails, drum flams and phase when playback is available. Say which checks you performed.
- Give the listener paths to the WAV and MP3, the timings of the key decisions and any compromises. Keep the recipe and cue sheet with the project. Use `scripts/music deliver DEST BUILD [BUILD ...]` to make a local listening folder when requested. Publishing music requires separate authorization.
