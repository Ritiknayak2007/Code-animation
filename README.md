# code-animation 2.0 (Claude skill)

One line in, an agency-level film out. A Claude skill that directs, designs, animates and mixes finished MP4s in code.

Built around one question: **what does studio quality look like?** Every preset defines it with tests and numbers, and every film is measured before it reaches you.

| Preset | The result |
|---|---|
| `@cinematic` | a scene from a film |
| `@product` | a commercial for one object |
| `@motion` | premium motion graphics: liquid glass, cards, phones, particles |
| `@talkinghead` | your own clip, edited by an agency |
| `@explainer` | one idea made clear, with a voice |
| `@kinetic` | words that perform |
| `@character` | a small animated star |
| `@data` | a number you can feel |

- **A studio engine in code:** real camera and lenses, soft light, depth of field, motion blur, haze, and surfaces such as leather, metal, clay, stone and glass.
- **Cloud or desktop, same film.** It measures the machine and uses all of it: up to 15-second films in Claude's cloud chat, cleaner and longer on your computer, 4K masters with a graphics card.
- **Narration** in English and Hindi with word-exact timing, sound design made in code, nothing to license.
- Older preset names (`@hyperreal`, `@premium`, `@board`, `@code`, `@holographic`, `@promo` and more) still work and lead to the new ones.

**This repo is locked.** The engine is encrypted and needs a personal license key.

## Get a key
Buy lifetime access on the [Ritik – Projects & Workflows](https://ritik.ruxod.com) website. Your key appears in your Library after payment.

## Install
In Claude, send:
> Save the skill from github.com/Ritiknayak2007/code-animation — my license key is CA-XXXXX-XXXXX-XXXXX-XXXXX

Tap **Save** on the card that appears, then:
```
/code-animation @product a 9:16 ad for my cold-brew bottle (photo attached)
/code-animation @kinetic "Discipline is just remembering what you want"
/code-animation @talkinghead edit this clip for Instagram
```
Updates install automatically: every run downloads the newest version.

## Requirements
A Claude plan with code execution on, and network access allowed. On your own computer: Node 18+, Python 3.10+, Chrome or Edge; the rest installs itself. In the cloud, 10 seconds of 3D takes about 40-70 minutes to render; type and data films take minutes.
