# Heartlight Isle 💡💗

**Turn your love story into a tiny island game.**

Send your photos, tell your story, and the one you love explores a sunset pixel island, finds your memories hidden at glowing spots, collects hearts, lights lanterns — and reads your letter at the top of the lighthouse.

▶ **Play / create:** https://ludwil-agent.github.io/heartlight-isle/

![Heartlight Isle home](docs/gallery-1270x760.png)
![Exploring the island](docs/game.png)

## How it works

1. **The couple** — names and the day the story began (the ending shows your days together).
2. **Pixel characters** — upload a photo as reference and dress each 64-bit character: skin tone, hair style and color, outfit. The character is built from your choices inspired by the photo, drawn in code — no paid image AI, nothing uploaded anywhere.
3. **Memories** — up to 8 milestones, each with photo, date and story, hidden at glowing spots on the island.
4. **The lighthouse letter** — the final treasure, delivered when the island is complete.

The whole story travels **inside the gift link** (photos are compressed in the browser), with a **QR code** to print on a card, a board or a mug. No account, no server, no cost.

## The game

- Explorable pixel island at sunset: beach, path, trees, flowers, fireflies, waves
- Move with WASD / arrow keys or the touch joystick; interact with `E` or the 💗 button
- Quests: find every memory 📸, collect 5 hearts 💗, light 3 lanterns 🏮
- Your partner waits by the lighthouse; finishing unlocks the door, the letter, a days-together ending and a heart confetti
- Gentle synthesized music with mute 🎵
- English 🇺🇸 by default, Português 🇧🇷 and Español 🇪🇸 one tap away
- A fictional demo couple (Alex & Maya) is ready to play instantly

## Honest limits

- Photos make the link longer; very photo-heavy stories can exceed what some chat apps accept — the app warns you, and removing a photo or two fixes it. The QR code is generated in the browser for links up to a safe size.
- Pixel characters are hand-dressed from your choices inspired by the reference photo — they evoke the person in 64-bit style; they are not an AI-generated portrait.
- Everything runs locally in the browser; whoever has the link can play that island, so send it only to your person. 💌

## Tech

One self-contained `index.html`: canvas pixel art drawn in code, WebAudio music, story encoded in the URL hash. Self-test with `?test=1` (18 checks: i18n parity, link roundtrip, simulated clicks through demo → memory → heart → lighthouse → letter → ending → share link).

## License & brand

Code: [PolyForm Noncommercial 1.0.0](LICENSE) — study, test and share for noncommercial purposes; commercial use needs the owner's permission. Name and branding: see [NOTICE.md](NOTICE.md). Want to license it or partner up? Open an issue — that conversation is very welcome. 💚
