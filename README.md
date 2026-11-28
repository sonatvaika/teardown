# teardown

A Claude Code plugin that turns any machine into a 3D simulator you can take apart.

Ask how something works. Claude builds it as one offline HTML page: the machine runs in the middle, every panel around it reads the real numbers, a button opens the part doing the work, and when nobody touches it the page tours itself.

![Mellis HB-7 robotic bee simulator](docs/bee.gif)

| Telson SC-8 robotic scorpion | Pelagos OC-8 robotic octopus |
|---|---|
| ![Telson SC-8 robotic scorpion](docs/scorpion.gif) | ![Pelagos OC-8 robotic octopus](docs/octopus.gif) |

## Install

teardown is a Claude Code plugin, and this repository is also its marketplace.

### In Claude's cloud (claude.ai/code)

1. Open [claude.ai/customize/plugins](https://claude.ai/customize/plugins).
2. Choose **Add > Add marketplace** and enter `sonatvaika/teardown`. If the repository is private, connect GitHub when the dialog asks and give the Claude GitHub App access to it.
3. Add the **teardown** plugin from that marketplace.
4. Start a new session. The `teardown` skill is there; Claude runs `npm install` in the plugin the first time it needs it in each session, and uses the Chromium the cloud container already has.

You can also zip this folder and use **Add > Upload plugin** instead of step 2.

### In Claude Code on your computer

```
/plugin marketplace add sonatvaika/teardown
/plugin install teardown@teardown
```

Or from the shell: `claude plugin marketplace add sonatvaika/teardown && claude plugin install teardown@teardown`.

### As a standalone skill

```
npx skills add sonatvaika/teardown -g -a claude-code
```

### Requirements

Node.js 20 or newer. The first run does, once, in the skill folder (`skills/teardown/`):

```
npm install && npx playwright install chromium
```

For the video you also need `ffmpeg`, and for the sound Python 3. A claude.ai/code cloud session has all three.

## Use

Ask Claude Code in plain words:

> Build me a simulator of a 4-stroke motorcycle engine I can take apart.

> How does a mechanical watch keep time? Show me as a simulator.

> Make a teardown of a hydraulic excavator arm and record a 20-second video of it.

Or open one of the 3 examples first:

```
node skills/teardown/sims/build.mjs v8-live          # teardown-out/dist/v8-live.html
node skills/teardown/sims/build.mjs cessna-live
node skills/teardown/sims/build.mjs strandbeest-live
```

## What is inside

| | |
|---|---|
| `.claude-plugin/plugin.json` | The plugin manifest. |
| `.claude-plugin/marketplace.json` | Makes this repository a marketplace that lists the plugin. |
| `skills/teardown/SKILL.md` | What Claude reads: how a machine is built, the rules that make it look right, the review loop. |
| `skills/teardown/sims/kit/` | Runtime, stage, shader warm-up. |
| `skills/teardown/sims/v8-*`, `cessna-*`, `strandbeest-*` | 3 complete machines. `-shared` is the machine, `-live` the page you drive, `-film` the recorded tour. |
| `skills/teardown/sims/build.mjs` | Bundles a machine into one HTML file, three.js and fonts inlined. |
| `skills/teardown/sims/capture.mjs` | Renders the film frame by frame to a 60 fps mp4, or to review sheets of stills. |
| `skills/teardown/sfx/`, `run_sfx.py` | Procedural sound on the film's timeline, mastered to −14 LUFS. |

## Credits

Built on [whaleyxbt/claude-motion](https://github.com/whaleyxbt/claude-motion) (MIT): the runtime, frame capture, sound engine and review rules come from there. Recorded samples are CC0 from Freesound, prepared by [Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics); sources in `skills/teardown/sfx/samples/SOURCES.md`.

MIT licence.
