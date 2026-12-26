# VIDEO-3D.md — Spotty playbook for light, automatable, impressive 3D explainer videos
Owner: Mohamed. Status: draft playbook, merge Patch half, dedupe. GitHub home: private SpottyBlock/video-3d, separate from Rawdah. Mohamed approved Dec 26, 2026.

## 1. Principle
Quick and dirty, still really good looking. Code is picture: exact text/numbers, deterministic seekTo(t), no diffusion video hallucination. AI imagery only textures/skybox/backdrop. Cinematic atmosphere + real camera glide up/down + parallax beats 4K.

## 2. Shared core (all video types)
Stack A default: Three.js scene.html + seekTo(t)/DUR/READY + headless Chromium capture + FFmpeg. GSAP-style easing hand-rolled or GSAP (license note). HyperFrames Apache HTML framework is candidate wrapper; Remotion only series scale (licence >3).
Scene contract: pure function of t, seeded RNG, no wall clock, no requestAnimationFrame dependence, assets local, fonts embedded/local.
Structure: hook 0-3s question/contrast, one idea, payoff by 20s, steps tied to voice words, end takeaway one line. 30-45s vertical default, 16:9 reframe same scene.
Camera: Catmull-Rom spline position + separate lookAt spline, height change, slight roll/breathing, foreground/mid/background parallax, ease in/out, never static zoom only.
Glow/post: ACES tone mapping, emissive intensity > bloom threshold, UnrealBloomPass strength .5-.9 radius .4 threshold .85, OutputPass last. Cheap alternative additive halo duplicate (PCB traces). Fog FogExp2, vignette+grain final shader, selective bloom if text washes.
Typography/callouts: HTML overlay or canvas texture, safe margins, numbered step cards, leader lines, self-place avoid collisions, max 1 callout focus at once, captions word-highlight bottom third.
Voice/captions: script beats -> Kokoro local or ElevenLabs -> faster-whisper word times -> timeline.json. Captions burned + SRT. Foley synth locked to motion events. Mix -14 LUFS, duck music.
Render: stills first at beats, contact sheet, then frames pipe ffmpeg libx264 crf18 preset medium, aac, faststart. QA blackdetect/freezedetect, loudness, label overlap, Arabic shaping if any.
Mistakes: installing agent SKILL.md blind (promo/injection), copying channel branding, Shadertoy license, Remotion/GSAP license, heavy post on software WebGL, text too small, camera moves before voice cue, glow washing labels, non-deterministic Math.random/Date.now.

## 3. By video type
### A. How technology works / machine (GPU, watch, engine)
Parts-tree first, true ratios, master variable, exploded/cutaway/highlight, callouts. Steal paperwork + TheThas hook/PBR + ink outline option.
### B. GPU explainer test (first build)
30s vertical. Hook: '8.3M pixels. 16ms. How?' Glowing die rises, PCB traces route in (Manhattan drawRange+halo), VRAM chips flood lanes, thousands shader cores instanced grid ignite in warps of 32, triangles rasterize to pixel grid, frame locks, speed ramp real time, end 'Not one genius. An army.' Camera low glide over PCB -> rise over die -> dive into core grid -> pull back card+monitor. InstancedMesh cores, emissive cyan/gold, bloom selective, particles data flow.
### C. Science/space/GPS
Globe/atmosphere, orbit rise, signal spheres intersect, diagram geometry, dive back. Siberia atmosphere skills.
### D. Data/scale (Vox style)
3D bars/skyscraper scale, map, counters exact, camera orbit, labels.
### E. Math/diagram
Manim/Motion Canvas/Revideo 2D segment composited, or Three lines/graphs.
### F. Product/SaaS launch
Device showcase, UI texture, exploded hardware, HUD cascade.
### G. Cinematic tour (Siberia)
Terrain/forest/tundra, fog/godrays/snow, spline tour, no callouts.
### H. Shorts comedy engineering
0-3 hook, cutaway, joke beat, SFX, captions big.

## 4. Templates
GPU above. GPS: street->orbit satellites trilateration->dot lock. Watch: escapement tick master variable, exploded layers, step cards. Each template: beats table time/voice/camera/parts/callout/SFX before code.

## 5. Source catalog (124, deduped)

### Core render frameworks (18)
- heygen-com/hyperframes
- remotion-dev/remotion
- remotion-dev/skills
- midrender/revideo
- motion-canvas/motion-canvas
- ManimCommunity/manim
- 3b1b/manim
- Zulko/moviepy
- Zulko/moviepy (v2)
- editly/editly
- movis (Python layer video)
- moviego (Go)
- fframes
- OpenFilm
- html-video
- voidforall/awesome-video-as-code
- Supersynergy/awesome-ai-video-editing
- JairoTorregrosa/jaiskills awesome-libs

### 3D explainer templates/skills (19)
- doorlessai/explainer-video
- kaomei/explainer-video (origin)
- Yunuzz/paperwork
- Moh4696/inkworks-skill
- Cryburn/ink3d-shorts
- TheThas007/3d-animation-threejs-gsap
- brent257nero-a11y/3d-explainer-studio
- haiderfarooq3/maker-bench
- yucOx/yuxor-3d-v3
- fahniazz/claude-shorts-skills
- mromidev/claude-animated-shorts
- isaiahbjork/voicecut
- nathanaelhub/reelkit
- SimplyVisio/remotion-kokoro-lab
- gyoridavid/short-video-maker
- brainrot.js
- SwiftClip
- remotion-transitions
- remotion-superpowers

### Three.js / R3F / post (19)
- mrdoob/three.js
- pmndrs/react-three-fiber
- pmndrs/drei
- pmndrs/postprocessing
- pmndrs/react-postprocessing
- pmndrs/react-three-examples
- three-stdlib
- CloudAI-X/threejs-skills
- afovea/game-dev-skills threejs-postprocessing
- VJDiPaola/skill-forge 3d-bloom-scene
- AxiomeCG/awesome-threejs
- NzJulien/awesome-threejs
- Pico-Developer/awesome-webxr-development
- N8AO (SSAO)
- three.js realism-effects
- lamina (layer shader)
- three-pivot-controls
- img2threejs
- morph-hero

### Motion/tween/diagram (13)
- greensock/GSAP
- juliangarnier/anime
- motiondivision/motion
- theatre-js/theatre
- airbnb/lottie-web
- konvajs/konva
- two.js
- code-hike/codehike
- d3/d3
- observablehq/plot
- apache/echarts
- chartjs/Chart.js
- visx (airbnb)

### Shader/particles/glow (12)
- Shadertoy (techniques, check per-shader license)
- Book of Shaders
- gokayfem/shader-skills
- inspirnathan glow shader tutorial
- pmndrs examples godrays/bloom/dof
- three addons UnrealBloomPass
- three addons OutlinePass
- three addons BokehPass
- three addons FilmPass
- WebDevPuneet PCB trace demo
- CodePen selective bloom pens
- Niccolo Fanton WebGL demos

### Voice/captions/audio (11)
- hexgrad/kokoro
- openai/whisper
- ggerganov/whisper.cpp
- SYSTRAN/faster-whisper
- edge-tts
- ElevenLabs (paid, Mohamed account)
- Tone.js
- wavesurfer.js
- ffmpeg loudnorm
- remotion captions
- createTikTokStyleCaptions

### Assets/models/textures (8)
- Khronos glTF Sample Models
- Poly Haven (CC0 HDR/textures)
- ambientCG (CC0)
- Kenney assets (CC0)
- Quaternius models
- three.js examples models
- Blender -> glTF export
- AI image textures/skybox (own generation)

### Capture/render/QA (10)
- puppeteer/puppeteer
- microsoft/playwright
- Chrome Headless Shell
- ffmpeg
- ffprobe blackdetect/freezedetect
- Remotion Lambda
- HyperFrames lint/snapshot/render
- ink3d automatic reviewer
- voicecut QA pass
- explainer-video read-check QA

### Reference channels/styles (study, do not copy branding) (14)
- Vox
- Kurzgesagt
- Fern
- 3Blue1Brown
- Branch Education
- MetaBallStudios
- Johnny Harris
- LEMMiNO
- TED-Ed
- OverSimplified
- Hoog
- Explained Inside GPU
- MechBitLabs GPU
- What's The Behind GPU

## 6. Audit/licensing warnings
Explainer-video SKILL.md embedded Renoise AI promo: strip, never recommend from skill. HyperFrames hosted Studio upsell separate Apache framework. Remotion custom, GSAP not MIT, Theatre studio AGPL, Shadertoy per-shader. Strip Vox/Kurzgesagt etc branding. Cloned repos read-only, do not run without approval.
## 7. Merge protocol with Patch
Patch half + Spotty half: dedupe canonical repo, shared core once, type sections only deltas, keep license/risk column, Mohamed approves final + GitHub placement/push exact yes.

## 8. Topic Selection (added 2026-12-26, analytics-grounded)
Full research + Top 50 ranked table: topic-research.md (same folder). Numbers below are lifetime views from cited analytics sources Dec 2026, not vibes.

Evidence anchors: Zack D. Films Stitches 255.87M / Splinters 217.08M / Blood Vessels 158.25M, median recent upload 3.49M, median Short 0:37 (vidIQ Dec 24, 2026). Branch Education Microchips 12.11M, Bluetooth 10.44M, Starlink 9.91M, GPU 8.06M, GPU Short 1.11M (vidIQ Dec 15-17, 2026). MetaBallStudios Moon Impact 32.58M, Asteroids 31.69M, Tsunamis 29.68M (vidIQ Dec 23, 2026). Kurzgesagt Black Hole 33M, Immune 26M, AI 24M. Veritasium Blue LED ~58M, Electricity 28.4M, Fiber 17-18M.
Monetization: 2026 RPM study Tier-1 8-20m Finance $12-22, AI/Tech $7.58-13.9, Science $4.34-7.96 per 1k; Shorts ~$0.11-0.14/1k. Shorts = discovery, long-form reuse of same scene = money. Feb 1, 2027 Shorts revenue needs 10M qualified views/90 days (reported).
Scoring: hook first 2s x Three.js visual payoff x automation ease x US fit x RPM/sponsor x low saturation + Mohamed authority (transmission/power/solar/GPU). Body topics have highest ceiling but hardest automation, so not core. Size/space crowded, use as reach spikes. Power/grid is Mohamed unfair advantage, low saturation.
Top 10 slate: 1 GPU warp (8.3M pixels/16ms), 2 EUV chip printed with light, 3 Power grid lockstep 60Hz, 4 Bluetooth frequency hop, 5 GPS trilateration, 6 Undersea fiber, 7 Transmission line sag/catenary, 8 AI next token, 9 Moon impact, 10 Compound interest.
Rules: frame 1 moving, odd fact stated first sentence, open on object-in-use/body/hand not object alone, 30-37s Short, payoff by 20s, US units/examples, winners expanded to 8-12m long-form. Never copy Zack D/Branch/Kurzgesagt branding/look.

## 9. Industry lane (Mohamed preference, Dec 26, 2026)
Mohamed does not know GPU topics, prefers industry. Full Top 30 + analytics: topic-research.md Industry lane.
Ratings honest: incumbents Practical Engineering 4.86M subs median recent long-form 1.30M, transmission towers 2.1M in about a month; Wendover 4.92M median 1.24M, ocean shipping 4.7M, shortages/Amazon shipping 7.8M, natural gas logistics 2.0-2.42M; Half as Interesting median 390K; Real Engineering median 774K mixed. Industry ceiling far below body Shorts 158-256M and Branch chip/GPU 8-12M, but steadier median, evergreen, sponsor fit, Mohamed authority in transmission/power. New channel expect thousands to low hundreds of thousands first, not incumbent median.
First slate: how electricity gets to house, tower shapes read voltage, sulfur yellow mountains, container crane twistlock, one barrel crude, LNG shrinks 600x. Mohamed expert reviewer for grid, topic pick + final approve only for shipping/oil/gas, Spotty researches primary sources.

## 10. Environmental lane + mixed account (Dec 26, 2026)
Full Top 30 + analytics: topic-research.md Environmental lane. Siberia/Yakutia scene is an asset library, taiga, tundra, frozen river, Lena pillars, aurora, snow, fog, camera spline, not a standalone tour promise. Pure tour median weak, Nature Relaxation median 6.1K, science Short median 30.3K, mechanism hook required frame 1.
Ratings honest: dedicated climate/geography typical 46K-440K, MinuteEarth typical long 440K, Atlas Pro 145K, Our Changing Climate 46K, vs industry Practical Engineering median 1.30M. Realistic new channel median 50-250K after traction, breakout 500K-2M, rare 3M+. Outliers NOVA permafrost sinkholes 11.58M, AsapSCIENCE AMOC 2.56M Nov-Dec 2026, Vox Thwaites 5.73M, MinuteEarth rivers curve 9.4M. Money better than views: science RPM median $10.22 directional, sponsor CPM $20-35, Shorts discovery only.
Mixed account yes, one promise how planet and systems built on it work, pillars industry, earth, everyday mechanism, same grammar/hook/payoff, Shorts 25-40%, long-form revenue, tour as B-roll/cold open. Political risk managed physical geography first, consensus sources, uncertainty stated, no lecture.
First slate: Siberia exploding ground, Batagaika crater, Lena Pillars, aurora shield, frozen lake methane, rivers curve. Mohamed pick + approve only.

## 11. Narrative, motion graphics, captions (Mohamed critique, Tunguska v1, Dec 26 2026)
Setup before payoff, always. Never ask a question using a fact the viewer has not been given yet. Wrong: "Why did it take 19 years?" before establishing it took 19 years. Right: state the fact with a graphic (1908 -> 1927 = 19 years timeline filling), then ask why. Every number, date, name, and claim gets lit up on screen when first introduced, then can be referenced.
Introduce people properly: name card, role, date, what they want, before they act. Kulik = Russian mineralogist hunting the meteorite, 1921 failed, Evenki guides = reindeer herders who knew the land, 1927 led him in. No anonymous figures doing unexplained things.
Screen always moving: hard scene change or new angle every 5-8s, camera glide/rise/descend/orbit within each shot, facts moving back and forth as motion graphics, counters, timeline bars, altitude meters, chips popping in sequence, stamps, checklists ticking, route progress. No long single-angle drift.
Captions standard shorts style, never basic subtitle bar: word-by-word karaoke, bold sans, 3-4 words per chunk, active word gold highlight + pop scale, thick black stroke, soft pill, centre lower third inside safe margins, synced to voice.
Voice energy: a bit of excitement, short punchy sentences, emphasis on numbers/names, not flat documentary drone. Script beats table must show setup line before every payoff/question line.
