# Alley clock component

Version: 1.0 · December 9, 2026

## Meaning and appearance

Build an original clock that displays **real New York time**. Its label is **ALLEY TIME · NEW YORK** and its accessible value is ordinary 24-hour `HH:MM` time. This is a visual interpretation of the owner's clock reference, not a claim about the comic device's exact mechanics or canonical energy level.

Use a slim black chamber with a green energy edge, restrained horizontal line texture, large segmented digits, and a circular medallion. Use the channel's initial or approved mark in the medallion. Do not trace or publish the unapproved Spawn face from the private reference. Do not commit the screenshot as a website asset.

The display may place the four digits in individual cells with narrow separators to evoke the reference. Keep the actual reading unambiguous: visually group the first two digits as hours and the last two as minutes, with the center colon strongest. If decorative colons also appear between individual digits, treat them as decorative; the accessible text remains `HH:MM`. Use normal `HH:MM` on narrow screens if the extra separators impair comprehension.

No initial version should show a countdown, subscriber counter, revenue target, reading-progress score, or made-up canonical energy state.

## States and visible copy

| State | Display | Supporting label | Control |
|---|---|---|---|
| Initial/no JavaScript | `--:--` or a decorative blank display | **Live time requires JavaScript.** | No nonfunctional control |
| Running | Actual New York `HH:MM` | **24-hour time** | **Pause clock** |
| Paused | Last displayed value | **Display paused** | **Resume clock** |
| Formatting unavailable | Decorative blank display | **Time display unavailable.** | Hide the unavailable control |

The static fallback must not display a plausible frozen value that looks live. If the server renders a real time value, label it as generated at a stated time until the client starts live updates.

## Time behavior

Use `Intl.DateTimeFormat` with a fixed locale that produces ordinary Latin digits, the IANA zone `America/New_York`, two-digit hours and minutes, and the `h23` hour cycle:

```js
function readAlleyTime(now = new Date()) {
  try {
    const formatter = new Intl.DateTimeFormat("en-US", {
      timeZone: "America/New_York",
      hour: "2-digit",
      minute: "2-digit",
      hourCycle: "h23",
      numberingSystem: "latn",
    });
    const parts = Object.fromEntries(
      formatter.formatToParts(now)
        .filter(({ type }) => type === "hour" || type === "minute")
        .map(({ type, value }) => [type, value])
    );
    return parts.hour && parts.minute ? `${parts.hour}:${parts.minute}` : null;
  } catch {
    return null;
  }
}
```

Handle `null` by showing the unavailable state and stopping the clock timer. Both formatter construction and formatting must remain inside this isolated error boundary. Do not create a potentially throwing formatter at module scope where an import failure could prevent navigation or player code from initializing. A cached formatter is optional only if its initialization receives the same protection.

This uses the visitor device's current clock and the browser's time-zone data. Do not represent it as a precision time service. Do not hard-code a UTC offset or subtract a fixed number of hours: New York changes offset with daylight-saving time. The label stays **NEW YORK**, avoiding a permanently incorrect EST abbreviation in summer.

Render immediately after initialization. Schedule the next render at the next minute boundary with a small tolerance, for example `60_000 - (Date.now() % 60_000) + 50`, and schedule again after each render. Stop scheduling when paused or when the document is hidden. On visibility return, immediately render the current time and reschedule if not paused. Do not catch up by playing every missed minute or animate through digits.

On pause, cancel the timer, retain the current digits, and show **Display paused**. On resume, read the current time immediately and schedule the next boundary. Do not resume by adding elapsed minutes to the paused display. Pause is local component state; persistent storage is unnecessary for this launch.

If formatting throws, show the unavailable state without breaking navigation, the guide, or the featured video. Do not fall back silently to the visitor's local zone while still labeling it New York.

Reference: [MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat). Check the actual implementation against current browser support during development.

## Accessibility and motion

The accessible clock text should read in a useful order, such as **New York time, 23:07, 24-hour time**. Mark ornamental frame layers, the repeated decorative separators, and the purely decorative medallion as hidden from assistive technology. Avoid redundant announcements of each digit.

Do not put the minute update in an `aria-live` region. A screen reader should not interrupt reading whenever the time changes. The pause/resume button remains a normal keyboard-operable button with visible focus. Its label must describe the action available now.

Reserve the display's dimensions, use tabular numbers, and keep the digits clear of glow. Do not simulate broken fluorescent lights, flashing flames, strobing, or random flicker. The first version can use a static glow with no animation. If motion is added later, provide appropriate controls and disable nonessential animation under `prefers-reduced-motion: reduce`.

W3C's [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) guidance covers automatically updating information and applicable motion. Reduced-motion preferences are described by [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion).

## Rendering guidance

Use lightweight inline SVG for original frame geometry and ordinary HTML for the functional digits, label, and button. Avoid putting essential controls inside a complex SVG. A CSS grid can align the medallion and display; the entire component must fit within the available content width.

Prefer restrained `box-shadow`, `border`, and static pseudo-elements over a large full-screen blur filter or canvas particle system. Do not load an animation library for this component. Use the site tokens from [BUILD-SPEC.md](BUILD-SPEC.md).

At 320 CSS pixels, reduce medallion size and decorative separators before reducing digit readability. If necessary move the medallion above the chamber. The pause button must remain comfortably usable; do not shrink it with the decorative SVG.

## Focused verification

Test actual formatted values for representative instants, including winter, summer, and New York midnight. Test around a daylight-saving transition using controlled dates or a clock test seam; never change the user's system clock. Verify the browser applies the appropriate zone rules and that the display uses `00:00`, not an unintended `24:00`.

Check minute rollover, pause, resume after several elapsed minutes, hidden-tab return, failed formatting, and no-JavaScript behavior. Confirm no accumulating timers or live announcements. Review reduced motion, keyboard controls, contrast, mobile width, and layout stability. Keep evidence proportionate: one meaningful component check plus visual/browser verification is enough; do not build a general timekeeping test suite.
