# code-animation 1.12 (Claude skill)

A whole video studio in one Claude skill. Give Claude a topic, a script, a voiceover, your own footage or a reference video — it asks one question (aspect ratio) and returns a finished, professionally edited MP4.

- **Style presets**: add one after the skill name, or just describe the edit and the right one is picked: `@hyperreal` (anything that must look filmed: luxury products, cars, people, cities, science), `@cinematic` (short directed films, horror, 3D worlds), `@motion` (agency-level motion graphics with liquid glass for apps, brands, stats and logos), `@talkinghead` (edits your own clip), `@board` (narrated board films synced to your voiceover), `@code` (a cute clay 3D mascot acts out your voiceover), `@holographic` (sci-fi HUD explainers), `@promo`, `@explainer`
- Cinematic 3D worlds made in code (oceans, deserts, cities, people, animals, vehicles, weather)
- Real stock footage, music and sound effects from free libraries, safety-checked, with an automatic credits list
- Talking-head edits: jump cuts, word-by-word captions, punch-ins, lower thirds, b-roll
- Match a reference video's pacing, camera moves and colour
- Web-style motion graphics, glass UI, before/after grades, beat-synced cuts, auto audio mix
- **New in 1.3 — studio stack:** Blender Cycles hero shots (viruses, neurons, scanned human close-ups, Mantaflow water, product vials, planets, creatures in fog), Remotion transparent overlays, Manim timelines, Three.js/GSAP particle scenes, Kokoro narration in many languages including Hindi, key-free media from Mixkit, Poly Haven and CC0 sound libraries, and a layered pro mix
- **New in 1.12: `@motion` in real 3D.** Liquid glass that bends and frosts what is behind it and melts together like drops, thick glossy cards, phones with working screens, a solid 3D pointer, letters in space and a travelling camera. Any card, screen or logo can break into particles and rebuild as the next one; fly through tunnels of light; true motion blur. Every size, English and Hindi. Made for Claude Opus 5.6.
- **New in 1.11: clearer presets, premium `@motion`, sharper `@talkinghead`:** `@premium` and `@blender` are now looks inside `@hyperreal` (the old names still work). `@motion` has a new engine: shapes that turn into other shapes, letter-by-letter type, working prompt bars, phone and browser mock-ups, charts, glass, logo drawing, beat-synced transitions, motion blur, Hindi text, and sound made in code. `@talkinghead` finds false starts and repeated lines, follows the face, adds missing camera moves and sounds, checks the edit and shows finished frames before rendering, and can export transparent captions for CapCut or Premiere.
- **New in 1.10 — directed films in `@cinematic`:** give one idea and get a short film with planned movement, light, camera, sound and words. A light and a lens that follow the story, close-up people with hair, cloth and hands, all sound made in code, a horror and thriller recipe (`@horror`), and an automatic review that catches mistakes before the render. Setup also works on newer npm versions.
- **New in 1.9 — `@code`:** clay-toy character reels. A cute 3D mascot acts out your voiceover with clay props (gift box, sign boards, typed code, code lines, a self-drawing graph, a giant keycap, tile walls, speech bubbles, bursts), a dark studio that turns into a warm cream studio, word-by-word captions with coloured key words and sound effects on every action. Uses your GPU automatically on your own computer.
- **New in 1.8 — cloud talking-head studio:** `@talkinghead` now edits your raw talking clip fully in the chat: cut to your words, depth cut-out or studio-blur background, 3-colour kinetic typography, liquid-glass widgets, a glass coil, particle reveals, and your own logos, app screenshots and recordings shown exactly on the word you say, with SFX on every beat and a -14 LUFS mix.
- **New in 1.7 — real-world assets, real movement, adaptive light:** a built-in library of free CC0 HDRI skies, scanned PBR textures and scanned 3D models (Poly Haven, ambientCG, Smithsonian), fetched and credited automatically with nothing to install; 2,500 motion-capture moves (walk, run, jump, dance, sit, fight, climb) retargeted onto any rigged character; and light that adapts to each shot's mood, so daylight, product and explainer videos stay bright and clean while night stays night
- **New in 1.6 — `@hyperreal`:** game-cinematic realism in Blender Cycles: cars with real bodies, wheel arches, rims, glass and lights; rigged humans with faces, hands and hair walking at real speed; rainy neon cities, mountain roads, landmarks, animals; cinematic or studio light, haze, fog glow, depth of field and motion blur. Use AI-generated 3D models (credits, only with your OK) or free code-built models, or render both for a side-by-side comparison. Presets are now organised as a router: every preset opens with the same at-a-glance card (use when, inputs, engine, ratio, render time, credits)
- **New in 1.5 — `@board`:** narrated documentary-style board films: one continuous camera over a board of your photos, footage or 3D renders, a spotlight on each line's hero, labels and counters that land on the spoken word, red string, word-by-word captions and four looks (night, wall, paper, studio). Attach your own voiceover and the whole film is cut to it; no voiceover → an open-source narrator reads your script
- **New in 1.4 — `@premium`:** luxury commercial 3D path-traced in Blender Cycles — glass & liquid perfume turntables with light sweeps, chrome and gold, jelly type for any word, strand fur with wind simulation, golden-hour rooms with god-rays, clay/wire render breakdowns — plus 30 copy-paste prompts

**This repo is locked.** The engine is encrypted and needs a personal license key.

## Get a key
Buy lifetime access on the Ritik – Projects & Workflows website. Your key appears in your Library after payment.

## Install
In Claude, send:
> Save the skill from github.com/Ritiknayak2007/code-animation — my license key is CA-XXXXX-XXXXX-XXXXX-XXXXX

Tap **Save** on the card that appears, then type `/code-animation` whenever you want a video — or pick a style: `/code-animation @holographic a 45-second explainer about my app`.

Updates install automatically: every run downloads the newest version.

## Requirements
Claude app (Pro and above) with code execution on, or Claude Code. Turn on network access (Settings → Capabilities) so the skill can fetch stock media; without it, everything is built in code. Rendering runs in software: a 60-second film takes roughly 15–75 minutes. `@blender`, `@premium` and `@hyperreal` shots render in Blender Cycles and add about 2–3 hours on a CPU-only machine (much faster on a computer with an NVIDIA GPU).
