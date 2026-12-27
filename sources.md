# Deep scrape: light automatable impressive 3D explainer video
2026-12-26. Beyond github-3d-video-repos.md. Sources catalogued: 149 merged (Spotty 124 + Patch 25 net-new; Patch audited 52, 27 overlaps deduped as enrichment, not double-counted). Forks/aliases noted, not double counted as engines.

## Top new finds
1. **heygen-com/hyperframes** https://github.com/heygen-com/hyperframes Apache-2.0, HTML/CSS/JS seekable timelines, headless Chrome+FFmpeg, agent skills, lint/snapshot/render. Biggest miss in first report. Plain HTML beats React for agent authoring; no Remotion licence threshold. Audit skills, hosted Studio is commercial upsell, framework free.
2. **TheThas007/3d-animation-threejs-gsap** https://github.com/TheThas007/3d-animation-threejs-gsap MIT, Remotion+R3F vertical engineering shorts, 0-3s hook, PBR, bloom, ACES, frame-synced SFX. Direct GPU/how-it-works pattern. New Dec 2026.
3. **Cryburn/ink3d-shorts** https://github.com/Cryburn/ink3d-shorts/ MIT code, Remotion+Three, ink outline, voice-driven timing, word captions, automatic reviewer, mesh helpers lathe/rounded-box/tube/canvas texture.
4. **isaiahbjork/voicecut / nathanaelhub/reelkit** script->Kokoro voice->Whisper word timing->storyboard approval->render->QA fail gate. Steal QA + per-beat audio cache.
5. **voidforall/awesome-video-as-code** https://github.com/voidforall/awesome-video-as-code CC0 list + trailer itself HTML/GLSL headless. Re-scan source.
6. **CloudAI-X/threejs-skills / postprocessing guides** selective bloom, pass order Render->Bloom->SMAA->Output, emissive > threshold.
7. **PCB trace technique** Manhattan routing, drawRange reveal, additive halo duplicate = glow without bloom cost, chips power on as traces complete. Perfect GPU die.
8. **GPU reference format** (social explainers Dec 2026): hook pixels/frame, slow time, CPU few cores vs GPU thousands, VRAM lanes, warp 32, rasterizer triangles->pixels, speed ramp back to real time.

## Audit table (top)
| Repo | License | Headless | Voice/caption | Risk |
|---|---|---|---|---|
| hyperframes | Apache-2.0 | yes Chrome/FFmpeg | skills/captions | hosted upsell, many skills audit |
| explainer-video | MIT | yes | edge-tts/captions/Foley -14LUFS | SKILL.md Renoise AI promo/referral embedded, channel imitation |
| paperwork | MIT | puppeteer-core | synth SFX, no TTS core | new, skill installs dep |
| ink3d | MIT+Remotion lic | Remotion angle | word captions | Spanish code, new |
| TheThas007 | MIT+Remotion | Remotion | SFX ducking | viral playbook hype, 2K heavy |
| 3d-explainer-studio | MIT claimed | Remotion | Kokoro+Whisper | agent skill, installer downloads |
| voicecut/reelkit | MIT | Remotion/Playwright | Kokoro+Whisper | model downloads 100-350MB |
| remotion | custom | yes | captions pkg | >3 company paid |
| GSAP | standard free not MIT | n/a | n/a | no competing editor |
| Shadertoy shaders | per shader, often CC BY-NC-SA | GLSL | n/a | do not copy code blind |

No untrusted code run. Cloned read-only small MIT/CC0: paperwork, ink3d-shorts, 3d-animation-threejs-gsap, awesome-video-as-code into repos/. Execution-risk notice: do not run/install/build those clones without Mohamed approval.

## Best-of combined architecture
- Authoring: HyperFrames/plain HTML seekable OR own seekTo(t) (proven Siberia). Optional Remotion only for series scale.
- Templates/structure: explainer-video catalog taxonomy + read-check, strip branding/promo.
- Machine logic: paperwork parts-tree, one master variable, true ratios, step cards, self-placing callouts, cutaway/explode/highlight.
- Look: TheThas PBR/bloom/ACES + ink3d outline/shadow option + PCB additive halo cheap glow.
- Timing: voice first, Whisper word timestamps, cuts/camera on words (ink3d/voicecut/reelkit).
- Audio: Kokoro local free / ElevenLabs quality, synth Foley locked to motion (paperwork), loudnorm -14 LUFS social.
- QA: stills at beats, label collision check, black/freeze detect, loudness/dead-air, contact sheet. Fail render gate.
- Render: deterministic frame capture pipe FFmpeg, 810x1440 internal upscale if software WebGL slow, 1080x1920 final, 30fps (60 only if motion needs).

## Catalog by type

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


## Patch half merged (Dec 26, 2026)
Patch scope: Remotion/Motion Canvas/Manim/Revideo templates, explainer generators, shader/glow/post, captions/voice sync, assets. Method web search/read only, no installs, no untrusted runs, no push by Patch. Counts picture verified: 52 sources, A engines/templates 18, B generators 8, C 3D/glow/post 10, D captions/voice 9, E assets 7; licence-clean core about 34, flagged 18 (paid/AGPL/GPL/NC/no-licence/stale/promo).

Patch picks: Revideo (MIT) or Motion Canvas via Canvas Commons fork (MIT, Motion Canvas dormant) + Three.js/R3F/drei + pmndrs/postprocessing Bloom for cinematic glide/glow; Kokoro-82M (Apache-2.0) + WhisperX (BSD-2, skip diarization/HF token) for voice/captions; Poly Haven/ambientCG/Kenney CC0 assets first. Remotion only if team 3 or fewer or licence paid. ManimCE + manim-voiceover for math only. Blender EEVEE headless for hero CGI only.

Dedupe: 27 Patch entries overlapped Spotty catalog (Remotion, Motion Canvas, ManimCE, Revideo, HyperFrames, Three/R3F/drei/postprocessing, GSAP, Theatre, Shadertoy, Kokoro, faster-whisper, whisper.cpp, Edge TTS, Poly Haven, ambientCG, Kenney, Quaternius, Blender, SwiftClip, Code Hike, Remotion TikTok captions, Motion Canvas examples, Manim gallery, etc.) and were merged as licence/activity/headless enrichment. Net-new 25 added to VIDEO-3D.md Section 5: 8 engines/templates, 8 generators, 2 glow/post, 5 voice/captions, 2 assets. Merged total 149.

Licence flags to keep: Remotion paid above 3 people, template MIT does not remove it; Shadertoy CC BY-NC-SA per shader; Piper GPL/per-voice; MoneyPrinterV2 AGPL + upload ToS risk; SamurAIGPT/revideo no LICENSE, exclude; XTTS-v2/F5-TTS non-commercial weights, exclude; GSAP not MIT; Theatre Studio AGPL; Revideo slow maintenance + PostHog telemetry check; Motion Canvas dormant, Canvas Commons fork path; stable-ts archived; Quaternius/Poly Pizza/Sketchfab per-asset; RenderComp/@apptrix promo audit; delorenj/revideo-examples licence unstated. Re-verify LICENSE at pin time.
