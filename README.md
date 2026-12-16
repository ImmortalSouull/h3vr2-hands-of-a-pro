# H3VR2: Hands of a Pro

**English** | [Русский](README.ru.md) | [Polski](README.pl.md) | [Deutsch](README.de.md) | [Español](README.es.md)

Tactical hand animations for **Hot Dogs, Horseshoes & Hand Grenades 2** (the Quest build, played on PC through **Venture**).
Your virtual hands hold every gun like a professional: fingers close on each gun's own model, the thumb rides
forward or sits on the safety, the support hand wraps the trigger hand, reloads and actions get their own moves.

![Hands of a Pro](docs/images/00_cover.jpg)

**Current version: 0.5.2** (pre-release). Downloads: [Releases](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro/releases) · Nexus Mods (link below once the game page is approved).

> This mod was made with AI (Claude) under the author's direction and tested by the author. It is not affiliated
> with the game's developers. No game files are stored or distributed here.

## What it does

**Pro grips for every gun**
- New finger poses for every firearm in the game, closed onto that gun's own model (no fingers floating or sinking).
- Trigger discipline: the index lies along the frame when it is off the trigger; touch the trigger and it is there at once.
- Thumb forward along the frame (on the 1911: on the safety; on rifles: by the selector).
- Two-handed pistol: the support hand wraps the trigger hand, thumbs forward; revolvers: thumbs crossed low.
- C-clamp on railed handguards (M4, SCAR...): thumb over the top, palm on the side.
- Free grip: handguards, pumps, slides and charging handles can be taken from any side; the fingers follow the part.
- Recoil squeeze scaled by calibre.

**Reloads and actions**
- Slide, pump, bolt and charging handle get a hard grip while they move; the Mosin bolt gets a full-palm yank.
- Accents on the game's own actions: magazine release, slide catch, hammer, press-check.
- Empty magazine / locked slide: a short twitch, then the thumb drifts to the magazine release.
- Magazines, rounds, speedloaders and clips held like a pro (index along a pistol magazine).

**Knives and tricks**
- Knives: thumb on the spine, reverse grip; the karambit spins on your finger like a revolver (hold A+B / X+Y and roll the wrist).
- Point-and-throw: point with the empty hand, throw the knife with the other, and it flies where you pointed
  (it only helps a throw that already goes that way, at most 25°, with your own throwing speed).
- Coin roll over the knuckles, keycards between two fingers, tools in a work grip.

**Living hands**
- Hands pre-shape before a grab, release sharply on a throw and smoothly when you set something down.
- A calm "ready" hand at rest, rare subtle fidgets, special-forces hand signals from your real finger positions on the controller.
- Reactions in the fingers only: a flinch when you are hit, a tremor at low health; animations slow down in slow-mo.
- Weak haptic ticks on accents (can be turned off).

**Settings in the Mod Manager**
Everything can be switched off and tuned with sliders on the mod's page in **H3VR2 Mod Manager**, or in `prohands.cfg`
(the game re-reads it every second, changes apply while you play).

![](docs/images/manager_prohands_settings_en.jpg)

| | |
|---|---|
| ![](docs/images/g1_glock_grab.gif) | ![](docs/images/g3_mosin_bolt.gif) |
| ![](docs/images/g4_shotgun_pump.gif) | ![](docs/images/g5_m4.gif) |

Vanilla next to Hands of a Pro (PC renders of the same engine):

![Glock](docs/images/01_glock_two_hands.jpg)
![M4](docs/images/04_m4_trigger.jpg)

## Requirements

- Your own purchased copy of H3VR2, game version **20261210B**, installed in **Venture 0.3.0 (Alpha)** on a Windows PC.
- **PC / Venture only.** It does not run on a standalone Quest.
- Works together with our other H3VR2 mods (Cursed, H3MP2).

## Installation

**Option 1 — Mod Manager with Hands of a Pro (easiest).** Download `H3VR2-Mod-Manager-prohands-1.1.6.zip`, unpack it and run the `Setup.exe` inside, press
**Install**: it puts the mod loader and Hands of a Pro into your game (your original game file is kept). Start H3VR2 in Venture.

**Option 2 — mod only.** Download `prohands.qmod`. Install [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager)
(the installer without mods), then open `prohands.qmod` with it (double-click or **Add mod**).

Check: the Venture log (`%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`) shows lines with `[ProHands]`.

## Known limits

- Tied to game version 20261210B: after a game update a new build is needed (the Mod Manager tells you).
- 0.5.1 fixes fingers clipping through the support-hand grips, 0.5.2 the fingertips sinking into the main grip; knife and coin tricks have had less testing than guns.
- The game's own action poses (magazine release, slide catch...) stay the game's; the mod adds to them.

## Reporting bugs

Nexus Mods comments / Bugs tab, or Discord **immortal_souul**. Please attach the Venture log and say which gun and grip.

## How this mod was made (how AI was used)

The mod's code was written by the AI assistant **Claude** (Anthropic) under my direction. I defined the style
("John Wick level" grips, a new pose for every weapon, C-clamp, no automatic actions), made all design decisions and
did the testing in the headset with recordings after every session. The AI wrote the C++ mod and the offline tools
that read the game's own models and hand poses to fit the fingers to every gun, and fixed what I found in testing.
No AI-generated art, models, textures or audio are included; screenshots are from my own gameplay and PC renders of
the game's models.

## License

© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on GitHub and on
its Nexus Mods page. You may play it, show it in videos and streams (name the mod, its author ImmortalSouull and the
page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads, modified versions, translations
and reusing the code need my permission — Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE);
third-party parts: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
