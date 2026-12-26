# Heartlight Isle 💡💗

**Turn your love story into a pixel-art island game.**

Send your photos, tell your story, and the one you love explores a sunset island in detailed pixel art, finds your memories hidden at glowing spots under a growing constellation, collects hearts, solves the lanterns’ order — and reads your letter at the top of the lighthouse.

▶ **Play / create:** https://ludwil-agent.github.io/heartlight-isle/

![Heartlight Isle home](docs/gallery-1270x760.png)
![Exploring the island](docs/game.png)

## How it works

1. **The couple** — names and the day the story began (the ending shows your days together).
2. **Detailed pixel-art characters** — confirm female or male, upload a photo, and the **transformation engine** reads its skin, hair and outfit colors in your browser, dressing an original pixel-art sprite beside a detailed pixel portrait: rich multi-step shading, dark outline, wavy hair with strand highlights, clothing folds (long wavy hair, raglan top and wide jeans with gold hoops / messy hair, hoodie and backpack), front/back/side views and walk animation. Fine-tune skin, hair, eye color and outfit anytime. Nothing is uploaded anywhere.
3. **Memories** — up to 8 milestones, each with photo, date and story, hidden at glowing spots on the island.
4. **The lighthouse letter** — the final treasure, delivered when the island is complete. Choose the ending: the letter, a proposal 💍, or vows renewed 💞.

The whole story travels **inside the gift link** (photos are compressed in the browser), with a **QR code** to print on a card, a board or a mug. No account, no server, no cost.

## The game

- Explorable pixel-art island (Three.js HD-2D style, original scene in code): chunky pixel-rendered island with rich colors, sunset that deepens into a starry dusk as you progress, deep animated sea, striped lighthouse with a rotating beam, blossom trees, a pier with a little boat, distant islands, fireflies and falling petals
- Detailed pixel-art sprites (44×60, drawn in code) with front/back/side views, walk frames and a wave; your partner waits by the lighthouse, waving
- Move with WASD / arrow keys or the touch joystick; interact with `E` or the 💗 button
- Quests with a little challenge: find every memory 📸 (each lights a star in your heart-shaped constellation ✨), collect 5 hearts 💗, light the 3 lanterns 🏮 in the fireflies’ order (the clue stone 🌙 → ⭐ → 💗 helps)
- A lookout telescope 🔭 to revisit found memories, petal rain on big moments, and a chosen ending: letter, proposal or renewed vows
- Richer synthesized music — warm pads, melody and soft bass — with mute 🎵
- Honest 2D fallback if a device cannot run WebGL 3D
- English 🇺🇸 by default, Português 🇧🇷 and Español 🇪🇸 one tap away
- A fictional demo couple (Alex & Maya) is ready to play instantly

## The transformation prompt

The engine's specification, stored verbatim in the code (`TRANSFORM_PROMPT`) and shown in the creator:

> Transform the attached character into a high-quality 3D Disney-style character while STRICTLY preserving the original face identity.
> Maintain the same facial structure, bone proportions, eye shape, nose size, lip shape, jawline, cheekbones, skin tone, facial symmetry, and unique facial details from the original image.
> No face redesign, no beautification, no generic Disney face — the character must be instantly recognizable as the same person, only translated into a Disney/Pixar 3D style.
> Style inspired by modern Disney & Pixar animation — soft rounded geometry, expressive eyes (same shape and distance), smooth cinematic skin shading, subtle stylization without distortion.
> Rendered in cinematic 3D, global illumination, soft studio lighting, shallow depth of field, ultra-clean textures, premium feature-film quality (Pixar / Disney level).
> Background: neutral studio or soft pastel gradient.
> Ultra-high resolution, sharp focus, professional animation-movie render.

## Honest limits

- Photos make the link longer; very photo-heavy stories can exceed what some chat apps accept — the app warns you, and removing a photo or two fixes it. The QR code is generated in the browser for links up to a safe size.
- The transformation engine today runs **free in the browser**: it reads the photo's colors and dresses the pixel-art character — similar in style and colors, not an identical AI portrait. The owner's exact transformation prompt is stored in the code and shown in the creator; with the owner's own image-AI key (optional field, off by default, nothing sent anywhere today) that prompt can run for real in a future version.
- Everything runs locally in the browser; whoever has the link can play that island, so send it only to your person. 💌

## Tech

`index.html` plus vendored `three.min.js` (Three.js r128, MIT) and `qrcode.min.js` — no CDN dependency, so the gift link keeps working. WebAudio music, story encoded in the URL hash. Self-test with `?test=1` (48 checks: i18n parity, link/ending roundtrip, simulated clicks through demo → clue stone → lookout → memory/star → heart → lantern order puzzle → lighthouse → letter → proposal ending → share link, plus detailed pixel-art sprites/portrait (color and fill counts, views and walk frames differ, nearest-neighbor textures in the 3D island) and the photo transformation engine reading a synthetic portrait's skin/hair/outfit colors; `?test=1&mode=2d` covers the 2D fallback, 42 checks).

## License & brand

Code: [PolyForm Noncommercial 1.0.0](LICENSE) — study, test and share for noncommercial purposes; commercial use needs the owner's permission. Name and branding: see [NOTICE.md](NOTICE.md). Want to license it or partner up? Open an issue — that conversation is very welcome. 💚
