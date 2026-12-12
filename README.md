# Music Edit

**Keep the piano from take one. Borrow the drums from take two. Hit the mountain reveal at exactly 15 seconds.**

Music Edit is a local audio editor you can direct in plain English through Codex or OpenClaw, or run yourself from a terminal. The agent turns your brief into an editable JSON recipe. Python and FFmpeg render the mix. You get a WAV for the timeline, an MP3 for the ride home and a cue sheet for the next cut.

[**Listen to the 30-second demo**](https://raw.githubusercontent.com/LeoStehlik/music-edit/main/docs/the-last-hairpin.mp3) · [See the recipe](examples/ridge.json) · [Try it locally](#try-it-locally) · [Explore two full remixes](docs/remixes.md)

![Waveform for The last hairpin. Keys at zero seconds, filtered rhythm at ten, both takes at fifteen and the last chord at twenty-five.](docs/timeline.svg)

## The shot that started it

You spend the day riding a mountain pass. In the edit, the best shot is the one where the road suddenly opens and you can see the whole valley. The music gets there six seconds too early.

You have two takes. One has a gorgeous opening and a chorus you never want to hear again. The other has exactly the right pulse for the climb. Here's a brief you can give an agent with the skill installed.

> Use $music-edit to score this 30-second ride. Start with the keys from take A. Bring the rhythm from B in as I tip into the hairpin at 10 seconds. Hold the full arrangement back until the valley appears at 15. Drop the beat when I kill the engine at 25. Leave the last chord room to decay. Keep both takes intact and give me a WAV, a listening copy and the cue times.

The [demo](scripts/demo.py) synthesizes two short takes just for this example. At 96 BPM, four beats make a 2.5-second bar. The editor has twelve bars to tell the story.

| Picture | Time | Musical decision |
|---|---:|---|
| Ignition | 0–10 s | Four bars of keys establish the theme. |
| Last hairpin | 10–15 s | Two bars of rhythm. The filters open as the bike turns. |
| Ridge reveal | 15–25 s | The keys return over the matching four bars of bass and drums. |
| Engine off | 25–30 s | The beat drops out. One last chord rings into the cut. |

Then the picture changes. The director wants the reveal at **17.5 seconds**. Keep the shot of the corner for one more bar, take a bar out of the full arrangement and leave the ending alone. [Hear the later reveal](https://raw.githubusercontent.com/LeoStehlik/music-edit/main/docs/the-last-hairpin-late.mp3) or [make that revision yourself](docs/workflow.md#move-the-reveal) and compare the two mixes. The first cut is still there.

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

Open `demo/cut/cut.mp3`. For a video editor such as DaVinci Resolve, import `demo/cut/cut.wav` and line up its start with the first frame of the sequence. Check the first kick against the hairpin. Then listen again with the engine audio turned up.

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
scripts/music analyze demo/ride.wav --bars
scripts/music render demo/edit.json demo/second-cut
scripts/music inspect demo/second-cut/second-cut.mp3
scripts/music deliver delivery demo/second-cut
```

A render writes into a fresh directory. It contains a 48 kHz, 24-bit stereo WAV, a 320 kbps MP3, `recipe.json`, `cues.csv` and `report.json`. Delivery copies just the listening files. Keep the project together so the saved recipe can find its sources.

## Where your ears take over

Beat detection can pick half-time. A clean waveform can still hide a cut syllable. Separated drums can carry a ghost of the vocal. The report flags abrupt sample changes and measures true peak and integrated loudness. Audition transitions with headphones and check the score against the actual footage. The editor holds decoded sources and the arrangement in memory, so trim long rushes first.

[Recipe reference](references/recipe.md) · [Skill instructions](SKILL.md) · [Automated checks](.github/workflows/audio.yml) · [MIT licence](LICENSE)

Built by **Leo Stehlik · Skeptikal Techie** for the moments when the right music is already somewhere in your takes.
