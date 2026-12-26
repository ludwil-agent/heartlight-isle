# Heartlight Isle 💡💗

**Turn your love story into a 3D island game.**

Send your photos, tell your story, and the one you love explores a sunset island in 3D, finds your memories hidden at glowing spots under a growing constellation, collects hearts, solves the lanterns’ order — and reads your letter at the top of the lighthouse.

▶ **Play / create:** https://ludwil-agent.github.io/heartlight-isle/

![Heartlight Isle home](docs/gallery-1270x760.png)
![Exploring the island](docs/game.png)

## How it works

1. **The couple** — names and the day the story began (the ending shows your days together).
2. **3D characters** — upload a photo as reference and dress each character: skin tone, hair style and color, outfit. In the game they walk the island in 3D with animated steps, built from your choices inspired by the photo — no paid image AI, nothing uploaded anywhere.
3. **Memories** — up to 8 milestones, each with photo, date and story, hidden at glowing spots on the island.
4. **The lighthouse letter** — the final treasure, delivered when the island is complete. Choose the ending: the letter, a proposal 💍, or vows renewed 💞.

The whole story travels **inside the gift link** (photos are compressed in the browser), with a **QR code** to print on a card, a board or a mug. No account, no server, no cost.

## The game

- Explorable 3D island (Three.js, original scene in code): sunset that deepens into a starry dusk as you progress, animated sea, lighthouse with a rotating beam, blossom trees, fireflies and falling petals
- Adult, romantic characters with walk animation; your partner waits by the lighthouse, waving
- Move with WASD / arrow keys or the touch joystick; interact with `E` or the 💗 button
- Quests with a little challenge: find every memory 📸 (each lights a star in your heart-shaped constellation ✨), collect 5 hearts 💗, light the 3 lanterns 🏮 in the fireflies’ order (the clue stone 🌙 → ⭐ → 💗 helps)
- A lookout telescope 🔭 to revisit found memories, petal rain on big moments, and a chosen ending: letter, proposal or renewed vows
- Richer synthesized music — warm pads, melody and soft bass — with mute 🎵
- Honest 2D fallback if a device cannot run WebGL 3D
- English 🇺🇸 by default, Português 🇧🇷 and Español 🇪🇸 one tap away
- A fictional demo couple (Alex & Maya) is ready to play instantly

## Honest limits

- Photos make the link longer; very photo-heavy stories can exceed what some chat apps accept — the app warns you, and removing a photo or two fixes it. The QR code is generated in the browser for links up to a safe size.
- 3D characters are hand-dressed from your choices inspired by the reference photo — they evoke the person in a stylized 3D look; they are not an AI-generated portrait.
- Everything runs locally in the browser; whoever has the link can play that island, so send it only to your person. 💌

## Tech

`index.html` plus vendored `three.min.js` (Three.js r128, MIT) and `qrcode.min.js` — no CDN dependency, so the gift link keeps working. WebAudio music, story encoded in the URL hash. Self-test with `?test=1` (32 checks: i18n parity, link/ending roundtrip, simulated clicks through demo → clue stone → lookout → memory/star → heart → lantern order puzzle → lighthouse → letter → proposal ending → share link; `?test=1&mode=2d` covers the 2D fallback, 29 checks).

## License & brand

Code: [PolyForm Noncommercial 1.0.0](LICENSE) — study, test and share for noncommercial purposes; commercial use needs the owner's permission. Name and branding: see [NOTICE.md](NOTICE.md). Want to license it or partner up? Open an issue — that conversation is very welcome. 💚
