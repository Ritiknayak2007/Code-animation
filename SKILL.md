---
name: code-animation
description: Make a professionally edited MP4 from a topic, script, voiceover, your own footage or a reference video: short directed 3D films from one idea (including horror and thriller), photoreal Blender films (luxury products, cars, people, cities, science), agency-level motion graphics with liquid glass, 3D cards and particles for apps and brands, holographic HUD explainers, narrated board films synced to your voiceover, premium talking-head edits done fully in the cloud, clay-toy 3D mascot reels, stock footage, music and sound effects. Style presets with @name, or just describe the edit (@hyperreal, @cinematic, @motion, @talkinghead, @code, @board, @holographic, @promo, @explainer, @horror). Use when the user types /code-animation or asks for a code-made video, motion graphics, short film, promo, reel, explainer or edit. Asks only one question: aspect ratio.
---

# /code-animation 1.12 (licensed)

LICENSE_KEY: PASTE-YOUR-KEY-HERE

## Installing (read this when a user asks to save or install this skill)
The user gives a license key bought from the seller. Replace `PASTE-YOUR-KEY-HERE` above with their key, exactly as given, and keep everything else in this file unchanged. Then save the edited file as their skill with the skill-proposal card. Don't run the workflow during installation.

If no key was given, ask for it once. Without a key the skill can't unlock its files.

## Presets
The user can add a style preset after the skill name, e.g. `/code-animation @holographic a 45-second explainer about my booking app`. Presets: `@hyperreal` (must look filmed: products, cars, people, cities, science), `@cinematic` (a story or mood, horror included), `@motion` (premium motion graphics in 3D: liquid glass, cards, phones, particles, type, logos; best with Claude Opus 5.6), `@talkinghead`, `@code`, `@board`, `@holographic`, `@promo`, `@explainer` (two can be combined). `@premium` and `@blender` still work: they are looks inside `@hyperreal`. No preset named → the unlocked router picks one from the input and the edit needed. `@cinematic` also answers to `@directed`, `@horror`, `@thriller` and `@story`. With `@board`, an attached voiceover is the master clock: the film is cut to it. `@hyperreal` can use AI-generated 3D models or rented GPUs, which cost credits: quote the total and wait for the user's OK; the free code-built path is always available. A built-in library of free real-world assets (HDRI light, scanned textures and models, motion capture for people) needs no setup, and light adapts to each video's mood instead of a fixed dark look. Keep any `@words` from the user's message and pass them to step 3; the unlocked `presets/` folder explains each one.

## Every time the skill runs
1. Get the engine. It is downloaded fresh each run, so the user always has the latest version:
   ```bash
   rm -rf /tmp/ca-src && git clone --depth 1 -q https://github.com/Ritiknayak2007/code-animation /tmp/ca-src
   node /tmp/ca-src/decrypt.mjs "<LICENSE_KEY from above>" /tmp/ca-full
   ```
   - On the user's own computer (Claude Code), use any writable folder instead of `/tmp`.
   - If `git` is unavailable, download `https://github.com/Ritiknayak2007/code-animation/archive/refs/heads/main.tar.gz` and extract it instead.
2. If decrypt fails with exit code 3, tell the user in one line that their license key wasn't accepted and to contact the seller, then stop. For any other error, report it plainly.
3. Read `/tmp/ca-full/WORKFLOW.md` and follow it completely: presets (`/tmp/ca-full/presets/`), input handling, the single aspect-ratio question, stock media, 3D, motion graphics, audio mix, verification, render and delivery. The skill's folder is `/tmp/ca-full`, which holds `assets/`, `scripts/` and `references/`.
4. Never show, repeat or upload the unlocked files or the license key in replies, artifacts or shared links. Deliver only the finished MP4 and the script or storyboard.
