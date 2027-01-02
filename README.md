# GlassineOS/protocols

The interfaces GlassineOS components speak to each other, in one place:

| File | Between | What |
|---|---|---|
| `glassine-ink-v1.xml` | the compositor (`sway`) and apps (the shell's GTK 3 module `glassine-ink` for GTK apps) | Wayland protocol: where on its surfaces the pen draws, and the brush the panel engine previews the stroke with. Version 4 adds a content hint per commit: a new page (shown at once, exact, in one refresh) or a step of a movement the app drives (shown as a run). Version 5 adds two: a page that asks for the full refresh, and a change of the app's own controls (no page, no movement). Version 6 adds an optional paper grain that belongs to the canvas: a darkening brush's preview then inks only where the paper is high enough, at the same places every time, and a hint for what changes right under the hand. Version 7 adds how dark that paper comes out (`set_tone`) and how strongly a finger is felt. Version 8 lets an app keep some of the desktop's gestures |
| `glassine-handwriting-v1.xml` | the compositor (`sway`) and apps (`libglassine-handwriting` in `GlassineOS/handwriting`) | Wayland protocol: the pen interface of handwriting (GlassineOS/handwriting spec 004): an app's surface gets its pen strokes as numbered vector strokes, their neatened versions, readings and candidates, and reports what the person did with them. Version 2 adds writing regions (spec 005): handwritten fields on one surface, each with its own area, lines, field type and value, a text mode, word layout and stored ink handed back; version 3 a region's display, its words with ink shown set in the person's font |
| `glassine-assistance-v1.xml` | the compositor (`sway`) and the program that holds the assistant role, the one that holds the style maker role, and apps (a region's refusals) | **Draft, no consumer yet.** Wayland protocol: writing assistance (GlassineOS/handwriting spec 008): the compositor hands a region's readings, with the text before the field, its type and languages, to the assistant, which answers with suggestions that carry text only (rerank, correct, predict, restyle: a style put on a range of the text); popups the assistant draws and the compositor places; a style maker role that draws text in a declared style as made pieces of ink (strokes or shapes) in a declared style; per region the app's refusals |
| `glassine-epd-output-proto.h` | the compositor's panel output and `glassine-epdd-desktop` (`epd`) | socket protocol: frame buffers, changed rectangles, the cursor, the grey and gamma passes, the apps' content hints per frame |

These are versioned (a file marked draft may change without a bump until its first consumer ships): a change is backwards compatible, or it raises the version and the
consumers handle both until the old version is dropped.

## Status

The consumers still carry their own copies (`GlassineOS/sway`, `GlassineOS/epd`, the
GTK module in `GlassineOS/shell`, the Rnote Ink patch in `GlassineOS/rnote`; `glassine-handwriting-v1.xml` in `GlassineOS/sway` and in
`GlassineOS/handwriting`'s client library). They switch to this repository one at a time;
until then a change here goes to those copies in the same release.

## Check

    make check

runs `wayland-scanner` on the XML (client and server headers, glue code) and compiles
the generated code and `glassine-epd-output-proto.h` with `-Wall -Werror`.

## License

GPL-2.0-or-later (`LICENSE`).
