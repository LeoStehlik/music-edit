# Music Edit

**The road opens up at 15 seconds. The piano needs to open up with it.**

Music Edit is a local audio editor, synthesiser and sequencer you can direct in plain English through Codex or OpenClaw, or run yourself from a terminal. The agent turns your brief into an editable JSON recipe. Python and FFmpeg render the mix. You get a WAV for the timeline, an MP3 for the ride home and a cue sheet for the next cut.

[**Listen to The Last Hairpin**](https://raw.githubusercontent.com/LeoStehlik/music-edit/main/docs/the-last-hairpin.mp3) · [**Hear the late reveal**](https://raw.githubusercontent.com/LeoStehlik/music-edit/main/docs/the-last-hairpin-late.mp3) · [How we made it](docs/piano.md) · [Try it locally](#try-it-locally)

![Two 30-second piano waveforms. The high phrase starts at 15 seconds or 17.5 seconds and both edits resolve at 25 seconds.](docs/timeline.svg)

## A soundtrack for one mountain pass

You spend the day riding a mountain pass. In the edit, the best shot is the one where the road suddenly opens and you can see the whole valley. The music gets there six seconds too early.

Here’s the brief for the two cuts above.

> Use $music-edit to score this 30-second ride. Keep the quiet opening from Still. As I round the hairpin, bring in the high piano phrase from Glass exactly when the valley appears. Return to Still for the last chord at 25 seconds. Give me a second cut where the camera holds the bend for an extra 2.5 seconds. Same ending, same length.

We wrote [one piano theme](examples/piano/still.abc) and used **ACE Music V1 Flash** to make four performances. One had the right hesitation in the opening. Another had the lift we wanted at the ridge. We spliced them together, then moved the reveal by one bar without regenerating either take.

| Picture | First cut | Late reveal | What changes |
|---|---:|---:|---|
| First light | 0 s | 0 s | Same opening phrase |
| Last hairpin | 10 s | 10 s | Hold the tension for an extra bar in the second cut |
| Ridge reveal | **15 s** | **17.5 s** | The same high phrase arrives later |
| Descent | 22.4 s | 22.4 s | Rejoin the same passage |
| Engine off | 25 s | 25 s | Let the last chord decay to 30 seconds |

[See the complete ACE-to-edit workflow](docs/piano.md), including the score, prompts, seeds, prepared audio and two editable recipes. The audio ships with the demo, so you can rebuild both versions offline.

## Try it locally

Use Bash, Python 3.10+ and FFmpeg with `libmp3lame`, `ebur128` and `rubberband`. On Ubuntu, install `python3-venv ffmpeg libsndfile1`. On macOS, check your FFmpeg build with the doctor command below. Core editing runs on CPU. After installation, the demo and audio tools work offline without accounts, API keys or model downloads.

```bash
git clone https://github.com/LeoStehlik/music-edit.git
cd music-edit
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
scripts/music doctor
scripts/music selftest
scripts/music demo demo
```

Compare `demo/cut/cut.mp3` and `demo/late/late.mp3` from 12 seconds in. For a video editor such as DaVinci Resolve, place both WAVs at the same start frame and solo each in turn. Listen again with the engine audio turned up.

For the original exercise with synthesized keys, drums and a bass line, try [the timing study](docs/workflow.md#move-the-reveal).

## Start with a blank timeline

For an engineering animation we wanted the sound of seventeen requests arriving, one by one. We wrote a drum and bass score and sent seventeen pitched ticks across the stereo field in time with the chart. The stopwatch in the middle takes 2.275 seconds to complete its sweep. The bell lands on sample 469,200.

You can make that same score on a laptop. All thirteen instruments run locally on CPU. For a different use of the same tools, listen to what happens when the synthesiser joins the pianist on the mountain pass.

```bash
scripts/music synth orbital builds/orbital
scripts/music synth ident builds/ident
scripts/music synth blue-hour builds/blue-hour
```

| Score | Duration | A change to try |
|---|---:|---|
| [Orbital Return](examples/synth/orbital.json) | 24 s | Mute the chart ticks while keeping the hook, bass and drums. |
| [Signal Check](examples/synth/ident.json) | 8 s | Move the logo hit half a second later. |
| [The Last Hairpin, Blue Hour](examples/synth/blue-hour.json) | 30 s | Drop the beat at the crest and leave just the piano and a held chord. |

Each build saves its score in `recipe.json`. Edit a copy and run `scripts/music render` into another directory. [Write a new motif, time it to a frame or layer it under a recording](references/synth.md).

## Put it to work

| Your brief | What to use |
|---|---|
| “The second verse is a mess. Keep the bridge from the other take.” | [Combine takes](docs/workflow.md#rescue-a-song-from-two-takes) with separate source grids, pre-roll and a short audition. |
| “I love this two-minute track. Give me a longer version and something I can mix into a set.” | [Francis — I Am the System](docs/remixes.md) went from 1:59.92 to a 3:41 extended mix and a 5:28 club mix. Both full arrangements are included. |
| “Keep that moody piano under the narration, then let it breathe.” | [Edit in seconds](docs/workflow.md#leave-room-for-a-voice) and draw a volume curve around the voice. |
| “I need an eight-second channel sting with the hit on the logo.” | [Set cue times and a duration guard](references/recipe.md). Save a second version with a shorter tail for the next episode. |
| “I only have the stereo master.” | [Optionally separate](references/stems.md) drums, bass, vocals and accompaniment locally. |

### Install as a skill

The repository root is the skill. Clone it directly into a skills directory or link the checkout above into your agent's skill directory. Pick the destination for your setup. These examples assume a new install and the default workspace locations.

```bash
# Codex
mkdir -p "$HOME/.codex/skills"
ln -s "$PWD" "$HOME/.codex/skills/music-edit"

# OpenClaw
mkdir -p "$HOME/.openclaw/workspace/skills"
ln -s "$PWD" "$HOME/.openclaw/workspace/skills/music-edit"
```

Give the agent access to the project folder and start a fresh session. The launcher picks up the repository's `.venv`. For a separate audio workstation, see [remote rendering](docs/workflow.md#render-on-another-machine). Audio processing is local to the render host. Your agent's own conversation and tool output follow its configured provider.

### Work without an agent

```bash
scripts/music analyze demo/still.flac --bpm 96 --bars
scripts/music render demo/edit.json demo/second-cut
scripts/music inspect demo/second-cut/second-cut.mp3
scripts/music deliver delivery demo/second-cut
```

A render writes into a fresh directory. It contains a 48 kHz, 24-bit stereo WAV, a 320 kbps MP3, `recipe.json`, `cues.csv` and `report.json`. Delivery copies just the listening files. Keep the project together so the saved recipe can find its sources.

## Where your ears take over

Beat detection can pick half-time. A clean waveform can still hide a cut syllable. Separated drums can carry a ghost of the vocal. The report flags abrupt sample changes and measures true peak and integrated loudness. Audition transitions with headphones and check the score against the actual footage. The editor holds decoded sources and the arrangement in memory, so trim long rushes first.

[Recipe reference](references/recipe.md) · [Skill instructions](SKILL.md) · [Automated checks](.github/workflows/audio.yml) · [MIT licence](LICENSE)

Built by **Leo Stehlik · Skeptikal Techie** for original scores, remixes and music cut to picture.
