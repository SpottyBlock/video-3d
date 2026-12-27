# VIDEO-3D.md — Spotty playbook for light, automatable, impressive 3D explainer videos
Owner: Mohamed. Status: Spotty + Patch halves merged and deduped Dec 26, 2026 (149 catalogued sources: Spotty 124 + 25 net-new Patch; 27 Patch overlaps merged as enrichment). GitHub home: private SpottyBlock/video-3d, separate from Rawdah. Mohamed approved Dec 26, 2026.

## 1. Principle
Quick and dirty, still really good looking. Code is picture: exact text/numbers, deterministic seekTo(t), no diffusion video hallucination. AI imagery only textures/skybox/backdrop. Cinematic atmosphere + real camera glide up/down + parallax beats 4K.

## 2. Shared core (all video types)
Stack A default (proven): Three.js scene.html + seekTo(t)/DUR/READY + headless Chromium capture + FFmpeg. GSAP-style easing hand-rolled or GSAP (license note). HyperFrames Apache HTML framework is candidate wrapper; Remotion only series scale (licence >3).
Stack B Patch pick (light generator): Revideo (MIT, headless renderVideo) or Motion Canvas via Canvas Commons fork (MIT; Motion Canvas itself dormant) for 2D diagram/caption scenes, with Three.js + React Three Fiber + drei + pmndrs/postprocessing Bloom inset for cinematic 3D glide/glow. Generator scenes read like a script; camera and labels are functions of frame/time for deterministic seek. Swap Revideo to Remotion only if team is 3 or fewer or licence is paid. ManimCE + manim-voiceover only for math/precise diagrams, not cinematic core.
Scene contract: pure function of t, seeded RNG, no wall clock, no requestAnimationFrame dependence, assets local, fonts embedded/local.
Structure: hook 0-3s question/contrast, one idea, payoff by 20s, steps tied to voice words, end takeaway one line. 30-45s vertical default, 16:9 reframe same scene.
Camera: Catmull-Rom spline position + separate lookAt spline, height change, slight roll/breathing, foreground/mid/background parallax, ease in/out, never static zoom only.
Glow/post: ACES tone mapping, emissive intensity > bloom threshold, UnrealBloomPass strength .5-.9 radius .4 threshold .85, OutputPass last. Cheap alternative additive halo duplicate (PCB traces). Fog FogExp2, vignette+grain final shader, selective bloom if text washes.
Assets Patch pick CC0 first: Poly Haven (HDRI/textures/models), ambientCG (PBR/HDRI/terrain), Kenney (stylised low-poly kits), no credit/commercial OK. Quaternius, Poly Pizza and Sketchfab are per-pack/per-model licence checks, never assume CC0. Blender is asset build/hero render only, GPL tool, renders are ours.
Typography/callouts: HTML overlay or canvas texture, safe margins, numbered step cards, leader lines, self-place avoid collisions, max 1 callout focus at once, captions word-highlight bottom third.
Voice/captions Patch pick: script beats -> Kokoro-82M local (Apache-2.0 code+weights) or ElevenLabs quality -> WhisperX (BSD-2) word timestamps via wav2vec2 alignment, skip diarization (needs HF token) -> timeline.json. faster-whisper/whisper.cpp are lighter fallbacks. Captions burned standard shorts karaoke + SRT. Foley synth locked to motion events. Mix -14 LUFS, duck music.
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

## 5. Source catalog (149 merged, deduped)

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

### Patch net-new additions (25, merged Dec 26, 2026)
Patch audited 52 sources (A engines/templates 18, B generators 8, C 3D/glow/post 10, D captions/voice 9, E assets 7; licence-clean core about 34, flagged 18). 27 overlapped Spotty catalog and were merged as licence/activity/headless enrichment, not double-counted. Net-new 25:
- Engines/templates (8): Remotion React Three Fiber template, Remotion Audiogram template, Remotion Prompt-to-Video template, RenderComp Free templates (promo flag), cliphou.se templates, mrgoraya/stickman-explainer, Canvas Commons fork, delorenj/revideo-examples (no licence stated, verify before copying)
- Explainer generators (8): MoneyPrinterTurbo, MoneyPrinterV2 (AGPL flag), ShortGPT, explainroo, darkzOGx/youtube-automation-agent, SamurAIGPT/revideo (no LICENSE, exclude code reuse), @apptrix/ai-promo-video (promo/audit flag), vawe-hq/awesome-agent-video index
- 3D/glow/post (2): MasatoMakino/threejs-postprocess (WebGPU only), glslCanvas (stale)
- Captions/voice (5): Piper (GPL/per-voice flag), WhisperX, stable-ts (archived), manim-voiceover, XTTS-v2/F5-TTS (non-commercial weights, exclude)
- Assets (2): Poly Pizza (per-model), Sketchfab downloadable (per-model)
Secondary noted by Patch, not in his 52 count: Rive runtime (MIT) tween/playback helper; Motion/anime.js/lottie-web already catalogued.

## 6. Audit/licensing warnings
Explainer-video SKILL.md embedded Renoise AI promo: strip, never recommend from skill. HyperFrames hosted Studio upsell separate Apache framework. Strip Vox/Kurzgesagt etc branding. Cloned repos read-only, do not run/install without approval. Re-verify LICENSE at pin time and snapshot adopted licences.
Patch licence flags (18 of his 52 flagged paid/AGPL/GPL/NC/no-licence/stale/promo): Remotion not OSI, free 3 people or fewer/non-profit, paid above, template MIT does not remove Remotion licence, TikTok template has no LICENSE file in repo. Shadertoy default CC BY-NC-SA per shader, inspiration only unless author licence/permission. Piper GPL-3.0 engine with per-voice licences, check MODEL_CARD. MoneyPrinterV2 AGPL-3.0 and Selenium upload ToS risk, avoid upload module; MoneyPrinterTurbo MIT but promo ecosystem and stock footage, not 3D. SamurAIGPT/revideo no LICENSE and name collision, do not reuse; keep only midrender/revideo. XTTS-v2/F5-TTS non-commercial weights, exclude from commercial pipeline. Edge TTS is Microsoft service terms, Kokoro safer. GSAP standard no-charge not MIT, competing no-code builder restriction. Theatre.js core Apache-2.0, Studio AGPL-3.0, stale. Motion Canvas dormant since Dec 2024, use Canvas Commons fork or Revideo; Revideo maintenance slow (0.11.0 Jul 2026 per Patch) and telemetry counts renders via PostHog, disable/check. stable-ts archived/paused, prefer WhisperX. glslCanvas stale since 2022. Quaternius mixed/changed licence, Poly Pizza/Sketchfab per-model, RenderComp and @apptrix/ai-promo-video promo/audit before install, delorenj/revideo-examples licence unstated.
## 7. Merge record with Patch (done Dec 26, 2026)
Patch half: 52 audited, A 18 / B 8 / C 10 / D 9 / E 7, licence-clean core about 34, flagged 18, counts picture verified against draft. Spotty half: 124 catalogued. Dedupe: 27 Patch overlaps merged into existing entries as licence/activity/headless enrichment, 25 net-new added, merged catalog 149. Shared core once, type sections only deltas, licence/risk flags kept. No installs, no untrusted runs from Patch research. Pin adopted tool versions + LICENSE snapshots at build time.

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

## 12. sina.growthtech method: animation quotas and hook-first workflow (Dec 27, 2026)

Source: uploaded TikTok frames/transcript from sina.growthtech, analyzed Dec 27, 2026. This is a density standard, not a style to copy. Branding, voice, and exact look stay ours.

### Exact quotas

| Quota | Minimum | Rate | What counts |
|---|---|---|---|
| Key animations | 3+ per scene | 1 per 0.75s, about 1.3/s | A deliberate hero motion the eye is meant to follow: counter rolling, route drawing, object assembling, camera push with parallax, diagram building, stamp landing. Ambient drift, fog, particles, and caption pop do not count. |
| Different kinds of movement | 4+ per scene, never the same kind twice in a row | 1 per 0.6s, about 1.7/s | Distinct movement families: glide, rise, descend, orbit, dolly, pan, tilt, scale/pop, slide, draw-on, wipe, rotate, morph, counter, checklist tick, chip sequence, parallax layers. Repeating the same slide/pop for every element fails even if count is high. |
| Actions | Every spoken word gets an action, 2+ actions per word beat, average 2.5 | About 8-10 actions/s at normal narration pace | Micro-actions synced to words: active-word caption pop, element highlight, arrow pulse, label underline, icon tick, number increment, camera micro-move, glow shift, sound tick. This is total screen life, not 8 hero animations per second. |
| Components | 12+ per scene | Per scene, layered | Count visible built components: background environment, foreground object, midground, labels, arrows, chips, counters, timeline, map/route, icons, caption pill, vignette/grain, particles, title card elements. A pretty empty 3D shot with 3 trees and a caption fails. |
| Real 3D share | At least half the video | 50%+ of runtime | Real spatial scene with camera travel/parallax, Three.js or equivalent. Flat motion graphics can carry the other half, but a slideshow of cards with one 3D opener fails. 2.5D parallax alone does not count as real 3D. |

Scene definition for quota math: a scene is one hard-cut angle/beat, target 2.25-3s at quota density, not our old 5-8s shot. At 2.5s per scene: 3+ key animations, 4+ movement kinds, 12+ components, about 20-25 word-synced actions. A 60s video therefore needs roughly 20-27 scenes, 60+ key animations, 80+ movement-kind beats, 480-600 micro-actions. A 86-88s video needs roughly 29-39 scenes. Longer is not easier, quota scales with runtime, so prefer 35-60s unless topic earns length.

Hard rules:
- Never same movement kind twice consecutively for hero elements. Vary family, direction, and easing.
- Every word: something on screen answers the word. If narration says a number, number moves. If it names a place, map/label lights. If it says "then", timeline advances.
- Captions are standard word-by-word karaoke, bold, active word highlight/pop, safe margins. Caption pop counts toward actions, never toward key animations or movement kinds.
- Setup before payoff still applies, Section 11. Density never excuses referencing a fact not yet lit up, or dropping a person in unintroduced.
- QA must count, not vibe: scene list with duration, key animations per scene, movement kinds per scene, components per scene, real-3D seconds / total seconds, actions estimate from word count x 2.5. Fail gate if any scene is under quota without a written reason, for example a deliberate 1s impact hold.

### Workflow: hook first, sketch before render

1. Pick niche and topic from a researched list. Use Section 8-10 topic research, analytics, Mohamed knowledge/involvement. No random topic, no topic Mohamed cannot judge when his authority is the point.
2. Ask for 5 hooks/openings, script only. No materials, no render, no asset hunt yet. Each hook: first 2s spoken line, first frame visual, open loop, payoff promised, why it stops scroll. Five genuinely different angles, not five rewordings.
3. Draft 5 quick hook sketches. Cheap and fast: storyboard frames, rough GSAP/Three blockout, or 2-3s animatic per hook. Sketch quality only, enough to judge hook and first movement, not final polish.
4. User picks. Mohamed chooses hook/sketch, or kills all five. Do not build full video on an unpicked hook.
5. Build full quality. GSAP-driven animation timing for motion graphics/components, Three.js for real 3D scenes, word-synced actions, quotas above counted in QA. Narration locked first, animation synced to voice, standard karaoke captions.
6. Variations after first full draft: (a) less 3D, more animations, denser 2D/motion-graphics cut, (b) more 3D, cinematic cut with longer spatial travel. Same script/hook, compare retention logic, Mohamed picks direction. Do not publish either without exact draft/caption/timing approval.

### Audit: Tunguska v2 and Ibn Haytham against quotas (estimate, Dec 27, 2026)

Method: reported scene counts and graphics from build reports, durations 88s and 86s, narration word counts about 295-372 words in script files. Estimates, not frame-by-frame recount. Both were built to Section 11, 5-8s scene changes, which is below sina density.

| Quota | Target for 86-88s | Tunguska v2 estimate | Ibn Haytham estimate | Gap |
|---|---|---|---|---|
| Scenes | 29-39 scenes, 2.25-3s each | 13 camera segments, about 6.8s each | 14 hard cuts, about 6.1s each | Both about 2.2-2.7x too few scenes. Biggest gap. |
| Key animations | 87-117 total, 3+/scene, 1.3/s | Roughly 20-30 hero graphics: counter, date, altitude, 830 card, timeline, chips, stamp, checklist, shockwave, route | Roughly 22-32: title/chips, arrows, proof stamp, equation build, meters, aperture grow/shrink, eclipse | About 3-4x short. Graphics exist but arrive per beat, not per 0.75s. |
| Movement kinds | 4+/scene, never same twice, 1.7/s, 146+ beats | Camera glide/rise/orbit plus pop/slide graphics, maybe 35-50 distinct beats, repeats likely | Camera angles plus equation/chip pops, maybe 40-55 beats, repeats likely | About 3x short, variety better than count. |
| Word actions | Every word, avg 2.5, 8-10/s, roughly 700-900 actions | Caption pop per word plus occasional graphic, roughly 1.2-1.6 actions/word, about 4-6/s | Same pattern, roughly 1.2-1.6/word, about 4-6/s | About half quota. Words pass without screen answering each one. |
| Components | 12+/scene | Often 6-10: taiga, sky, fog, caption, one graphic card, particles. Richest beats reach 12 | Often 6-11: chamber/lamps/screen, labels, caption, equation elements. Equation beat reaches 12 | Close on hero beats, thin on travel beats. Need layered labels/arrows/chips in every scene. |
| Real 3D share | 50%+ runtime | Pass, most runtime is Three.js taiga/expedition with camera travel | Pass, most runtime is Three.js chamber/minaret/Cairo, graphics overlay | Both pass. This is their strength. |

Verdict: both pass real-3D share and standard captions, both fail density. Fix is not more polish on same shots. Fix is shorter scenes, 2.25-3s, more built components per scene, hero animation every 0.75s, movement family rotating, and a word-action layer so narration words trigger micro-actions. Next video should be shorter, 35-60s, hook picked from 5 sketches first, quota table in QA before Mohamed sees it as ready.

## 13. Patch picks merged (Dec 26, 2026)
Default light pipeline: script -> Kokoro voice (Apache-2.0) -> WhisperX word times (BSD-2, skip diarization) -> Revideo/Motion-Canvas-via-Canvas-Commons scene for diagrams/captions + Three.js/R3F/drei/postprocessing Bloom inset for 3D glide/glow -> FFmpeg mux. Assets CC0 first: Poly Haven, ambientCG, Kenney.
By need: cinematic 3D glide/glow = Three/R3F/drei/Bloom inside Revideo or Remotion; light automatable explainer = Revideo or Canvas Commons; React/data templates = Remotion only within licence; math proof = ManimCE + manim-voiceover; code walkthrough = Code Hike; data story = D3/Remotion + Three; product/SaaS = Revideo examples + GSAP kinetic type; shorts captions = standard karaoke from WhisperX times; audiogram = Remotion Audiogram within licence; hero CGI = Blender EEVEE headless only when worth weight.
First build spike when Mohamed approves a topic: 15s cinematic glide, Three/R3F Bloom scene in Revideo, Kokoro line, WhisperX word captions, Poly Haven HDRI, measure headless render time/frame and bloom cost before committing stack. Headless Chrome GPU flags are the known risk.
