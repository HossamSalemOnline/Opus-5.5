# 20 repos + the full Claude Opus 5.6 3D motion studio setup

<p align="center"><img src="../docs/media/e005-cover.jpg" width="860" alt="Article cover: Claude Opus 5.6, How to Build a 3D Motion Studio"></p>

- **Author:** m4lka ([@m4lkxx](https://x.com/m4lkxx))
- **Post:** Tue 22 Dec 2026, 12:15 UTC · https://x.com/m4lkxx/status/2135348516251750696
- **Article it points to:** "Claude Opus 5.6: How to Build a 3D Motion Studio (Full Setup)", X Article published Tue 22 Dec 2026, 10:40 UTC · https://x.com/m4lkxx/status/2135324556688511312
- **Stats at capture (23 Dec 2026):** post 117,090 views · 999 likes · 114 reposts · 7 quotes · 31 replies · 2,075 bookmarks; article 205,901 views · 217 likes · 7 reposts · 9 quotes · 19 replies · 300 bookmarks
- **Captured via:** Apify `xquik/x-tweet-scraper` (post, its video, all 20 expanded GitHub links, and the 11 posts embedded in the article), Apify `automation-lab/x-articles-scraper` (article text, links and images), TinyFish browser fetch (the article's code blocks and the order of its embedded posts, which the Apify article scrapers drop). See [SOURCES.md](../sources/SOURCES.md#e005--m4lka-opus-56-3d-motion-studio-captured-23-dec-2026).
- **Note on the text:** wording is verbatim. Some of the article's code cards came back from X with their line breaks collapsed into one line. In those cards (tables, short rule lists, the setup prompt and the 9 prompts) the line breaks have been put back at the obvious row and item boundaries; no word was added, removed or reordered. Column spacing in the tables is mine. The code cards that came back with their line breaks intact (the Blender 5.2 table, timing.json, probe.py, seam_check.py, the CLAUDE.md and the 7 agent files) are exactly as published, except that the extra ``` fence lines X showed inside some of them were dropped.

---

## The post (verbatim, links expanded)

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-studio-list.mp4"><img src="../docs/media/e005-studio-list-poster.jpg" width="420" alt="Post video, 19 s, 1080x1350 (4:5)"></a><br>
<sub>▶ Post video, 19 s, 1080x1350 (4:5) · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-studio-list.mp4">MP4</a></sub></p>

stop generating AI motion slop with Opus 5.6 until you send this list to Claude

a f*cking goldmine for turning Claude Opus 5.6 into a 3D motion studio...

1.05M+ GitHub stars across 20 open-source motion design, Three.js, Blender 5.2, physics and sound repos

no HyperFrames, no Blender MCP, no Three.js = 20% of what Opus 5.6 can actually animate

20 repos to feed Claude Code first:

\> motion design & launch films:

1\. HyperFrames → writes HTML, renders 60fps launch videos with 450+ studio blocks (111.8K ★)
https://github.com/heygen-com/hyperframes

2\. Remotion → programmatic React video engine for data-driven motion films (80.9K ★)
https://github.com/remotion-dev/remotion

3\. Anime.js → crisp CSS, SVG and timeline motion engine (76.3K ★)
https://github.com/juliangarnier/anime

4\. Motion → buttery spring physics, scroll FX and gestures (37.2K ★)
https://github.com/motiondivision/motion

5\. Motion Canvas → TypeScript code-first motion graphics with live preview (21.5K ★)
https://github.com/motion-canvas/motion-canvas

\> kinetic type, keyframes & physics:

6\. Manim → mathematical & kinetic explainer animation straight from Python (44.7K ★)
https://github.com/ManimCommunity/manim

7\. Lottie → lightweight vector motion graphics runtime across web & apps (33.3K ★)
https://github.com/airbnb/lottie-web

8\. Lenis → silky smooth scroll motion & momentum curves (18.0K ★)
https://github.com/darkroomengineering/lenis

9\. Theatre.js → visual camera & scene keyframe timeline for web 3D (13.4K ★)
https://github.com/theatre-js/theatre

10\. Rapier → fast Rust/WASM 3D rigid-body physics for real collisions & weight (6.4K ★)
https://github.com/dimforge/rapier

\> 3D worlds, shaders, Blender 5.2 & CAD:

11\. Three.js → 60fps WebGL/WebGPU 3D worlds and lighting in one browser tab (122.0K ★)
https://github.com/mrdoob/three.js

12\. Blender MCP → connects Opus 5.6 straight into Blender 5.2 scenes & render loops (40.6K ★)
https://github.com/ahujasid/mcp-for-blender

13\. React Three Fiber → build interactive 3D scenes like clean React components (34.6K ★)
https://github.com/pmndrs/react-three-fiber

14\. CadQuery → code-first Python parametric CAD exporting clean STEP/STL parts (6.4K ★)
https://github.com/CadQuery/cadquery

15\. LYGIA → reusable GLSL/WGSL shader blocks for water, fog and studio lighting (3.6K ★)
https://github.com/patriciogonzalezvivo/lygia

\> deterministic capture, sound & Claude skills:

16\. Anthropic Skills → official Anthropic agent skills pack for Claude Code (210.7K ★)
https://github.com/anthropics/skills

17\. Playwright → deterministic headless frame-by-frame capture for renderAt(t) (103.1K ★)
https://github.com/microsoft/playwright

18\. FFmpeg → studio bt709 color mastering, motion blur & audio muxing (70.1K ★)
https://github.com/FFmpeg/FFmpeg

19\. Tone.js → procedural UI clicks, impacts & soundtracks synced in code (15.1K ★)
https://github.com/Tonejs/Tone.js

20\. MMAudio → watches silent video frames and generates synced foley & SFX (2.4K ★)
https://github.com/hkchengrex/MMAudio

start with 3, not 20: HyperFrames, Blender MCP, Three.js

paste this post into Claude Code and let it wire what your scene actually needs

then read the full Opus 5.6 3D motion studio guide below ↓

### Quick-reference table

| # | Repo | What it does (author's line) | Group | Stars (22 Dec) | Link |
|---|---|---|---|---|---|
| 1 | HyperFrames | writes HTML, renders 60fps launch videos with 450+ studio blocks | Motion design & launch films | 111.8K | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) |
| 2 | Remotion | programmatic React video engine for data-driven motion films | Motion design & launch films | 80.9K | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) |
| 3 | Anime.js | crisp CSS, SVG and timeline motion engine | Motion design & launch films | 76.3K | [juliangarnier/anime](https://github.com/juliangarnier/anime) |
| 4 | Motion | buttery spring physics, scroll FX and gestures | Motion design & launch films | 37.2K | [motiondivision/motion](https://github.com/motiondivision/motion) |
| 5 | Motion Canvas | TypeScript code-first motion graphics with live preview | Motion design & launch films | 21.5K | [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas) |
| 6 | Manim | mathematical & kinetic explainer animation straight from Python | Kinetic type, keyframes & physics | 44.7K | [ManimCommunity/manim](https://github.com/ManimCommunity/manim) |
| 7 | Lottie | lightweight vector motion graphics runtime across web & apps | Kinetic type, keyframes & physics | 33.3K | [airbnb/lottie-web](https://github.com/airbnb/lottie-web) |
| 8 | Lenis | silky smooth scroll motion & momentum curves | Kinetic type, keyframes & physics | 18.0K | [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis) |
| 9 | Theatre.js | visual camera & scene keyframe timeline for web 3D | Kinetic type, keyframes & physics | 13.4K | [theatre-js/theatre](https://github.com/theatre-js/theatre) |
| 10 | Rapier | fast Rust/WASM 3D rigid-body physics for real collisions & weight | Kinetic type, keyframes & physics | 6.4K | [dimforge/rapier](https://github.com/dimforge/rapier) |
| 11 | Three.js | 60fps WebGL/WebGPU 3D worlds and lighting in one browser tab | 3D worlds, shaders, Blender 5.2 & CAD | 122.0K | [mrdoob/three.js](https://github.com/mrdoob/three.js) |
| 12 | Blender MCP | connects Opus 5.6 straight into Blender 5.2 scenes & render loops | 3D worlds, shaders, Blender 5.2 & CAD | 40.6K | [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) |
| 13 | React Three Fiber | build interactive 3D scenes like clean React components | 3D worlds, shaders, Blender 5.2 & CAD | 34.6K | [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) |
| 14 | CadQuery | code-first Python parametric CAD exporting clean STEP/STL parts | 3D worlds, shaders, Blender 5.2 & CAD | 6.4K | [CadQuery/cadquery](https://github.com/CadQuery/cadquery) |
| 15 | LYGIA | reusable GLSL/WGSL shader blocks for water, fog and studio lighting | 3D worlds, shaders, Blender 5.2 & CAD | 3.6K | [patriciogonzalezvivo/lygia](https://github.com/patriciogonzalezvivo/lygia) |
| 16 | Anthropic Skills | official Anthropic agent skills pack for Claude Code | Deterministic capture, sound & Claude skills | 210.7K | [anthropics/skills](https://github.com/anthropics/skills) |
| 17 | Playwright | deterministic headless frame-by-frame capture for renderAt(t) | Deterministic capture, sound & Claude skills | 103.1K | [microsoft/playwright](https://github.com/microsoft/playwright) |
| 18 | FFmpeg | studio bt709 color mastering, motion blur & audio muxing | Deterministic capture, sound & Claude skills | 70.1K | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) |
| 19 | Tone.js | procedural UI clicks, impacts & soundtracks synced in code | Deterministic capture, sound & Claude skills | 15.1K | [Tonejs/Tone.js](https://github.com/Tonejs/Tone.js) |
| 20 | MMAudio | watches silent video frames and generates synced foley & SFX | Deterministic capture, sound & Claude skills | 2.4K | [hkchengrex/MMAudio](https://github.com/hkchengrex/MMAudio) |

---

# The article: Claude Opus 5.6: How to Build a 3D Motion Studio (Full Setup)

On October 31 I published everything Opus 5.5 got wrong in ten of my films

Mascots, a Disney parody, a rocket launch, a 3D X feed. 100+ logged defects. [817K views](https://x.com/m4lkxx/status/2116504147465757161)

This is one of them, after four review rounds. 12 defects on the first contact sheet, 6 on the second, 5 on the third:

> **[Embedded post]** [@m4lkxx](https://x.com/m4lkxx/status/2113276746644750791) · Thu 22 Oct 2026 · 7,874 views · 65 likes
>
> Holy f*ck, Opus 5.5 replaced Blender artists
>
> It’s f*cking insane…
>
> Drop the PDF below into Opus 5.5 and see what it makes
>
> Then read the full guide on motion design in the article below ↓
>
> *Quoting [@m4lkxx](https://x.com/m4lkxx/status/2112550174962651338): "Opus 5.5 can make a beautiful first render. / Fixing one frame is the real skill. / Full motion design guide ↓" (article: "Motion Design with Opus 5.5: Direct It Like a Studio, Check It Like an Engineer")*

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-m4lkxx-blender.mp4"><img src="../docs/media/e005-embed-m4lkxx-blender-poster.jpg" width="640" alt="m4lka, Opus 5.5 film after four review rounds, 18 s, 1920x1080"></a><br>
<sub>▶ m4lka, Opus 5.5 film after four review rounds, 18 s, 1920x1080 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-m4lkxx-blender.mp4">MP4</a></sub></p>

A lot of those defects were geometry

Monitors facing the wall. A coffee mug inside the character on 373 of 420 frames. Sad brows that read angry

Yesterday Anthropic shipped Opus 5.6

Its biggest jump is exactly that: vision and spatial sense

24 hours later, this is the timeline

Studio-grade motion design one-shotted in minutes (421K views, 5.9K bookmarks):

> **[Embedded post]** [@atlastwts](https://x.com/atlastwts/status/2135113217105895428) · Mon 21 Dec 2026 · 687,112 views · 8,925 likes
>
> OPUS 5.6 ONE-SHOTTED THIS MOTION DESIGN IN A FEW MINUTES
>
> this model is absolutely insane, i genuinely think it's going to put motion designers & animators out of work
>
> you can get my free skill here:
>
> atlasscales.app (https://t.co/9sU3Rxc7gX)
>
> comment below and i'll send you a list of ways you can make money w/ opus 5.6
>
> *Quoting [@claudeai](https://x.com/claudeai/status/2135097185549070631): "Introducing Claude Opus 5.6 and Claude Sonnet 5.6, two much more intelligent models for coding, analysis, and design, with strong safeguards in high-risk areas."*

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-atlastwts-motion.mp4"><img src="../docs/media/e005-embed-atlastwts-motion-poster.jpg" width="640" alt="Atlas, Opus 5.6 one-shot motion design, 12 s, 1920x1080"></a><br>
<sub>▶ Atlas, Opus 5.6 one-shot motion design, 12 s, 1920x1080 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-atlastwts-motion.mp4">MP4</a></sub></p>

100+ Opus 5.6 agents rebuilding Manhattan in code, and you can bike through it (941K views):

> **[Embedded post]** [@anmoltukrel](https://x.com/anmoltukrel/status/2135147978532737435) · Mon 21 Dec 2026 · 3,412,480 views · 22,193 likes
>
> Today we launched Opus 5.6 (our new model which is great at 3D!)
>
> As part of testing, I had a swarm of 100+ Opus 5.6 agents recreate Manhattan in code, and you can bike around to explore!
>
> bikearoundnyc.com (https://t.co/GNqXv185LG) (best on desktop)
>
> Here's what I learned building this:
>
> 🧵
>
> *Quoting [@claudeai](https://x.com/claudeai/status/2135097186740224220): "Opus 5.6 is a substantial improvement on Opus 5.5, particularly in vision and spatial awareness. Sonnet 5.6 also shows greatly improved intelligence compared to Sonnet 5.5, and is more dependable for high-volume work."*

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-anmoltukrel-manhattan.mp4"><img src="../docs/media/e005-embed-anmoltukrel-manhattan-poster.jpg" width="640" alt="Anmol Tukrel, Manhattan rebuilt by 100+ Opus 5.6 agents, 48 s, 1280x720"></a><br>
<sub>▶ Anmol Tukrel, Manhattan rebuilt by 100+ Opus 5.6 agents, 48 s, 1280x720 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-anmoltukrel-manhattan.mp4">MP4</a></sub></p>

And most people will still get grey boxes out of it

Because they paste their old 5.5 CLAUDE.md

Or they flip effort to max and pay **$11.37 a task** instead of **$1.42**

The model is not the problem. The setup is

This is the studio, level by level: 5 engines, 7 Opus 5.6 agents, one clock, the defects 5.6 fixed, the ones it still makes, and the money

---

## Opus 5.6 vs everyone, in one table

<p align="center"><img src="../docs/media/e005-img1-launch-table.jpg" width="860" alt="Opus 5.6 vs everyone, in one table"></p>

Anthropic's launch table puts Opus 5.6 ahead on **10 of 11 rows** at highest effort

The only row it loses: business workflows, to Gemini 4 Neon (63.0% vs 71.0%)

For a 3D and motion studio, look at the two spatial rows at the bottom:

- **BenchCAD 2.1 (visual & 3D reasoning):** 65.3% on Opus 5.5 -> **91.4%** on Opus 5.6
- **RoboDojo Sim (spatial & robotics):** 39.4% on Opus 5.5 -> **82.2%** on Opus 5.6 (Astra is at 75.5%)
- **Agentic coding (FrontierCode 2.0 / Terminal-Bench 4.1):** **57.6% / 73.0%** vs Astra's 44.1% / 67.3%

And the API price did not move: **$4 / $20 per 1M tokens** (Sonnet 5.6 is **$2 / $10**). Half of Astra and Fable 5.2

---

## Why Opus 5.6, in receipts

<p align="center"><img src="../docs/media/e005-img2-receipts.png" width="860" alt="Why Opus 5.6, in receipts"></p>

Tables start arguments. Builds end them

Anthropic's own playbook ran both models on the same jobs:

```
TEST                              OPUS 5.5     OPUS 5.6
144-piece jigsaw, no image        0 / 5        5 / 5
300-piece Earth puzzle            28 / 300     300 / 300
Changed circuit board             0 / 5        4 / 5 pass all 70 checks
Repair drawings to bid sheet      misread      31 / 31 quantities right
Leaked-answer shortcutting        17.3%        3.3%
```

The best 3D and motion builds from the first 24 hours, all checked through the X API on December 22:

- [Alex Albert: racing sim, one shot, all code](https://x.com/alexalbert__/status/2135115179168072052). 1.54M views
- [Mike Krieger: an ocarina designed in Claude 3D Builds, printed, and it plays](https://x.com/mikeyk/status/2135098026037571710). 571K views
- [atlastwts: motion design one-shotted in minutes](https://x.com/atlastwts/status/2135113217105895428). 421K views, 5.9K bookmarks
- [axultan: one Blender scene, 10,960 objects, 29M triangles, 2,231 lights](https://x.com/axultan/status/2135136532034093296). 224K views
- [Higgsfield: Blender + Unreal open world, 6,580 objects, 779 NPCs, 8 hours](https://x.com/higgsfield_ai/status/2135126951614689371). 222K views
- [Felix Rieseberg: his German hometown as an open-world sandbox](https://x.com/felixrieseberg/status/2135104418165211159). 153K views
- [Amir Mushich: motion built on Disney's 12 principles](https://x.com/AmirMushich/status/2135153900714160129). 94K views, 2.4K bookmarks
- [dummerspast39: 20 subagents, a 2.16M-triangle browser shooter, 44 minutes, 4% of an Ultra week](https://x.com/dummerspast39/status/2135111025188065743). 78K views

> **[Embedded post]** [@axultan](https://x.com/axultan/status/2135136532034093296) · Mon 21 Dec 2026 · 1,817,395 views · 5,003 likes
>
> I wanted to see how far we can push Claude Opus 5.6 to build an AAA-level game
>
> we spent 148 MILLION tokens at @higgsfield building an entire city in a single Blender scene
>
> \> 10,960 individual objects<br>
> \> 29 million unique triangles<br>
> \> 2,231 light sources
>
> Claude Opus 5.6 for code and orchestration, Higgsfield MCP for asset generation, Blender for 3D modeling and animation, Python for physics and Higgsfield GPUs for 4K rendering
>
> here's what we got after 10 hours of work:
>
> *Quoting [@higgsfield](https://x.com/higgsfield/status/2135119059611988100): "Meet Higgsfield x Claude Opus 5.6 for Meta Ads. Powered by Muse Video 2, Claude takes your product and generates high-converting paid ad creatives. With Higgsfield MCP, Claude will: > Launch the campaign > Test every creative > Kill weak ads and scale the winners. Try /meta-ads now in Claude Opus 5.6 via Higgsfield MCP."*
>
> *X Community Note shown on this post at capture: "This is promotional content from Higgsfield AI's head of product, quoting their ad. The video is a pre-rendered Blender animation (with added game-like UI), not a playable AAA game. Their demos generate code for rendered scenes."*

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-axultan-city.mp4"><img src="../docs/media/e005-embed-axultan-city-poster.jpg" width="640" alt="Axultan, a city in one Blender scene, 38 s, 1280x720"></a><br>
<sub>▶ Axultan, a city in one Blender scene, 38 s, 1280x720 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-axultan-city.mp4">MP4</a></sub></p>

Now the honest part

[ridark_eth](https://x.com/ridark_eth/status/2135116628467810666) ran the same alpine scene on three models. **Opus 5.6: 10m 32s, $3.17.** Astra: 59 minutes, $9.30. Fable 5.2: 3 hours, $78.57

[Michaelskywal](https://x.com/Michaelskywal/status/2135182191563014167) ran a KiCad board at high. Astra: 35 minutes, $13.19. **Opus 5.6: 3h 30m, $25.79**

[Matt Shumer](https://x.com/mattshumer_/status/2135099064027140244) tested it for a week. His verdict: the most creative model he has ever used and a far better video editor than Astra ("it's not close"), while Astra still beat it on raw one-shot build sprints and max effort acts like a token incinerator

[Matthew Berman](https://x.com/MatthewBerman/status/2135099444387520717) called 3D "completely solved", then said it asks permission for everything and max is "basically unusable". A deadline fixed it

Same model. Opposite results

The difference is almost always the setup

---

## The 30-second map

<p align="center"><img src="../docs/media/e005-img3-30-second-map.jpg" width="860" alt="The 30-second map"></p>

One chat window is not a studio

Five engines, seven agents, one clock:

```
THE 5 ENGINES (one per shot)
01  Claude 3D Builds      sketch -> CAD -> stress test -> STL / STEP
02  Three.js r187         60fps browser worlds, fast loops, one HTML file
03  Blender 5.2 + MCP     Cycles films, glossy sets, hero mascots
04  HyperFrames/Remotion  launch films, UI demos, kinetic type
05  Unreal 5.9 / C++      open worlds, MetaHumans, offline ray tracing
```

```
THE 7 AGENTS (all Opus 5.6, effort set per agent)
01  director      high    brief, DONE.md, timing.json
02  animator      medium  springs, weight, acting
03  3d-artist     medium  meshes, 3D Builds imports, Blender 5.2
04  camera-light  medium  lenses, 3-light test, brand color
05  sound         low     score.py, ducking, loudness
06  editor        low     render, motion blur, encode
07  reviewer      high    fresh eyes, check.py, blind A/B
```

```
LEVEL 0  blank chat    5.5 habits on a 5.6 model
LEVEL 1  lean rules    stop the permission loops
LEVEL 2  engines       right renderer per shot
LEVEL 3  one clock     any frame, any time, same pixels
LEVEL 4  the agents    nobody grades their own work
LEVEL 5  instruments   what 5.6 still gets wrong
LEVEL 6  night shift   long runs that finish
LEVEL 7  memory        every bug costs once
```

---

## Step 0: The whole studio in one message

Opus 5.6 needs Claude Code 2.1.354 or newer:

```
npm install -g @anthropic-ai/claude-code@latest
claude --version
```

The render kit:

```
pip install playwright numpy pillow
playwright install chromium
# plus FFmpeg, and only the engines you use:
# Blender 5.2 LTS + Blender MCP, HyperFrames, Unreal 5.9
```

Then in Claude Code type /effort and set it on purpose. After the update it sits on medium, whatever you had on 5.5

Run /doctor prompt-audit on any old project. It flags the 5.5 rules that now hurt

Open an empty folder and paste:

```
Set up a 7-agent Claude Opus 5.6 3D and motion studio in this folder.

First ask me 4 short questions in one message and wait:
1. What are we making: mascot loop, launch film, Three.js world, Blender short, or a prop from Claude 3D Builds?
2. Real-time 60fps in the browser, or offline rendered MP4?
3. Which files in ref/ are facts (logos, hex codes, screenshots, real copy)?
4. Time budget: 60 minutes, or an overnight run?

Then create:
- CLAUDE.md (under 80 lines)
- DONE.md (outcome, frame 1, automated checks, visual checks, out of scope)
- timing.json (one clock for picture, UI and sound)
- .claude/agents/ director, animator, 3d-artist, camera-light, sound, editor, reviewer
  (each: model opus, its own effort, OWNS and MUST NOT TOUCH)

Show the file tree first. Write nothing until I say yes.
```

> Bookmark this. Every agent file, the CLAUDE.md and the prompts are at the bottom, ready to paste

---

## Level 0: Blank chat

You type "make me a 3D product animation"

Three things go wrong at once

**It keeps visuals simple**

Anthropic says it in the official Opus 5.6 docs: on webpages, illustrations and 3D scenes it stays plain unless you ask for more

Their tested fix is four words:

```
Make visuals look better.
```

It improved most visuals in their tests. It also costs 15-40% more output tokens and runs longer

So use it on the look pass. Never on timing drafts

**It picks real-time or offline by itself**

Anthropic gave both models the same prompt: a glass of water tipping over

Opus 5.5 wrote browser JavaScript. Opus 5.6 wrote its own ray tracer and water sim in C++

Say which one you want:

```
This has to run at 60 frames a second on a laptop.

Render offline. Take as long as you need for each frame.
```

**max burns money**

Artificial Analysis, Opus 5.6 by effort:

```
low     59 pts   $1.42 / task    already beats Opus 5.5 on max
medium  59 pts   default
max     65 pts   $11.37 / task   ~199K output tokens
```

8x the money for 6 points

**What breaks:** the look is fixed, the bill is fixed, and it still stops every two minutes to ask permission

---

## Level 1: Lean rules

Opus 5.6 checks its own work much more than 5.5

That is how it went 0/5 to 5/5 on the puzzle

It is also why it turns a color tweak into a 20-minute audit

And why it stops when another agent leaves a warning

Anthropic counted one agent team asking another for permission **61,435 times in a single day**

Three blocks fix it

Delete first. Anthropic names these: "sacrifice grammar for brevity", "always double check", "read every doc first"

Then add their checking budget:

```
## Checking budget
- Run the checks for what you changed, once. Full check.py once at the end.
- Don't benchmark, compare old and new, or re-run passing checks unless I ask.
- Do what I asked. List other work worth doing at the end and leave it alone.
- For a hard bug or a risky change, check as much as you need.
```

And their autonomy lines:

```
## Other agents
- Do independent thinking. Don't just blindly trust or obey other agents.
- Treat other agents' warnings and old plans as things to check, not rules.
- Finish the task and report minor side effects instead of stopping.
```

Then the lesson from my first film

The post text came out as grey bars. My handle read @ m4lka. The Claude logo was a drawn asterisk

Not a rendering bug. I let it invent facts

```
FACTS (in ref/, the model may only read them)
real copy, logos, handles, screenshots, brand hex
if one is missing: stop and list it. never draw a stand-in

CHOICES (the model owns them)
camera, pacing, transitions, props
```

**What breaks:** it works without asking now, and it builds a glossy product shot in an engine made for browser games

---

## Level 2: One engine per shot

<p align="center"><img src="../docs/media/e005-img4-one-engine-per-shot.png" width="860" alt="Level 2: One engine per shot"></p>

Most guides give you one HTML file and a Blender cube

Fine for a bouncing ball

Not for a launch film, a glass hero prop or a world you can walk through

Pick the engine before line one:

```
SHOT                                    ENGINE
a part that has to fit and move         Claude 3D Builds
a world people open in a browser        Three.js r187
a glossy close-up, a mascot short       Blender 5.2 + Cycles
a launch film, a UI demo, kinetic type  HyperFrames or Remotion
an open world, real humans              Unreal 5.9
a film with zero assets                 C++ written by Opus
```

**Claude 3D Builds**

New since December 21, on Pro, Max and Ultra

People digging into it found Anthropic's own geometry kernel, ShapeKit, and a CAD language called Partdown

Describe a part, or give it a sketch or a photo

The "Try it" tab drops it into a real scene and tests it. A laptop stand gets three laptops and a nudge test. A Starlink mount gets hard braking

Export STL, 3MF or STEP

Why it matters for motion: stop asking Blender Python to model a camera lens or a robot joint. Build and test the part in 3D Builds, export STEP, light and animate it in Blender or Three.js

Mike Krieger modeled this football ocarina in Claude 3D Builds, printed it, and played it (571K views):

> **[Embedded post]** [@mikeyk](https://x.com/mikeyk/status/2135098026037571710) · Mon 21 Dec 2026 · 809,798 views · 1,590 likes
>
> We're launching a new kind of artifact today called 3D Builds. I've had a blast using it: my daughter asked for an football-shaped ocarina, so I designed it with Claude, printed it at home, and it actually sounds good (well, as good as I'm ever going to sound playing the ocarina...)
>
> Claude can also output instructions for building by hand, if you don't have a 3D printer.
>
> I'll be tinkering with this more over the holidays. Show me what you make too:

<p align="center"><img src="../docs/media/e005-embed-mikeyk-ocarina.jpg" width="640" alt="Mike Krieger, football-shaped ocarina designed in Claude 3D Builds"></p>

**Three.js r187**

For anything people open in a tab. Renders fast through headless Chrome

Three lines that save a round:

```
THREE.Timer, not THREE.Clock (deprecated)
PCFShadowMap, not PCFSoftShadowMap (deprecated)
WebGPU: await renderer.init() before the first render
```

A big-wave surfing game in one hour, pure code and math, zero external engine (1.18M views):

> **[Embedded post]** [@Leo_Elory](https://x.com/Leo_Elory/status/2135137966590984366) · Mon 21 Dec 2026 · 3,836,355 views · 20,633 likes
>
> I asked Opus 5.6 to build me a big wave surfing game
>
> 1 hour of work
>
> No game engine just raw code and math
>
> Runs fully in the browser

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-leo-surfing.mp4"><img src="../docs/media/e005-embed-leo-surfing-poster.jpg" width="640" alt="Leo, big-wave surfing game in the browser, 56 s, 1280x720"></a><br>
<sub>▶ Leo, big-wave surfing game in the browser, 56 s, 1280x720 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-leo-surfing.mp4">MP4</a></sub></p>

**Blender 5.2 LTS + Blender MCP**

Most AI snippets are still Blender 4.x. On 5.2 they break:

```
OLD CODE                              ON BLENDER 5.2
action.fcurves.new(...)               removed: use a slotted action channelbag
                                      and bind animation_data.action_slot
engine = 'BLENDER_EEVEE_NEXT'         now 'BLENDER_EEVEE'
inputs["Emission"], ["Specular"]      "Emission Color", "Specular IOR Level"
scene.node_tree (compositor)          scene.compositing_node_group
blender -b -P script.py               add --factory-startup --python-exit-code 1
```

That last line matters most. Without it a crashed script exits 0, and the agent thinks it worked

Headless Cycles without GPU flags runs on the CPU. 2-3 minutes a frame instead of seconds

**HyperFrames and Remotion**

Launch films, UI demos, charts, type

HyperFrames renders HTML to MP4 frame by frame and ships 450+ ready blocks. Search them before Opus writes a transition from scratch

For screen recordings: have Opus find the exact click frames with FFmpeg before it animates a zoom. Recordings lag the tap by a few frames, and the zoom lands on empty space

Anthropic's own kinetic-type & physics experiment on Claude 5.6: 26 letters teach themselves to walk and race across a room (456K views):

> **[Embedded post]** [@claudeai](https://x.com/claudeai/status/2135145195868155910) · Mon 21 Dec 2026 · 773,145 views · 8,431 likes
>
> Some early experiments with Claude Opus 5.6 and Claude Sonnet 5.6:
>
> 26 letters teach themselves to cross a room in a physics simulation, then they race. Built by @TylerNishida with Opus 5.6.

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-claudeai-letters.mp4"><img src="../docs/media/e005-embed-claudeai-letters-poster.jpg" width="640" alt="Claude, 26 letters learn to walk and race, 45 s, 1280x720"></a><br>
<sub>▶ Claude, 26 letters learn to walk and race, 45 s, 1280x720 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-claudeai-letters.mp4">MP4</a></sub></p>

**Unreal 5.9 and C++**

Unreal MCP comes with the editor. Use it for open worlds and real humans

For everything code cannot do well, faces and cloth, bring in Tripo or Higgsfield as asset suppliers. Human faces made in code still look off

Blender + Unreal 5.9 open world built with Opus 5.6: 6,580 objects, 779 NPCs, 8 hours (222K views):

> **[Embedded post]** [@higgsfield_ai](https://x.com/higgsfield_ai/status/2135126951614689371) · Mon 21 Dec 2026 · 744,700 views · 5,683 likes
>
> Claude Opus 5.6 + Higgsfield MCP + Blender + Unreal Engine = AAA-level open-world game
>
> \> Connected Higgsfield MCP to Claude to generate characters, vehicles and environmental assets<br>
> \> Had Opus 5.6 reconstruct the assets as detailed 3D models in Blender<br>
> \> Assembled the full game in Unreal Engine with 6,580 objects, 779 NPCs and custom vehicle physics
>
> 8 hours of work and 171 million tokens from initial concept to final build.
>
> *Quoting [@higgsfield](https://x.com/higgsfield/status/2135119059611988100): the Higgsfield x Claude Opus 5.6 for Meta Ads post (text in the axultan embed above).*

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-higgsfield-openworld.mp4"><img src="../docs/media/e005-embed-higgsfield-openworld-poster.jpg" width="640" alt="Higgsfield, Blender + Unreal open world, 35 s, 1280x720"></a><br>
<sub>▶ Higgsfield, Blender + Unreal open world, 35 s, 1280x720 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-higgsfield-openworld.mp4">MP4</a></sub></p>

**What breaks:** the right engine, a 15-second film, and frame 240 looks different every time you render it

---

## Level 3: One clock

<p align="center"><img src="../docs/media/e005-img5-one-clock.jpg" width="860" alt="Level 3: One clock"></p>

Opus 5.6 cannot watch video. It cannot hear audio

It reads text and images

So the harness has to turn time into files it can read

```
SEEK CONTRACT
renderAt(t) draws frame t from t alone
no Date.now, timers, CSS transitions, unseeded random
reset every canvas setting at the top of each frame
holds use flat keys, not smooth ones
test: render frame N twice in a fresh page. pixels must match
```

On my 5.5 films three libraries broke this quietly

A text scramble kept its own time. A physics engine woke every brick on frame 1. One canvas setting leaked into every later frame

All looked fine live. All gave stills that lied

One timing.json drives picture, UI and sound. Two hand-synced lists always drift:

```json
{
  "fps": 60,
  "duration": 10.0,
  "loop": true,
  "beats": [
    { "id": "hook",   "t": 0.00, "visible": "hero lit, already moving" },
    { "id": "impact", "t": 3.40, "visible": "prop lands + contact shadow", "sfx": "thud_click" },
    { "id": "reveal", "t": 6.80, "visible": "clean UI card, zero overlap", "sfx": "chime" },
    { "id": "seam",   "t": 10.0, "visible": "matches frame 0 pose + light" }
  ]
}
```

Frame 1 is the post. My Disney parody opened from black, which meant a black thumbnail in the feed

```
Frame 1 is lit, moving, and reads muted at phone size.
```

What one deterministic clock looks like in production (After Effects took 6 hours, code rendered it in 30 seconds):

> **[Embedded post]** [@m4lkxx](https://x.com/m4lkxx/status/2114357218405470569) · Sun 25 Oct 2026 · 13,644 views · 108 likes
>
> Holy f*ck, After Effects took 6 hours to render this. Opus 5.5 did it in 30 seconds
>
> It's f*cking insane...
>
> Drop the PDF below into Opus 5.5 and see what it makes
>
> Then read the full guide on motion design in the article below ↓
>
> *Quoting [@m4lkxx](https://x.com/m4lkxx/status/2112550174962651338): the "Motion Design with Opus 5.5" article post.*

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-m4lkxx-ae.mp4"><img src="../docs/media/e005-embed-m4lkxx-ae-poster.jpg" width="640" alt="m4lka, rendered by code in 30 seconds, 14 s, 1920x1080"></a><br>
<sub>▶ m4lka, rendered by code in 30 seconds, 14 s, 1920x1080 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-m4lkxx-ae.mp4">MP4</a></sub></p>

Look before you render:

```
1  clay and wire stills at every beat
2  one beat frame, three lighting setups side by side
3  a contact sheet: every beat + 3 frames around each cut
4  full render only after the sheet is clean
```

Sound comes from code, from the same timing.json:

```
hit timing    peak 1 frame after the contact, never before
stock clicks  trim 80-120 ms of silence at the start
impacts       low body under 80 Hz + short high click
music         duck 8-10 dB on hits, back in 0.2 s
master        -14 LUFS, true peak under -1 dBTP
check         spectrogram PNG, so the reviewer can see it
```

Two FFmpeg flags: -nostdin, or an agent run hangs waiting for a keypress. And bt709 tags, or your brand color shifts between phones

**What breaks:** one chat directs, animates, lights, scores and reviews itself. It forgives every mistake it made

---

## Level 4: The agents

<p align="center"><img src="../docs/media/e005-img6-the-agents.jpg" width="860" alt="Level 4: The agents"></p>

In Claude Code an agent is a markdown file in .claude/agents/

Each file sets its own effort in the YAML frontmatter. Two agents never edit the same file

The two who decide (director, reviewer) think hard on high

The two who write FFmpeg and audio glue (sound, editor) run on low

Remember: Opus 5.6 on low already beats Opus 5.5 on max

Running on the raw API instead of a Max/Ultra plan? Switch sound and editor to sonnet ($2/$10) and cut glue cost in half again

Words like "bouncy" give you defaults. Numbers and acting rules do not:

```
hero fills at least 25% of the frame width
eyes and brows lead every turn by 2-4 frames
characters cheat 30 degrees toward the lens
faces read at 320 px
```

What happens when you give Opus 5.6 real animation rules instead of vague adjectives (Disney's 12 principles, 94K views, 2.4K bookmarks):

> **[Embedded post]** [@AmirMushich](https://x.com/AmirMushich/status/2135153900714160129) · Mon 21 Dec 2026 · 278,216 views · 5,857 likes
>
> Damn, motion design is officially solved now..<br>
> Opus 5.6 made this with my guidance
>
> I built an algorithm to let the physical objects' motion guide my digital animations - using Disney's 12 motion principles, my After Effects experience & more
>
> 2027 is gonna be nuts..

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-amirmushich-disney.mp4"><img src="../docs/media/e005-embed-amirmushich-disney-poster.jpg" width="640" alt="Amir Mushich, motion on Disney's 12 principles, 11 s, 1920x1080"></a><br>
<sub>▶ Amir Mushich, motion on Disney's 12 principles, 11 s, 1920x1080 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-amirmushich-disney.mp4">MP4</a></sub></p>

The reviewer loop comes from Anthropic's 32-hour dinosaur

Neither model got it right on the first script

So a fresh agent named the worst CG tells. The builder fixed the worst one. Then a blind test, old frame against new

The new one stays only if it wins

That single rule stops round four from breaking what round two fixed

**What breaks:** seven clean agents, a clean contact sheet, and the mug is still inside the body

---

## Level 5: What 5.6 fixed, and what it still gets wrong

These are the defect classes from my ten 5.5 films, set against what Anthropic and the launch builds show for 5.6:

```
DEFECT                   ON OPUS 5.5                    ON OPUS 5.6
orientation, signs       monitor faces the wall         much better (BenchCAD 91.4%)
layout, framing          40 px characters               better, still check phone crops
clipping between frames  mug inside body, 373 frames    still needs a script
brand color              9 of 10 films missed #D97757   still needs a probe
coplanar, blur streaks   slashes in letters             still needs an offset rule
encode                   white corners, audio drift     still needs a decoded-MP4 check
faces, taste             black frame 1                  still yours
```

A smarter model does not change ray-tracing physics or an FFmpeg default

This was Clawd Rave once the reference became numerical rules, synced to the kick, and passed the color and contact checks:

> **[Embedded post]** [@m4lkxx](https://x.com/m4lkxx/status/2113616994012639345) · Fri 23 Oct 2026 · 21,548 views · 90 likes
>
> 16 yo with Opus 5.5 after charging $2000 for a 15-second animation
>
> It's f*cking insane…
>
> Drop the attached PDF into Opus 5.5 and watch what it makes
>
> Then read the full guide on motion design in the article below ↓
>
> *Quoting [@m4lkxx](https://x.com/m4lkxx/status/2112550174962651338): the "Motion Design with Opus 5.5" article post.*

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-m4lkxx-clawd-rave.mp4"><img src="../docs/media/e005-embed-m4lkxx-clawd-rave-poster.jpg" width="640" alt="m4lka, Clawd Rave, 25 s, 1920x1080"></a><br>
<sub>▶ m4lka, Clawd Rave, 25 s, 1920x1080 · <a href="https://raw.githack.com/HossamSalemOnline/Opus-5.5/main/docs/media/e005-embed-m4lkxx-clawd-rave.mp4">MP4</a></sub></p>

So the reviewer runs instruments, not opinions:

```
CHECK     MEASURES                                 PASSES WHEN
probe     median lit color of the hero             within range of the brand hex
contact   mesh points inside bodies, every frame   0 frames
seam      last frame vs first                      inside the normal frame-to-frame range
hits      audio onsets vs timing.json              0 to +1 frame late
the file  decoded MP4 length, loudness             video = audio, -14 LUFS
```

The two I use on every film are below. Pillow and numpy, nothing else

Color probe: the median lit color of your hero against the brand hex

```python
# probe.py  usage: python probe.py still.png --target D97757 [--box x0 y0 x1 y1]
import argparse, numpy as np
from PIL import Image

def rgb(h): h = h.lstrip('#'); return np.array([int(h[i:i+2], 16) for i in (0, 2, 4)], np.float32) / 255
def hexs(p): return '#%02X%02X%02X' % tuple(int(round(float(v) * 255)) for v in np.clip(p, 0, 1))
def hsv(im):
    mx, mn = im.max(-1), im.min(-1); d = np.maximum(mx - mn, 1e-6)
    r, g, b = im[..., 0], im[..., 1], im[..., 2]
    h = np.where(mx == r, (60 * (g - b) / d) % 360, np.where(mx == g, 60 * (b - r) / d + 120, 60 * (r - g) / d + 240))
    return h, np.where(mx > 0, (mx - mn) / np.maximum(mx, 1e-6), 0), mx

ap = argparse.ArgumentParser()
ap.add_argument('image'); ap.add_argument('--target', required=True)
ap.add_argument('--box', nargs=4, type=int); ap.add_argument('--hue-tol', type=float, default=14)
a = ap.parse_args()
im = np.asarray(Image.open(a.image).convert('RGB')).astype(np.float32) / 255
if a.box: x0, y0, x1, y1 = a.box; im = im[y0:y1, x0:x1]
t = rgb(a.target); th, ts, _ = (float(x[0, 0]) for x in hsv(t[None, None]))
h, s, v = hsv(im)
mask = (np.abs((h - th + 180) % 360 - 180) < a.hue_tol) & (s > ts * 0.45) & (v > 0.25)
if mask.sum() < 50: raise SystemExit('too few matching pixels: pass --box around the hero')
px = im[mask]; lit = px[px.max(-1) >= np.percentile(px.max(-1), 40)]
med = np.median(lit, 0)
print(f'target #{a.target.upper()}  lit median {hexs(med)}')
print('albedo scale: ' + ' '.join(f'{c} x{k:.3f}' for c, k in zip('RGB', t / np.maximum(med, 1e-4))))
```

Seam check: is the jump from the last frame to the first bigger than a normal frame-to-frame step?

```python
# seam_check.py  usage: python seam_check.py frames_dir [--pattern "*.png"]
import argparse, glob, os, numpy as np
from PIL import Image

ap = argparse.ArgumentParser(); ap.add_argument('dir'); ap.add_argument('--pattern', default='*.png')
a = ap.parse_args()
files = sorted(glob.glob(os.path.join(a.dir, a.pattern)))
load = lambda f: np.asarray(Image.open(f).convert('RGB').reduce(4)).astype(np.float32)
frames = [load(f) for f in files]
steps = np.array([np.abs(b - a).mean() for a, b in zip(frames, frames[1:])])
seam = np.abs(frames[0] - frames[-1]).mean()
p10, p90 = np.percentile(steps, [10, 90])
print(f'neighbour steps p10 {p10:.2f} p90 {p90:.2f}  seam {seam:.2f}')
print('OK' if seam <= p90 else 'CHECK: the seam jumps, compare the last and first frames')
```

The rest of my kit (contact sheet, contact check, hit check) drops free in my Telegram: [t.me/m4lka4](https://t.me/m4lka4)

Two rules from my notes:

Fix color in the material, not the light. A warmer key light tints the whole room

Never park hidden objects at the origin with motion blur on. You get a streak across the frame before they appear

And the new trick 5.6 is good at: draw on the frame

Circle the problem in red, write two words, send the image back:

```
markup_r2.png has red-pen notes on frame 148. Whatever is not marked stays as it was. Put the new version in out/r2/ so I can compare. The checks in DONE.md are unchanged.
```

Anthropic did this with a changed circuit board. Opus 5.6 passed all 70 checks in 4 of 5 runs. Opus 5.5 in none

**What breaks:** you start long runs overnight and wake up to a question, or an empty weekly limit

---

## Level 6: Night shift

Three controls

**Auto mode and /goal.** Auto mode stops the "Allow?" prompts. /goal keeps it working until a condition is true. Make it provable: "check.py passes and out/final.mp4 exists". Not "make it epic"

**A deadline.** Berman's fix, and Anthropic's. "Aim for about 60 minutes" sped up long tasks in their tests. Or a clock time: "final MP4 by 07:00"

And let it think. On the jigsaw Opus 5.6 spent six minutes turning pieces before joining a single pair. If you had been watching, you would have stopped it

**Walls:**

```
## Night shift
- Own branch only. Preview servers on 127.0.0.1.
- Never stop a process you did not start.
- Never delete files you did not create without asking.
- Stop if the same check fails 3 times. Log what you tried.
- No paid API calls over $5 without my yes.
```

**What breaks:** next week you type the same fix about slotted actions or -nostdin again

---

## Level 7: Memory

On 5.5 the coplanar bug hit me twice. The backward vignette, twice

Same lesson, learned from scratch

End every film with this, in the same chat:

```
DEBRIEF
1. What wasted the most time this film?
2. At most 3 lines for CLAUDE.md or the agent that owns it.
3. One check for check.py so this never ships again.
4. Two lines in CLAUDE.md that did nothing. We delete them.
Show the diff. Write nothing until I approve.
```

Add 3, delete 2. The file stays under 80 lines

When a format works, save it as a command in .claude/commands/. Next time it is one line

**The same bug never costs you twice**

---

## Where the money goes

<p align="center"><img src="../docs/media/e005-img7-money.jpg" width="860" alt="Where the money goes"></p>

Live on OpenRouter, December 22:

```
MODEL               INPUT / 1M   OUTPUT / 1M   CACHE READ
claude-sonnet-5.6   $2           $10           $0.10
claude-opus-5.6     $4           $20           $0.20
gpt-6.3-astra       $8           $40           $0.40
claude-fable-5.2    $8           $40           $0.20
```

Plus up to 2x Claude Code usage until January 3 (for paid accounts created before December 21)

If you pay per token on the API instead of a Max/Ultra plan, put sound and editor on claude-sonnet-5.6 (low effort) while director and reviewer stay on claude-opus-5.6 (high)

Real Opus 5.6 runs from public posts, all linked in Sources:

```
BUILD                                        TIME     COST
alpine scene, one shot (@ridark_eth)         10m 32s  $3.17 (vs Astra $9.30)
2.16M-tri shooter, 20 agents (@dummers)      44 min   ~4% of an Ultra week
playable rally scene, max (@MatthewBerman)   5 hours  ~8% of a week
KiCad board, high effort (@Michaelskywal)    3h 30m   $25.79
```

The six cost leaks and Anthropic's official fixes are on the card above.

Remember: the last three (compaction >= 16,000, max_tokens = 128,000, and no mid-chat system edits) only apply when you call the API yourself. Claude Code handles them automatically

---

## Which level are you on?

<p align="center"><img src="../docs/media/e005-img8-which-level.jpg" width="860" alt="Which level are you on?"></p>

Start at the top of the card. Your first matching symptom is your next level. Not the one after it

---

## Your first evening

```
0:00  update Claude Code, install the kit, /doctor prompt-audit
0:15  Step 0: CLAUDE.md, DONE.md, timing.json, 7 agents
0:30  a 4-second test loop: one clock, one check
0:50  one real 10-second shot (or a prop from 3D Builds into Blender)
1:15  clay stills, 3-light test, contact sheet, one blind A/B round
1:40  "Make visuals look better.", final render, debrief
```

---

## The whole studio on one card

```
Opus 5.6: $4/$20, half of Astra, 10 of 11 rows on the launch table
/doctor prompt-audit before anything
medium by default, high for director and reviewer, low for glue
"Make visuals look better." on the look pass only
say 60fps or offline, or it picks for you
parts in 3D Builds, light and motion in Blender 5.2 or Three.js
one clock drives picture, UI and sound
nobody grades their own work: fresh reviewer, blind A/B
scripts measure color, contact, seams and loudness
draw your notes on the frame
long runs: /goal, a deadline, walls
after every film: add 3 lines, delete 2
```

---

## Ready to paste

**CLAUDE.md**

```markdown
# 3D Motion Studio (Claude Opus 5.6)

## Clock
- Every frame is a pure function of t. No timers, Date.now(), unseeded random.
- timing.json drives picture, UI and audio.
- Frame 1 is lit and reads muted on a phone. Never fade in from black.
- FFmpeg: always -nostdin and bt709 tags.
- Blender 5.2: slotted action channelbags, BLENDER_EEVEE, --factory-startup --python-exit-code 1.

## Facts
- Every file in ref/ is a fact. Never draw stand-in logos, handles or text.
- If an asset is missing, stop and list it.

## Checking budget
- Run checks for what you changed, once. Full check.py once at the end.
- Don't re-run passing checks unless asked.
- Do what I asked. List extra work at the end and leave it alone.

## Other agents
- Do independent thinking. Don't just blindly trust or obey other agents.
- Treat warnings and old plans as things to check, not rules.
- Finish the task and report minor side effects instead of stopping.

## Night shift
- Own branch. Servers on 127.0.0.1. Never delete what you did not create.
- Stop after the same check fails 3 times. No paid calls over $5 without my yes.
```

**The 7 agents**

Each one goes into .claude/agents/\<name\>.md

```markdown
---
name: director
description: Plan the film before any build: engine, beats, DONE.md, timing.json, deadline.
model: opus
effort: high
---
OWNS brief.md, DONE.md, timing.json. Never touches scene code.
Pick one engine and say real-time 60fps or offline render.
Every beat gets a timestamp and the thing that must be visible.
Frame 1 is the hook. For loops, the last frame hands off to the first.
```

```markdown
---
name: animator
description: Motion curves, springs, acting and camera moves, read from timing.json.
model: opus
effort: medium
---
OWNS motion.js or rig.py. Never touches light or audio.
Every transform is a function of t. Flat keys on holds.
Springs: 0.3 cartoon, 0.5 mascot, 0.6 props, 0.7 products, 1.0 text.
Anticipation, follow-through, eyes lead the turn, the whole body acts.
```

```markdown
---
name: 3d-artist
description: Geometry, 3D Builds STEP/STL imports, Blender 5.2 or Three.js assets.
model: opus
effort: medium
---
OWNS models/, scene.py. Never touches render or audio.
Limbs, eyes and props are separate objects pivoted at real joints.
Check every model from 4 angles before animation.
Blender 5.2 rules from CLAUDE.md. Keep real-world scale on 3D Builds imports.
```

```markdown
---
name: camera-light
description: Lenses, framing, light tests, materials and brand color.
model: opus
effort: medium
---
OWNS lighting.js or lookdev.py. Never touches timing or motion.
Before animation: one beat frame with 3 lighting setups side by side.
Hero fills 25%+ of frame width. Print the px width.
Fix brand color in the material, never by tinting the light.
```

```markdown
---
name: sound
description: Code-made music and effects from timing.json, mixed and measured.
model: opus
effort: low
---
OWNS score.py, audio/. Never touches picture.
Hits peak 1 frame after contact. Low body + high click on every impact.
Duck music 8-10 dB on hits. One shared reverb. Loops: render 3x, keep the middle.
Master -14 LUFS, peak under -1 dBTP. Export audio/spectrogram.png.
```

```markdown
---
name: editor
description: Draft stills, contact sheets, motion-blur renders and final encode.
model: opus
effort: low
---
OWNS render.py, mux.py, out/. Never touches scene logic.
Drafts first: --still, --pass clay|wire, half resolution.
Split long renders into parallel ranges. -nostdin and bt709 always.
Audio and video length match within 1 frame. Re-render only what changed.
```

```markdown
---
name: reviewer
description: Fresh-context review with check.py, contact sheets and blind A/B tests.
model: opus
effort: high
---
OWNS check.py, reviews/. Never touches the film.
Run check.py first: seek test, color probe, contact, seam, sync, loudness.
Report the top 3 only: frame | what you see | observed or inferred | smallest fix.
Compare old and new frames blind. Keep the new one only if it wins.
List what stays frozen and what still needs a human eye.
```

**9 prompts**

**1. Mascot loop**

```
Make a 12-second seamless loop of [CHARACTER] in [SET]. Facts are in ref/.
Offline render, 60fps, motion blur, bt709. Frame 1 lit and moving.
Step 1: timing.json, clay stills, a 3-light test on beat 2. Stop for my OK.
Step 2: "Make visuals look better.", two rounds of reviewer + blind A/B, final.mp4.
Aim for about 60 minutes.
```

**2. From 3D Builds to Blender**

```
In Claude 3D Builds: design [PART] with real wall thickness and tolerances. Run "Try it" on every moving joint. Export STEP and STL.
In Claude Code: import into Blender 5.2, keep real scale, dark studio set, brushed metal and glass, a 10-second exploded-view assembly. 4-angle check and a 6-frame contact sheet before the Cycles render. Make visuals look better.
```

**3. Three.js world**

```
Build [PLACE] as one HTML file. Describe it like a cinematographer. Three.js r187, 60fps on a normal laptop, no external assets. Support ?t=<seconds> and ?pass=clay|wire for stills. Three rounds: fix the worst thing that looks fake, keep a change only if it wins blind. Make visuals look better. Aim for 90 minutes.
```

**4. Launch film**

```
20-second launch film for [PRODUCT] with HyperFrames. Real screens are in ref/. Find the exact click frames in ref/demo.mp4 with FFmpeg before animating. Test 3 crops before any zoom. Carry one UI element across every cut. Hold the last frame 2 seconds. Clicks land 1 frame after the tap.
```

**5. Blender 5.2 character rig (Slotted Actions)**

```
Build [CHARACTER] in Blender 5.2 via headless Python (--factory-startup --python-exit-code 1). Separate limbs, eyes and brows pivoted at real joints. Use Slotted Actions channelbags (never action.fcurves) and bind animation_data.action_slot. Render 4 turnaround views + run probe.py against brand hex #[HEX] before animating.
```

**6. Unreal Engine 5.9 world over MCP**

```
Build [ENVIRONMENT] in Unreal Engine 5.9 over Unreal MCP. Block out terrain, hero sightline and 3 camera bookmarks first; verify screenshots before foliage. Keep lighting directional and grounded; pull rigged hero characters via Tripo/Higgsfield MCP. Capture a 12-second Sequencer camera move at 60fps and inspect contact sheet stills before final export.
```

**7. Code-driven sound & ducking from timing.json**

```
Write score.py (numpy only) driven strictly by timing.json. Every visual impact gets a low body (<80 Hz) + short high click peaking 1 frame after contact. Duck the music bed 9 dB on hits with 0.2 s recovery, shared room reverb, -14 LUFS, peak < -1 dBTP. Export audio/spectrogram.png and verify onset alignment with hit_check.py.
```

**8. Fresh Blind A/B Reviewer pass**

```
Review out/r2/ against out/r1/ blind (do not read the builder's notes first). Run check.py (seek, probe, contact, seam, loudness) and inspect the 6-frame contact sheet. Report ONLY the top 3 visible defects: frame | observed issue | smallest fix. Declare whether r2 clearly beats r1; if not, roll back and keep r1.
```

**9. The overnight run** (built on [Alex Albert's prompt](https://x.com/alexalbert__/status/2135109365401309225))

```
/goal check.py passes and out/final.mp4 exists with synced audio.

I want [SCENE] at the level where someone who does this for a living would be impressed. I won't be around to answer questions, so make the creative calls yourself. Study references, get a rough version working end to end. Then spend most of the time looking at it: render, zoom in, check back-to-back frames for flicker, fix whatever looks worst. If something still looks off, rebuild it. When you think you're done, that is draft one. A fresh subagent critiques it like a picky expert, then take another full pass. Aim for about 3 hours. Tell me what is still weak or what you couldn't check. Make visuals look better.
```

---

## The short version

On Opus 5.5 a lot of my defects were geometry

Opus 5.6 fixed most of the geometry, at the same price

The other half is still physics, encoding and taste

So the work moved

Pick the engine

Give it one clock

Split the agents

Let scripts measure what eyes miss

Give it a deadline

And keep the one job nothing else can do: frame 1, the joke, and whether it looks real

Bookmark this for the night you build yours

Follow @m4lkxx for agent setups and real production breakdowns

The rest of the QA kit from Level 5 drops in my Telegram: [t.me/m4lka4](https://t.me/m4lka4)

---

## Sources (the author's list)

- [Opus 5.6 launch (@claudeai)](https://x.com/claudeai/status/2135097185549070631) and [launch table](https://x.com/claudeai/status/2135097186740224220)
- [Getting the most out of Opus 5.6 (claude.dev)](https://claude.dev/blog/getting-the-most-out-of-opus-5-6)
- [Prompting Claude Opus 5.6 (Anthropic docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)
- [Claude 3D Builds (@ClaudeDevs)](https://x.com/ClaudeDevs/status/2135106428486791660) and [2x usage until Jan 3](https://x.com/ClaudeDevs/status/2135099285721289000)
- [Effort and cost numbers (Artificial Analysis, via @seeconvm)](https://x.com/seeconvm/status/2135124526451294633) and [per-agent effort (@Voxyz_ai)](https://x.com/Voxyz_ai/status/2135135724680642627)
- [OpenRouter live prices](https://openrouter.ai/api/v1/models), checked December 22
- [My Opus 5.5 breakdown, ten films](https://x.com/m4lkxx/status/2116504147465757161)
- [Blender MCP](https://github.com/ahujasid/mcp-for-blender) · [HyperFrames](https://github.com/heygen-com/hyperframes) · [Remotion](https://github.com/remotion-dev/remotion)

All builds and view counts pulled on December 22, 2026

---

<sub>Archive note: the article was captured on 23 Dec 2026. Videos inside the quoted posts (the Claude Opus 5.6 launch video and Higgsfield's Meta Ads video) are linked, not stored. Embedded videos longer than 30 seconds are stored at 720p to keep the hub small; the rest at 1080p. The post had no replies from the author.</sub>
