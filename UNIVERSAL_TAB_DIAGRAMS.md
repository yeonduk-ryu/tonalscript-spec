# Universal TAB diagrams and external exports

`GuitarDiagramInput` uses the existing `UniversalTabCourse[]`: physical course 1 is array index 0. A number is an exact fret, `0` is open, `null` is unplayed, and `'x'` is a muted attack. `WrittenTuning` supplies the exact course pitches, partners, capo and fretted-course constraints. Rendering does not choose another fingering or modify the input. The supported bounds are 1–14 courses and frets 0–24, subject to the instrument's own limits.

`buildGuitarDiagram` produces shared geometry. `guitarDiagramSvg` and `GuitarChordDiagram` draw that geometry, including physical course numbers and the effective open pitches. The starting fret moves to the lowest positive fret for a high-position shape. Wide shapes retain every fret row. `guitarDiagramPdf` rasterizes this self-contained SVG locally into the existing A4 PDF image writer. Its data URI works with browser networking offline in Chrome and WebKit; it does not fetch a font, TeX compiler, package or image. PDF text is rasterized; SVG remains available as vector output.

The optional `fingers` and `barres` inputs describe authored information only. No finger number or barre is inferred from repeated frets. The current native score model has per-note `NoteFingering` text and optional string ownership, but no dedicated barre field. A caller must not manufacture barres or choose a missing string for a manual finger label.

`guitarDiagramMusicXml` uses the normal score parser and MusicXML exporter. It attaches an authored simple finger label to the actual parsed note's MIDI pitch and physical course. An unlabeled input does not acquire fingers. This path rejects an explicit barre rather than discard it; SVG, PDF and LaTeX retain that authored information.

## LaTeX songs

The public [songs 3.1 manual, section 6](https://songs.sourceforge.net/songsdoc/songs.html) documents `\gtab{chord}{position:strings:fingering}`. The optional starting position is a digit from 2–9; each string uses `X` for unplayed, `0` for open, or 1–9 for its fret row. Finger digits 1–4 are authored labels, and `0` means no label. Parentheses group an explicitly authored barre at the group's lowest marked fret.

`guitarDiagramGtab` supports this documented subset. Standard examples include:

```tex
\gtab{C}{X32010}
\gtab{Am}{X02210}
\gtab{F}{133211}
\gtab{G}{320003}
\gtab{C}{8:133211}
```

These are external `songs` diagram strings, not Universal TAB source. String order is physical course N through 1. Custom, paired or reentrant tuning adds a visible pitch/capo/course-constraint caption; the macro itself has no tuning field. Automatic print export selects TikZ for open-only bass courses so the fret wires stop at the edge of the fingerboard. The strict gtab adapter can export the notes with the constraint in its caption. The `songs` implementation was compiled with 1, 2, 4, 6, 7 and 14 strings, including the published Dowland open seventh course.

A position of 9 and a fret digit of 9 can represent physical fret 17. A first-string fret 13 can therefore use a position-9 window with fret digit 5. This changes the displayed window, not the physical fret. Wider spans, a fret beyond the documented position window, a muted attack, overlapping barres, or unsupported authored finger labels receive an explicit error from the strict exporter. `guitarDiagramLatex` instead returns exact TikZ geometry and a reason. It never substitutes `X` for a muted attack.

Actual package parser probes showed that `10:133211` is interpreted as two string tokens and a fingering field, not a position-10 six-string shape. The fully specified `10:133211:` happens to accept a multi-digit position in songs 3.1, despite the manual's one-digit contract. The exporter does not rely on that undocumented extension. A one-string finger label also needs the full form: `:1:2` means fret 1 with finger 2; `1:2` means position 1 and fret 2.

`guitarDiagramLatexDocument` emits a standalone document using `songs` or `tikz`. Common label glyphs ♭, ♯, Δ and ø use portable TeX equivalents, and literal ampersands are escaped. Additional Unicode labels remain in the source with a font notice; compiling them requires a suitable user-selected LaTeX font. SVG and PDF use the device fonts. TeX compilation is an external print/export workflow and is never part of the live browser or native application.

## Verification

`tests/guitar-diagram.test.mjs` covers exact examples, skips versus muted attacks, high/wide shapes, custom/paired/open-only tuning, explicit manual marks, invalid bounds and escaped labels. `tests/universal-tab-codec.test.mjs` and `tests/tab-course-xml.test.mjs` check the shared source and fingering contracts separately.

The isolated export probe under `output/universal-tab-20261203/diagram/probe.cjs` uses real browser modules, switches networking offline, writes SVG/PDF/TeX, and reads actual arranged Dowland positions at bars 4, 8, 12 and 25. This is separate from physical iPad testing and from playback or printer-driver verification.
