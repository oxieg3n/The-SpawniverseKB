# Bowery comic homepage — December 9 revision

Owner-directed design revision. The sticky **Necroplasm Clock** keeps the power-meter design and now shows live New York time, replacing the earlier interaction-driven charge. The reading guide and both canonical apex routes are unchanged. Assistant implements directly through the existing site repository. No separate Codex task.

The current artwork and sound revision is tracked in [poweredby PR #436](https://github.com/oxieg3n/poweredby/pull/436).

## Layout, behavior and assets

- Narrow wet Bowery alley with brick textures, fire escapes, moon, pipes, wire, refuse, colored reflections, mist and diagonal rain above the viewport. Rain is decorative, pausable, pointer transparent, and off for reduced motion.
- The original CSS/SVG mask crest and jade reservoir frame a four-digit, 12-hour clock (`12:21 PM` renders as `1:2:2:1 PM`). New York is labeled, daylight-saving time is handled by `America/New_York`, and assistive technology can read the normal time. The clock refreshes at the minute boundary and does not change on click or scroll. See [poweredby PR #437](https://github.com/oxieg3n/poweredby/pull/437).
- The supplied same-origin chain and thunder recordings play on hover and activation, respectively, after an intentional user interaction. Mute takes effect immediately and is saved locally; short lightning effect is restrained and disabled under reduced motion. Gallery highlights and halftone art react to hover or focus.
- Four supplied dossier portraits: Spawn, the Violator, Malebolgia and Angela, individually cropped from the dossier sheet. The separately supplied issue illustrations are cropped into three cards that link to Image Comics. Read the guide unchanged; featured public video remains the grave essay.
- The owner supplied the deployed hero, alley background, dossier sheet, issue sheet, and two sound files. The older SVG scene is retained as an archived design reference, not the active artwork. No official endorsement is implied. Anton is the unmodified [Google Fonts file](https://github.com/google/fonts/blob/main/ofl/anton/Anton-Regular.ttf), bundled in production with its SIL OFL notice.

Editorial sources: [Spawn #1 free](https://imagecomics.com/read/spawn), [Spawn #4](https://imagecomics.com/comics/releases/spawn-4), [Spawn #9](https://imagecomics.com/comics/releases/spawn-9), [Origins, Vol. 1](https://imagecomics.com/comics/releases/spawn-origins-vol-1), and [McFarlane's explanation of the power meter](https://mcfarlane.com/blog/throwback-thursday-with-the-spawn-power-meter/).
