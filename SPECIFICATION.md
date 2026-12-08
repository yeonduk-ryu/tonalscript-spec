# Grammar 1.0 implementation contract

New documents, examples and generated output use lowercase names and staff references, `<ch>` for absolute chord labels, and `<ly>` for lyrics. Data rows follow their staff; `<ch:1>`, `<ly:s1>` and `<ly2:s1>` retain explicit targeting and verses when required. `<fn>` rows hold functions and keep that dialect on open and Format.

Data tags have two-letter names (amendment 8 December 2026): `<ch>` chord symbols, `<fn>` functions shown as Roman numerals, `<ly>` lyrics, `<tb>` TAB and `<tx>` text, each with an optional verse number (`<ly2>`) and `:` target (`<ch:s1>`, `<tb:g1>`). The former spellings `<C:s1>`, `<L>`, `<L:s1>`, `<s1-ly>` and `<tab>` are not grammar and read as plain text.

Markdown-compatible text (amendment 8 December 2026, superseding `#` comments and `<tx>` blocks): a line starting with `# ` is the title, `## ` the subtitle and `### ` the composer; the first of each is used and a later one is reported. `####` or more, a `#` without a following space and `# @…` directives are not names. An untagged line is plain text, silent and off the score, unless it sits directly under a music line with no blank line between, where it continues that music. Score text is a `<tx> … </tx>` span on one line: inside a music row it marks that beat, and as a row of its own it belongs to the first measure of the music row just above. A leading `<mN>` names the measure, as in `<tx> <m5> rit. </tx>`, and `<tx:s1>` names the staff. Everything inside the span is literal and silent, tags, bars, digits and `#` included. The Score **Text** tool writes a new `<tx>` row under the note's line; editing the words on the score rewrites the span, deleting the text deletes it, and moving it on the score keeps its position within that measure. Score text is saved in MusicXML as words directions. Inside a closed `<ch>` or `<ly>` block a `#` line stays out of the chords and words. `#` keeps its meaning as a sharp inside notes and chord symbols, where it never starts a line. Native projects saved before notation revision 4 migrate once on open: a former `#` comment becomes plain text, or a `<tx> <mN> … </tx>` row if the score showed it, and `<title="…">`, `<composer="…">`, `Title:` and `Composer:` become headings. Musical function, key-name, drum accent and literal-text case is independent of tag case.

Authority: the user's TonalScript manual dated 30 October 2026, followed by these 31 October, 1 November and 2 November amendments:

1. Measure tags, written <m1>, <m2>, etc., define explicit score-system starts.
2. The former barline-plus-Enter score-system behavior is removed.
3. Numeric octave input and display follow TonalScript: 8/9 and combining dots.
4. The later voicing correction takes priority: T = [531] and 19T = [1953]. Generate the upper chord first, then add a requested bass.
5. <m0> denotes a pickup with its actual duration, followed by <m1> for the first full measure.
6. Editor rhythm styling and optional smart-octave input generate the existing numeric/function notation; they do not introduce another pitch syntax.
7. The latest bass correction overrides the former implicit bass octave: written digits have identical pitches on either side of the function. 5T1. = [531], 19T1. = [19531], and 19T18. = [195318].
8. Smart octave commits real written 8/9 commands, Smart beat repeats the written rhythm, and faint inline ghost marks preview the next input format.
9. `<+8>` and `<-8>` raise or lower the following music of their voice by one octave, and `<+0>` returns it to the normal register (amendment, 8 December 2026). Score draws 8va above or 8vb below the staff. Octave signs never close: `</+8>` and `</-8>` are reported and change nothing.
10. Shared-staff layers receive automatic stem directions from their roles.
11. Minimal voicing and closest inversion basses replace fixed low-register defaults. A supplied soprano anchors downward; a supplied bass without a soprano anchors compactly upward.
12. A written bass matching a Drop 2/3 voice supplies it once in a complete four-note voicing.
13. The 1 November correction keeps the initial soprano/inner chord in one notation voice and only the written bass in a separate voice. Harmony follows the first soprano duration.
14. Automatic international chord names appear above and key-relative Roman/12-phase analysis below, using MusicXML-supported structures.
15. Play starts at the current cursor or exact clicked score fragment; completed input can sound immediately.
16. The latest numeric-editing amendment supersedes octave-last display: rhythm follows pitch/octave information and Backspace clears rhythm first. Opposite 8/9 commands still cancel, including after rhythm marks and holds.
17. The latest clarification confirms first-soprano-duration harmony without a written bass, required duplication to preserve inversion, and deferral of ambiguous mixed-rhythm bracket inference.
18. Format bars rebuilds visual | separators from the document meter and written durations, including pickup, tuplets, compound SFB and inline structural tags. Explicit rests and measure-tag gaps are preserved; old separator-implied padding can be removed with a notice. Atomic groups that cross a boundary retain their source syntax.

19. Score labels omit plain-major maj and abbreviate Roman 5/3, 6/3 and 7/3. Common chord names use C, Cm, Csus2, Cmaj7, etc.; T9 input and its pitch set remain unchanged.
20. Generated layer filler rests are omitted with silent time skips, preserving explicit rests and one shared rest during common silence.
21. Tab is literal document input in the source editor. Selected uniform chords can be converted to explicit bracket pitches; native projects retain the original event and conversion result.

22. SFB outer ties establish stable role lanes for their tagged layer, including their previously compact predecessors. Soprano and bass duration/tie validation remain independent; incorrect bass ties do not cancel valid soprano ties. Same-pitch, spelling, octave, continuity and layer requirements are retained.

23. Slash-bass analysis uses ordered lower-first figures: T/ = [5312̣] = I₄⁷; T\ = [5314̣] = I₂⁷. With a written C5 soprano, 1̇T/ = [1̇532] and 1̇T\ = [1̇534̣]. Calculate intervals above the actual bass, distinguishing a fourth above D from a second above F. Preserve the sequence I₂⁷, distinct from the user's I⁷₂ = [7521] comparison and from ordinary I⁷. Internal 4/7 corresponds to /, and 2/7 to backslash for these structures; native MusicXML stores their chord kind and bass without inventing an inversion. Explicit bass pitches remain literal.

24. Optional document-wide Smart voicing uses <voicing=off>, <voicing=full> and <voicing=shell>. No tag means off. Smart activation uses Full with independent fifth/doubling preferences, initially omit/omit; complete-tone settings remain available. Written outer voices and inversion requirements stay locked. Shell normally omits an unlocked perfect fifth of a major/minor seventh; root omission and doubling may resolve constrained outer voices. Altered fifths and essential guide tones retain priority. The finite candidate graph is optimized deterministically per connected tagged-layer phrase; no new per-chord suffix is added.
25. Chord-name and Roman-label visibility is a separate native-project preference with source-anchored local exceptions. Global Show all/Hide all and independent per-harmony switches do not change script, harmony, notes or playback. Hidden analysis remains native MusicXML data with print-object=no; only the OSMD preview copy filters it.

The app preserves source semantics, functional paths, spelled pitches, explicit outer voices and separate rhythm information before generating MusicXML or audio.

## Document and voice tags

~~~text
<tempo=60> <4/4> <1=C>
<m1> <1> 5T. 5T, 6Sp, 5D~.
<m2> 5D. 5T. 0 0
~~~

<1=Cm> sets the C-minor key signature. Numeric notes remain parallel-major-relative: write 3b, 6b, 7b for the natural-minor degrees. Uppercase harmonic functions still generate major chords, including D in a minor key.

Write the title, subtitle and composer as Markdown headings on their own lines:
```text
# Morning Light
## Study in C
### Yeon Ryu
```
The document fields edit these same headings; clearing a field removes its line. A document without headings uses its saved title and composer metadata. If a heading level appears more than once, the first is used and the editor reports the others. The older `<title="…">` and `<composer="…">` tags still read, and the next name edit rewrites them as headings.

`<temperament=equal|just|pythagorean|meantone|meantone8|vallotti>` and `<concert-pitch=415>` set the whole score's TonalScript playback tuning. The defaults are equal temperament and A4 = 440 Hz. Concert pitch accepts 380–480 Hz with up to two decimals. `just` uses a fixed scale from the opening key's tonic. `meantone` uses quarter-syntonic-comma fifths; `meantone8` uses one-eighth of the syntonic comma (81:80). These meantone and Pythagorean tunings distinguish enharmonic spellings. `vallotti` is the circulating form with F–C–G–D–A–E–B narrowed by 1/6 of the Pythagorean comma and six pure fifths. Written notation and TAB use the score pitches and fingerings. Standard MIDI uses semitone note numbers. TonalScript writes the tuning settings to MusicXML metadata for its own re-import. See [Tuning and the microphone tuner](TUNING_AND_TUNER.md).

Measure indices address a layer's timeline in the global meter. Tags m2 and above also create a global MusicXML system directive. The pickup and m1 remain on the first system. Time zero never creates an empty opening system. The parser retains warnings instead of rewinding an already-entered timeline.

Both `<d>` and `<r>` map `1 2 3 4 5 6 7 8 9` to `k s x l m h c r o`. Use `t` for tambourine and `t̶` (or type `t−`) for a muted tambourine. Saved older projects migrate their Rhythm shortcuts on open. Rhythm revision 17 uses the ascending low/mid/high tom order; earlier numeric 3/5 are preserved as h/l. When copying old plain text, replace the former tom digits 3/5 with h/l to retain their sounds. When copying old plain text, use `t̶` for the former muted `x`, and `c r x o` for the former Rhythm digits `6 7 8 9`.

On a drum or percussion row, put the measure tag before the first hit or rest of the matching bar, as in `<d> k s k s | <m2> k s k s |`. It starts a new system at that bar while keeping the written rhythm timeline. The same Score and Script measure controls can write or remove it.

A drum or rhythm row may continue on the next lines: `<d> k x s x |` followed by `k k s x |` is one row of two bars. A continuation line holds only drum keys, holds, rests and barlines; a line without a barline must be single keys, so a word such as `rock` stays a memo. A blank line, prose or another staff ends the row. Staff tags never close, so `</d>` at the end is reported and read as nothing.

A layer's initial <m0> starts its pickup at tick zero. The first following barline or positive measure tag ends it; a pickup-only document may end there. Its actual event length defines the pickup duration. The global pickup length is the longest marked layer's pickup, and full measure n begins at pickupTicks + (n - 1) × meterTicks. Equal pickup layers need no filler rests. Different pickup lengths produce a notice and trailing rest gaps in shorter layers. A layer without m0 starts at m1. Late m0 tags do not rewind existing music. Empty and meter-length-or-longer pickups produce notices.

MusicXML exports a short measure number 0 with implicit="yes", retaining the document time signature. A layer backup in that measure uses its actual pickup duration. The first full measure is numbered 1. Score tracking and playback use the same shifted timeline. Explicit written rests remain part of the music.

### Staff, layer and lyric tag grammar

~~~ebnf
staff-ref        = staff-role, [ positive-integer ] | positive-integer | "audio", positive-integer ;
staff-role       = "s" | "a" | "t" | "b" | "g" | "rh" | "lh" ;
staff-tag        = "<", staff-ref, ">" ;
layer-tag        = "<", staff-ref, ".", positive-integer, ">" ;
lyric-tag        = "<", "ly", [ positive-integer ], [ ":", lyric-target ], ">" ;
lyric-target     = staff-ref | "d" | "r" ;
chord-tag        = "<ch", [ ":", staff-ref ], ">" ;
function-tag     = "<fn", [ ":", staff-ref ], ">" ;
tab-tag          = "<tb", [ ":", staff-ref ], ">" ;
instrument-tag   = "<guitar>" | "<piano>" | "<drum>" ;
tuning-tag       = "<tuning:", staff-ref, "=", open-pitch, { " ", open-pitch }, ">" ;
open-pitch       = pitch-name-with-octave ;
positive-integer = nonzero-digit, { digit } ;
nonzero-digit    = "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
digit            = "0" | nonzero-digit ;
~~~

New generic voices default to `<1>`, `<2>`, `<3>` … . No `<v>` voice alias is added. A standalone instrument declaration goes between the measure header and its staff: `<m1>`, `<guitar>`, `<g>` on separate lines. `<g>` is guitar/TAB, `<p>` selects a piano grand staff with independent `<rh>` / `<lh>` hands, and `<d>` selects drum notation. Numbered voices `<1>`, `<2>`, `<3>` … always default to a treble clef and appear in number order; use `<b>` or `<lh>` for a bass staff, and clef changes remain explicit.

`<audio1>`, `<audio2>`, and `<audio3>` mark numbered staves generated from audio. They use the next free numbered staff IDs. `<audio2>` and `<2>` select the same staff, and `<audio2.2>` selects its second layer. Older `<audio:2>` tags remain readable and are converted on open. To assign a sound, write `<audio2> <guitar>` and change the instrument tag as needed. Apple Speech lyrics use the generated staff as their target, for example `<ly:audio1> sung words`. For a mixed recording, **Keep accompaniment** places the remaining detected notes on editable staves alongside the lyric-bearing melody. These staves are grouped by timing. The original recording is available in the Audio tab.

`<tuning:G1=G4 D4 A3 F3 C3 G2 D2>` gives the open pitches for a staff's TAB in physical course order, starting with course 1. Write up to 14 pitches with octaves. The tag applies to all layers of that staff and uses the last valid declaration. A tuned `<lute>` staff defaults to French TAB with open basses after course six. Put `;fretted=7` before the closing `>` to make the first seven courses frettable. Written degrees, durations, chords and playback keep their existing meaning. Exact fret choices can be saved in the project.

### Universal TAB

[Universal TAB Grammar v1.0](UNIVERSAL_TAB_V1.md) defines physical instrument declarations, open basses, paired courses and source-owned fingering.

Open **Script Pages → TAB → New TAB** to write or edit a `<tb:g1>` row. The page edits the same document. The `123` and `cde` controls switch between relative and absolute notation, including TAB. Score TAB appearance is an independent setting.

```text
<tempo=80> <4/4> <1=C>
<tb:g1> {-dcaba}--- | {-accba}--- | {bddcbb}--- | {dcaaad}--- |
```

- A shape lists courses N through 1. In **123**, `0123456789AB` names frets 0–11. In **CDE**, `abcdefghiklm` names the same frets. In either alphabet U+0307 adds 12 and U+0308 adds 24. The highest writable fret is 24 (`0̈` or `ä`). NFC and NFD spellings are accepted. Letter case matters.
- `{-32010}` and `{-dcaba}` are the same six-course fingering. `-` skips a course, `0` or `a` sounds it open and `x` plays a muted attack. A shape containing only skips advances the written duration. Write the normal duration, tie and expression notation outside the braces. Within a TAB block a single numeric grace touching its target, such as `{2}{-----a}`, retains its grace meaning. Write a space inside a longer numeric grace group to distinguish it from a TAB shape.
- On an explicitly tuned one- to three-course instrument, a complete French shape can coincide with an expression code. A single-course `{f} {5}` plays fret 5 twice. A touching prefix in `{f}{5}` applies forte to one attack. A touching numeric grace keeps its historical meaning. Outside a TAB block the existing expression and grace rules apply.
- Place a shape directly after a pitch, chord or function to assign its fingering. The pitches and duration come from the preceding notation. An attachment must match the exact sounding pitches at one rhythmic attack. A mismatch keeps the music and the literal attachment and reports whether the chord tones agree but the voicing differs.
- Standard `<g1>` uses six-course guitar tuning. Declare up to 14 courses in course 1→N order. Use `E2/E3` for two strings on one course, `;capo=2` for a capo on the fretted courses, and `;frets=20` to set the physical limit. Courses beyond `;fretted=N` sound open only.
- Changing notation view preserves the authored source and tuning settings. Opening an older project upgrades representable position prefixes. Legacy shapes above fret 24 retain their source for correction. MusicXML carries the sounding pitches, physical string and fret and can exchange a uniform capo. The native project retains course pairing and partial-capo setup.
- With the caret on a fully pinned standalone attack, **Copy pinned TAB** copies its tuning, pitches, duration and courses as an editable block. Automatically selected fingerings are recalculated by the existing arranger.

The Guitar Instrument reads the selected attack from the score. **Chord Diagram** uses the same physical courses as the fretboard. Open circles, dashes and lowercase x distinguish open strings, unplayed strings and muted attacks. The diagram shows supplied fretting-hand labels. A fret pattern alone supplies no barre or finger number.

In the main **Export** menu, **Project with 123 TAB** or **Project with CDE TAB** saves a complete project copy in the current TAB spelling, including every measure, rhythm, tuning and score mark.

**Export this shape** writes either Script spelling, SVG, a single-page PDF, MusicXML, or a LaTeX document. For shapes within the documented `songs` range, the LaTeX document uses `\gtab`. For example, the C-major shape is `\gtab{C}{X32010}` and the eighth-position shape is `\gtab{C}{8:133211}`. In `gtab`, X skips a course and each positive digit is relative to the starting fret. A muted attack, an unrepresentable fret span, or a starting position beyond the documented range uses a TikZ diagram. SVG and PDF are generated on the device.

The fixed course order and Unicode fret banks are TonalScript syntax. TabCode uses rhythm signs with fret/course pairs. alphaTex uses fret.string plus note properties. MEI can separate the physical course and its strings, and E-LAUTE uses this distinction in its historical conversion workflow. MusicXML carries the string, fret, tuning, capo and guitar marks in the score file. `gtab` uses a single-digit diagram position and `X` for a string to skip. TonalScript encodes each fret independently and distinguishes a silent course from a muted attack. [ECOLM TabCode](https://igor.gold.ac.uk/isms/ecolm/?page=TabCode) · [alphaTex](https://www.alphatab.net/docs/alphatex/note-properties) · [MEI 5.1](https://music-encoding.org/guidelines/v5/MEI_Guidelines_v5.1.pdf#page=289) · [E-LAUTE](https://e-laute.info/de/meitei/) · [MusicXML](https://www.w3.org/2021/06/musicxml40/tutorial/tablature/) · [LaTeX songs](https://mirrors.ctan.org/macros/latex/contrib/songs/songs.pdf#page=17)

Automatic fingering remains a separate concern. Path-based dynamic programming and HMM-based guitar arrangement offer comparison baselines for a future evaluation on matched recordings and annotated fingerings. [Path Difference Learning](https://www.ece.uvic.ca/~peterd/papers/PDL_paperICMC2004_ver9.PDF) · [Input-Output HMM Applied to Automatic Arrangement for Guitars](https://www.jstage.jst.go.jp/article/imt/8/2/8_477/_article) · [From MIDI to rich tablatures](https://iris.unibs.it/retrieve/handle/11379/624785/354614/2024_From_MIDI_to_tablature%20-%20Bontempi%20et%20al%20-%20SMC2024.pdf)

Portable text supports `<voicing=full>`, `<voicing=off>` and the legacy `<voicing=shell>`. Tone options are `<fifth=omit>` or `<fifth=keep>`, `<doubling=omit>` or `<doubling=allow>`, and `<third=omit>` for power-chord voicing. Text export writes the active settings, and the editor loads those settings when the file is opened.

An annotated Text export can end with a reserved data block between `# @tonalscript-data 1` and `# @end-tonalscript-data`. The file reader restores note-bound expressions, TAB fingerings and imported drum performance from it. The preceding music retains its usual script syntax. The block is generated when saving and is not shown in the score editor.

`<ch> C | F | G |` is silent absolute chord data, not a performed voice. Put it after the intended staff; `<ch:1>` gives an explicit target when context is ambiguous. `<ly>` follows the same staff context, and `<ly2:1>` selects verse 2 explicitly. The uppercase bracket token `[Cmin]` in a sounding staff is a different role from a chart label. Lowercase `[gec]` remains a literal note voicing.

In 4/4, `<ch> [C] [G] |` spaces the two chords evenly: a bar of chords alone divides the bar. As soon as a bar has a hold, a rest or a rhythm mark, it reads with the same rhythm as note and drum script (amendment 8 December 2026, superseding beat slots that followed the meter denominator): an unmarked chord lasts a quarter note, each standalone `-` holds the preceding chord one more quarter, and `0` is a quarter rest. `<ch> [C] [G/B] - - |` is a quarter C and a dotted-half G/B; `<ch> 0 [G] - - |` rests on beat one. The quarter unit holds in every meter, so in 6/8 `<ch> [C] [G] - |` is a quarter C and a half G. A bar that runs past the meter is reported. For positions between beats, Chords / Lyrics accepts a fraction such as `2+1/2:[G]`. These forms are silent chart data.

For fractional timing, use written rhythm and rests. In 3/4, `<ch> [C] - 0̲[G̲] |` holds C across the first two quarter-note beats, rests for an eighth note, then places G on the second half of beat three. As above, unmarked chords and standalone holds each count one quarter note. Write the dot outside the brackets, as in `[C̲]'` for a dotted eighth.

Every chord row the app writes (automatic stamps, score chord edits, Chords / lyrics page saves and MusicXML import) uses these written forms, one bar per row: even spacing (`[C] [G]`) or the shared rhythm (`[C] [G/B] - -`, `0 [G/D] - -`, `[C_] [G_] [F] - -`). It never writes `@offset:` positions; adding a chord rewrites only that bar and keeps every other chord at its own beat. A `·` is an explicit omission that also hides a chord written for the same beat in another row. It takes the same rhythm marks as a chord or `0` (`·_`, `·__`, `·'`), so `[C_] ·_ [G] -` hides the off-beat eighth in place; `0` is a rest. A plain `.` is not an omission (it belongs to function syntax, as in `T1'.`). A dotted value keeps its dot outside the bracket, as in `[C]'`. One case has no written form and keeps `@offset:`: a functional `<fn>` chord off the even grid (a hyphen extends a function there, so function rows have no hold rhythm). An older `@offset:` row still reads, and is rewritten in these forms when the app next adds a chord to it.

Closed data blocks (amendment 8 December 2026): a chord or lyric tag closed with the same name and a slash is a block, for example `<ly:s1> … </ly:s1>`, `<ly2:s1> … </ly2:s1>` or `<ch> … </ch>`. The lines between the tags read as one continuous row, so a long lyric or chart may wrap; `<ly:s1> Bright stars` + `shine on | </ly:s1>` is the same row as `<ly:s1> Bright stars shine on |`. The closer may end a line or stand on its own line. A block ends at its closer and before any later chord or lyric row; a data tag without its closer keeps its single line, as before. The main script shows a closed block as a Chords / lyrics link, and Script pages edits it. **Keep in page** writes the closer and **Show in Main** removes it, joining the block into one visible row. Chord names stamped automatically from function input are written the same way, one closed row per bar (`<ch:1> <m1> [C] [G] - - | </ch:1>`), and adjacent closed chord and lyric rows show in Main as one link. A chord or lyric row stays on its page only through its closer; hidden links saved by older projects are ignored, so such a row opens visible in Main. Only TAB, chord and lyric rows fold this way: staff tags (`<s1>`, `<rh>`, `<d>` …) never close, and a staff closer such as `</d>` is reported and read as nothing. A chord or lyric closer without its own opening row is reported the same way. Staves are kept on the Voices page as a view setting (Keep in page), which never writes the source. `<tb> … </tb>` keeps its own TAB block rules; octave signs never close.

`<fn> T | S | D |` keeps function interpretation: in C, its D labels G, while `<ch> D` labels D major. Do not rename a function row to `<ch>` without converting its meaning. The two rows say the same harmony in two notations, and the score shows each in its own: a `<ch>` row as chord symbols above the staff, a `<fn>` row as Roman numerals below the bottom staff (`<fn> D T` in C shows V and I, not G and C), whatever the global chord and Roman switches say. A function-row numeral is that row's chord: clicking it edits the row, and the notes view hides it like other chart rows. Bare legacy data tags followed by prose or literal tag examples remain protected text; use an explicit target for an unfinished or invalid chord draft.

A number inside a staff reference indexes the staves of that role. `S` and `S1` refer to the same staff. A bare staff tag such as `<s2>` selects that staff's first layer. A dot selects a layer within the staff. `<s2.2>` selects layer 2 and `<s2.1>` selects the same layer as `<s2>`. In `<ly2:s2>`, the first 2 indexes the lyric verses and the second 2 indexes the soprano staves. Omitting the verse number selects verse 1. Omitting the lyric target uses the preceding music line.

The colon in a lyric tag connects the verse on its left to the target on its right. The equals sign in a setting such as `<tempo=120>` separates the setting name from its value. Layer and staff indices start at 1. Existing colon-form and dash-form layer tags such as `<2:S>`, `<s-2>` and `<1-2>` remain readable.

## Numeric notes

1–7 select degrees of the current scale; 0 is a rest. Base C is C4.

8 lowers and 9 raises the preceding numeric note, up to seven octave steps within the MIDI pitch range. The editor displays one dot per step, grouped in pairs. Opposite directions cancel: 198 = 1 and 1998 = 19. Display puts rhythm last: accidental strokes, octave dots, receiving-tie tilde, rhythm underlines, dotted-duration apostrophe, then hold hyphens. For example, 19__ → 1̳̇. All combining marks stay attached to the numeral; spacing duration punctuation follows them. Backspace removes final holds one at a time, then the rhythmic dot and underline levels, then tie, octave and accidental information. Thus 1̳̇ → 1̲̇ → 1̇. Modifier input remains order-independent: 19_8 becomes 1_, and 19--8 becomes 1-- while retaining all hold beats. Existing documents using the former combining-mark order normalize without changing musical events.

# and b alter the selected scale degree. The spelling retains its letter, so flattening F-sharp can produce an F-natural rather than an arbitrary enharmonic spelling.

Each underscore halves the base quarter duration. The preview retains the baseline fourth shortening level (64ths); the manual's breve/whole/half/quarter/eighth/sixteenth/32nd examples are unchanged. A numeric apostrophe multiplies the base duration by 1.5. Each trailing hyphen adds one quarter-note beat.

~ marks the receiving note of a tie. That note repeats the same pitch explicitly. The preceding same-voice event must be contiguous and have the same spelled pitch set; invalid ties are reported. For SFB, numeric soprano and bass ties are validated separately. A preflight pass discovers which tagged layers need stable soprano/accompaniment/bass lanes, then realizes their entire input consistently before checking ties. Compact predecessor chords, melody and whole-bracket input can therefore supply the matching previous role. A needed generated bass role uses the existing lowest realized pitch; no bass note or octave is invented. Inner voices without a tie mark reattack. Receiving ties do not skip rests or explicit measure gaps. Function ~ remains sus4 and never creates a note tie. Partial member-tie generalization in an arbitrary bracket is not introduced by this change.

Parentheses enclose exactly three equal written numeric notes/rests and apply the 3:2 ratio. Other ratios, unequal groups and nesting are not inferred.

Spaces split beam groups. Adjacent short-note tokens share beams within a measure and voice. Notes inside a bracket sound simultaneously. Notes outside the bracket play before or after the chord, even when the tokens touch.

## Functional paths and spelling

A major/minor function starts at the tonic, subdominant or dominant. Later S/D shifts compose as fifth/fourth relations, enabling SS and DD.

| Operator | Root transformation | New triad |
| --- | --- | --- |
| p / P after major | Down a minor third | Minor / major |
| p / P after minor | Up a minor third | Minor / major |
| g / G after major | Up a major third | Minor / major |
| g / G after minor | Down a major third | Minor / major |
| N / n | Up one chromatic semitone and one letter | Major / minor |
| v after major | Up a major third | Diminished |
| v after minor | Same root | Diminished |
| v after diminished | Same root | Add diminished seventh |

Base/relation paths are limited to three letters. Diminished-quality v modifiers are counted separately so the manual's explicit DDvv example remains valid. Relationships after a diminished chord, where a new rule is needed, produce a notice.

Revision 2026-11-23: a new T/t, S/s or D/d starts a separate chord, except
exact uppercase DD and SS. TSD normalizes to T S D (three quarter chords),
TST to T S T, DSD to D S D, TT to T T and DDD to DD D. Relation suffixes
P/p and G/g may not repeat in one path; Tpp, TPP, TpP, Tgg and TgG are invalid.
DDG, SSp and TPg remain single paths. Rhythm closes the path: T_S_D_ is three eighth chords, never TSD with
three underlines. Keep touching shortened tokens touching for beams;
T_ S_ D_ explicitly separates their beam groups. Write suffixes
before rhythm (TP_, DDG_); T__ is a sixteenth and T___ a 32nd. N/n after a
rhythm mark starts its own chord too (N_n_ has two eighth chords).
N/n are chromatic operators, not the retired natural-sign note alias. In C,
`N` is Db–F–Ab, `n` Db–Fb–Ab, `Sn` Gb–Bbb–Db and `Dn` Ab–Cb–Eb.

DN is the raised dominant root; ND now separates into N D. The original path of each chord is preserved rather than canonicalized to an enharmonic alias.

| C-major root | Example |
| --- | --- |
| C | T |
| D-flat | N |
| D | DD |
| E-flat | SpN or tP |
| E | DP |
| F | S |
| F-sharp / G-flat | DDG / SN |
| G | D |
| A-flat | DN |
| A | TP |
| B-flat | SS |
| B | DG |

N' generates an augmented sixth with its letter spelling, not a minor seventh: D-flat–F–A-flat–B; DN' gives A-flat–C–E-flat–F-sharp.

The same final N/n spelling rule applies to n'. New input and current project
files preserve n as a function, including after a soprano (`1n`). Only older
native notation revisions migrate the former natural-sign n alias.

Play mode P/p/G/g are latched relation selectors, not note-producing keys.
Select one before or after a function; release keeps the selection, pressing
the same key clears it, and another relation replaces it. Case stays literal:
P then T gives `TP` (A major in C), p then T gives `Tp` (A minor). A relation
is written after the base function and before diminished v. DD/SS and the
three-letter limit still apply. Sounding notes stop when the note/function
is released.

The Play mode `v` selector appends one `v`. The `V` pad or **Shift+V**
selects the two-letter suffix `vv` for a fully diminished seventh. Both
choices stay active across chords. Press the active choice again to clear
it. In Script, type `DV` or `Dvv` for the same chord. Both normalize to
`D̸v`, and ASCII export writes `Dvv`. Uppercase `V` acts as a suffix
after a function. The Play mode selector applies that same suffix to
successive functions.

An active `V` supplies the diminished seventh. The separate `'` or `"`
selector resumes when `V` is cleared. Written SFB uses either `vv` or an
explicit seventh mark for the same chord.

## Twelve chord characters

| Input | C-root content |
| --- | --- |
| T | C E G |
| t | C E-flat G |
| tv | C E-flat G-flat |
| T99 | C E G-sharp |
| T~ | C F G |
| T9 | C D G |
| T" | C E G B |
| T' | C E G B-flat |
| t' | C E-flat G B-flat |
| tv' | C E-flat G-flat B-flat |
| tvv | C E-flat G-flat B-double-flat |
| T~' | C F G B-flat |

The v display uses a combining slash. Function 9/99 displays dots above, 8/88 dots below, and ~ a combining tilde. These marks have harmonic meanings on functions and numeric meanings on notes.

### Typed input and displayed script

These are script display forms, separate from chord names or realized notes.

| Type | Displayed script |
| --- | --- |
| `19T18.` | `1̇T1̣.` |
| `Dv` | `D̸` |
| `T_` | `T̲` |
| `TP_` | `TP̲` |
| `T9` | `Ṫ` |
| `T99` | `T̈` |
| `T8` | `Ṭ` |
| `T88` | `T̤` |
| `T~` | `T̃` |
| `TSD` | `T S D` |
| `T_S_D_` | `T̲S̲D̲` |

## SFB, upper-chord construction and bass structure

Order is Soprano–Function–Bass–terminator. Either outer voice can be omitted.

| Terminator | Closest structural bass |
| --- | --- |
| . | Root |
| , | Third/current second chord tone |
| : | Fifth |
| ; | Seventh |
| / | Second |
| Backslash | Fourth |

A figure chooses a bass in the closest register below the remaining upper tones. Reuse its harmonic pitch class once where possible instead of adding a fixed low-octave copy. A written soprano remains the highest pitch, including when preserving it and the requested bass requires two octave-separated copies of that class. 19T, is [1953]; 19T. is [19531]. T. is [531], T, is [5138], T: is [3158], and T; is [53178].

Slash / supplies a second-degree bass and displays I₄⁷ for a C-major triad; backslash supplies a fourth-degree bass and displays I₂⁷. The figures describe intervals above that bass, not the bass's own degree above the function root. Their written order is significant: T\ produces [5314̣], not [7521]. See HARMONIC_ANALYSIS.md for exact registers and MusicXML representation.

When only a bass is supplied, generate each remaining chord tone at its closest pitch above that exact bass. T18. is G3–E3–C3, [583818]. T38, is C4–G3–E3, [15838]. Do not keep the reference-octave upper chord when the written bass requests a different register. With both outer voices, preserve their exact pitches and generate between them. 5T1. is [531], 19T1. is [19531], and 19T18. is [195318].

The semicolon retains a seventh structure. An explicit seventh modifier determines it; otherwise T/D defaults from the original manual remain. A bass on the seventh supplies it once. A bare seventh preserves four distinct tones rather than receiving an extra fifth note. No general fifth-voice or contextual omission policy is inferred.

Preserving written outer notes and the required inversion takes priority over minimizing duplicates. In 19T., C5 and C4 serve different structural roles; [19531] is the minimum complete realization of that request.

Realization has at most four sounding pitches. A supplied soprano chooses the upper chord downward, with each needed tone once below it. A figure then positions its automatic bass closest below the remaining tones. If a figure's bass class is the soprano class, the lower copy is necessary to preserve both roles. A directly supplied bass always uses ordinary numeric pitch rules and takes precedence over automatic register choice. Invalid explicit outer bounds produce a notice instead of silently moving them.

Drop 2 lowers the second upper voice, and Drop 3 the third. A written bass matching the dropped voice of a full closed four-note chord supplies it once, preserving the remaining three upper tones. 19T858 is C5–E4–C4–G3, [193158], and 19T8838 is C5–G4–C4–E3, [195138]. This exact dropped/bass match is not a crossing. If a dropped voice genuinely falls below the specified bass, retain closed voicing and report the conflict. Ordinary bassless Drop operations still apply to their minimal chord.

## Timing

A numbered bar can change any document-wide time or key setting from its first beat. For example, `<m5><tempo=90><3/4><1=G>` sets quarter-note BPM, meter, and key at bar 5. Each setting lasts until its next change, across all staves. A line containing only numbered setting tags is a global declaration and does not move a staff's writing cursor. Bar changes are included in MusicXML and MIDI, including resets when performance jumps backwards.


The harmony starts at the first soprano onset. Its duration is the first soprano duration, otherwise the first bass duration, otherwise the explicit rhythm on the function, defaulting to one beat. T_ lasts half a beat when neither outer voice is given; an outer note retains priority over a function underline. It is not the sum of a group.

| Input | Harmony duration |
| --- | --- |
| 1T | One beat |
| 1_T | Half a beat |
| 1__T | Quarter of a beat |
| 1_3_T | Half a beat |
| 1__2__3__4__T18. | Quarter of a beat |
| 1__2__3__4__T_18_78_ | Quarter of a beat |

With only a soprano, its first duration also supplies every generated chord tone: 19_T displays [19_5_3_]. A compound 5_6_T displays the initial chord [5_3_1_], lasting one eighth. The following 6_ remains a separate melody event. The harmonic event does not sustain for the sum of the soprano group or receive extra reattacks. With a written bass, the initial soprano and generated inner tones still form a single upper chord in MusicXML voice 1. Later soprano notes continue alone in that voice. The bass uses voice 2 and retains each written duration. 19_29_T1. has C5/G4/E4 eighths at zero, D5 eighth at half a beat and a C4 quarter bass at zero. 5_6_T1. has initial G4/E4 eighths, then A4 eighth, over a C4 quarter; its initial summary is [5_3_1]. Note-specific source spans select each written outer note or the function for generated inner notes. Internal tie roles are coalesced for notation with note-specific tie masks.

A mixed-rhythm generated bracket is a compact lane summary, accompanied by continuation and bass details. It is not a new bracket-input grammar: the source remains SFB and the event model retains separate onsets and lengths. The user authorizes automatic layer optimization only when it is logically determined. Direct mixed-rhythm bracket input is deferred because duration patterns alone cannot distinguish sequential melody from simultaneous tones. Such input retains its text, reports the ambiguity and generates no guessed chord event; the former first-tone-duration fallback is removed. Equal-duration bracket chords keep their existing simultaneous meaning. See LAYER_INFERENCE.md.

Compound groups require explicitly shortened numeric notes. 1234T is rejected rather than retroactively binding bare notes to one harmony. Separate soprano, bass and harmonic lanes preserve the specified note lengths. A subsequent SFB event starts after the longest of those lanes; broader overlapping phrase syntax remains open.

## Model and exports

ParsedScore carries pickupTicks, raw input, canonical ASCII, normalized display, settings, source spans, parts/layers, timed events, harmony objects and warnings. A Harmony retains its path, spelled root/tones, supplied outer voices, realized pitches, separate upperVoices and optional realizedBass, inversion, onset and harmonic duration. The supplied bass field remains separate from an automatic realized bass, so omission is distinguishable from explicit input. Combined upper chord events retain noteSources for exact source selection.

Explicit bass rhythms and octaves are read by the same note parser as soprano, melody and bracket notes. Closest automatic basses and compact upward generation supersede the former fixed-lower-register shorthand equivalences. Do not change written outer voices to repair an invalid fit.

MusicXML contains global measure-system directives, voice/backup for layers, exact durations, ties, time modification for triplets, native chord/Roman analysis, exact upper chord-name labels and source metadata. Audio consumes the same event model, merging validated tie receivers for scheduling.

Direct score pitch, octave, rhythm and function editing updates the source in the unified application. Automatic analysis uses the twelve chord characters and twelve structural phases from the manual, represented by standard MusicXML root/numeral, kind, inversion, bass and degree elements. The user's choice is automatic display, with no additional analysis-input syntax. Unsupported phases are not guessed. Original function paths stay in the harmony model and source metadata.

Playback seeks from the current source position or the exact clicked score fragment. Ties are merged for audio before clipping sustained events at the seek timestamp. Input sound auditions completed musical edits after a user interaction, with an opt-out toggle. Neither interaction changes notation timing.

General non-destructive inner-tone overrides for independently timed lanes, reverse MusicXML inference and contextual suspension analysis remain separate future work.

## Editor transformations

Tab inserts a real tab character; multiline Tab/Shift+Tab indent or outdent the selected source lines in one undoable operation. This is editor whitespace, with the existing beam-group semantics.

Selecting a uniform SFB or explicit chord exposes its real pitches as a bracket, e.g. 5T1. → [531]. Applying changed pitches replaces the entire event with explicit simultaneous input, retaining the original rhythm, dot, hold extensions and octave region. Mixed rhythmic SFB groups and unequal member tie marks cannot be flattened. Native version-1 project files may include chordEdits records with original, replacement and key strings; ordinary scripts contain only the resulting source. The optional archive preserves function provenance without inventing analysis for a modified bracket. Undo/Redo, draft recovery and import include the archive.

Score chord names use a bare root for a major triad, preserving m/maj7/7 distinctions and standard ASCII quality names. Internal 5/3, 6/3 and 7/3 phases display as no figure, 6 and 7; all twelve phase identifiers remain stored. T9 remains the existing suspended-second pitch set and is labeled sus2. Generated layer silence uses forward elements without rest glyphs when redundant; explicit 0 notes and one common staff rest remain.

Format bars is explicit and undoable. It computes the meter length from both numerator and denominator, using the same pickup-aware measure grid as score/export. Numerators 1–16 and denominators 2/4/8/16 are supported. Rebuilding old separators uses written durations rather than padding inferred from obsolete bars; explicit numeric rests and measure tags are authoritative. Final incomplete bars remain open. Structural tags and complete lexical groups retain their order. Numeric/chord quarter-hold runs may split across bars without adding attacks. Indivisible groups can carry across a text boundary while remaining one source object; the score still supplies the actual barline. Unknown rows do not block formatting of valid rows. Event/notation checks and one-step Undo guard the transformation.

Rhythm styling rewrites selected note atoms using existing underscore/combining-underline notation. It preserves pitch spelling, octaves, dots, ties and grouping spaces. Chords and equal triplets are styled together. Selecting a function styles its SFB outer notes as well. Selected duration extensions are replaced only with their selected owning event; unselected separate holds remain. Compound SFB groups cannot be restyled as bare quarter notes because that would create the rejected 1234T form. One operation makes one undo entry.

Smart octave is an optional input assist for new standalone melody digits, scoped to their layer, including SFB soprano notes. It selects the nearest sounding octave within the existing -3..+3 range; ties favor the preceding written octave, then the smallest absolute octave offset. Rests do not erase the previous melodic anchor. A freshly inferred octave is visible immediately. Explicit 8/9 commands replace that fresh inference instead of adding to it; later manual editing uses normal literal octave semantics. Function entry retains a fresh octave inference as ordinary written source. Later melody/soprano input can use the previous SFB soprano as its anchor. Explicit bass pitches are not inferred by smart octave. Chords, triplets, pasted groups and existing music are not bulk-transposed. The assistant is off by default.

Smart beat copies the previous numeric note/rest's written rhythm, dotted flag and trailing hyphens in the same layer. It does not inherit tie, accidental or pitch marks. It writes the same modifiers into new melody, rest and SFB outer-note atoms, including compound bass groups. A fresh automatic duration is replaced by the first explicit duration command, then normal commands accumulate. Pasted groups, existing selections, chord and tuplet input remain literal.

The register set by an octave sign is absolute (+1, −1 or 0) and belongs to the voice where it is written. It lasts until the next sign in that voice: `<+0>` (or `<-0>`) returns to the normal register, and another `<+8>` or `<-8>` replaces it. Signs never stack, and no closing tag is needed. A sign written before the first voice tag is the default for every voice until that voice writes its own sign. `</+8>` and `</-8>` are not octave grammar: they are reported and change nothing. Numeric atoms and functional realizations are transposed once after ordinary pitch/voicing calculation. Their spelling, rhythm, function path and source tags remain stored. Rests do not transpose. Playback and MusicXML use the resulting pitches. Score writes the corresponding 8va/8vb line at the affected notes. A positive register uses a MusicXML downward display shift and a negative register uses an upward display shift. [MusicXML octave-shift](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/octave-shift/) Smart octave follows the written contour; the region uniformly adds its own offset.

Shared-staff layer stems are chosen per measure from the active lanes. Soprano/bass use up/down; other outer layers follow layer order. A middle layer uses mean pitch against the staff's middle line for its clef. The direction remains stable within a measure and across a split/tied fragment's voice identity. Rests and whole notes do not receive stems. No additional keyboard stem syntax is introduced.

Ghost previews contain only modifier glyphs on an invisible blank base. They are outside the source and never become events. The native caret is retained; previews have no animation or numeric status box. Smart octave previews its current register, resolving the exact nearest octave only after a degree is typed.

## Smart realization policy

See SMART_VOICING.md for the implemented candidate bounds, ordered omission/doubling rules, connected-phrase optimization and manual post-processing workflow. <voicing=shell> T" yields [731] while retaining Cmaj7 as the chord's identity; the fifth omission is stored explicitly. Smart off retains all earlier literal-register and minimal-voicing examples unchanged.

Native version-1 projects may additionally store analysisDisplay with chord/roman defaults and source-anchored overrides. Plain script files contain notation, not display preferences. Repeated or edited event anchors are remapped only when their identity is determined; removed or ambiguous anchors are dropped rather than applied to another event.


## Note-view amendment — 1 November 2026

Withdraw <n> input mode. View as notes projects numeric/SFB source as key-spelled lowercase letters. The 1 November update permits direct editing: map absolute letter accidentals to key-relative numeric alterations, preserve untouched functional paths and fix edited uniform brackets with original-function provenance. Independent rhythm/tie groups remain editable SFB instead of being flattened. An unfinished edit stays a local draft until completed or cancelled; exports wait for completion.

## Conversion and export amendment — 1 November 2026

A selected bracket can be converted to a verified function, optionally on the closing bracket. [531] becomes T in C major. Exact sounding notes, spelling, complete document timing and ties must match under the current Smart mode. Unsupported or unsafe sets stay explicit. This is a chosen functional interpretation, not inference of a unique original path.

Offer one MusicXML export: MuseScore-compatible 3.1 with native upper chord symbols and exact lower Roman staff text. The renderer may use internal MusicXML 4.0 numerals without exposing a format selector. Retain source/analysis metadata and label visibility. UTF-8 text, type-1 MIDI and paginated A4 PDF derive from the same source/event model. No new text grammar is introduced for these outputs.


## 2 November 2026 amendment — authoritative over conflicting older rules

- Numeric marks are parallel-major-relative and are always literal, including in minor keys: C-minor `3b` is E-flat and a bare `3` is E. Nothing is lowered automatically, the natural sign is retired (an old ♮ is read as no accidental) and `b#` reduces to the bare degree. The old h/n note aliases are removed from new input. Current n is a minor chromatic function; only older native notation revisions convert the retired natural-sign n alias. Native files before revision 2 migrate relative-minor accidentals, revision 2 `b#` naturals collapse, and new saves record notationRevision=3. Plain text has no revision marker.
- Smart UI replaces Shell with independent <fifth=omit|keep> and <doubling=omit|allow>. Old Shell tags retain compatibility. Optional fifths may yield, while written outers, altered fifths, inversion requirements and guide tones remain protected. Holds extend the preceding context.
- Every functional object projects actual notes in note view, including independent rhythms/ties. Untouched groups keep SFB; changes write explicit notes and archive the original.
- Contiguous soprano–[uniform chord]–bass, e.g. 19_29_[5_3_]18, encodes sequential outer roles with independent duration. Spaces end binding. Mixed member durations inside brackets remain deferred. Literal five-note input is retained; automatic realization stays within four voices.
- Receiving member ties sustain common spelled pitches only. A leading bracket underline uniformly subdivides its members. [531] [̲641̃] sustains C while A/F attack.
- `1234 | % |` repeats the previous full measure in the same voice. Write `%` alone in its measure. Consecutive repeat measures are allowed.
- |: ... :|*N gives N total plays (legacy `:|xN` is also accepted), default2, range2–16, bounded nesting; || is a double bar. Boundaries close measures. Audio/MIDI perform repeats; XML/PDF retain signs.
- Use `|>` before the first ending and `:|` at its end. The second ending begins after that repeat sign. Use `>|` at the end of a multi-bar second ending for an open right edge, or `>||` for a closed bracket with a right hook. An unmarked second ending runs for one bar and has an open right edge.
- A bar tag can carry a form instruction, e.g. `<m2><segno>` or `<m8><D.S. al coda>`. Segno and coda mark the first beat of that bar. D.C., D.S., Fine and To Coda act after its last beat.
- Use `<d.c>`, `<D.C. al fine>`, `<D.C. al coda>`, `<D.S.>`, `<D.S. al fine>`, `<D.S. al coda>`, `<segno>`, `<coda>`, `<fine>`, and `<to coda>`. One return instruction is supported per score. After a return, ordinary repeated passages use their last pass, including the second ending.
- For a movement within a longer script, `<m340>{DC al fine from m237}` returns to `<m237>` after the last pass of the repeat that ends at `<m340>`. It plays the returned passage through its Fine and then resumes with the bar after the D.C. Use the ordinary script measure anchors. A pickup is `<m0>`.
- The explicit section order (`@[>ABBA]`) takes playback priority when both systems appear in one score.

- (Superseded by the 3 November amendment below.) Italic/slur and bold/accent text syntax and controls were removed in 0.13.0. Parentheses remain tuplets. <groove=straight|swing|inegal> affects performance only: Swing2:1 eligible eighths/offbeat accents; Inégal3:2/weak quarter beats. Tuplets remain exact.
- Ensemble distribution (Distribute voices) has been removed from the current application. Older native projects keep their stored arrangement provenance so the original functional analysis still displays; an independent B staff still determines sounding inversion.

See USER_MANUAL.md and SHORTCUTS.md for the current complete interaction rules. Earlier statements offering keyboard emphasis, retaining function letters in compound note view or offering a Shell checkbox are superseded.

## 0.13.0 interaction clarification — latest authority

Selection octave down/up uses Control+Option+8/9. Selection breve/whole/half/quarter/eighth/sixteenth/32nd uses Control+Option+1/2/3/4/5/6/7. Do not intercept text arrows, Command-arrow navigation, Control+Shift digits or bold/italic shortcuts. Score-specific plain arrows/duration digits run only while Score editor is focused outside text fields. All views use the same source-backed events and spelling.

Remove the on-screen input keypad and export-format selector. Templates, Input examples and Presets are separate starter categories. A fresh document has one empty staff. Playback uses Wave synthesis, with staff presets describing layout rather than sampled instruments. Visible pressed/selected states identify active tools and guides.

## Script expression syntax

A lyric line starts with `<ly>` and follows the preceding music line. Closed with `</ly>` (or `</ly:s2>` for `<ly:s2>`), it may continue over several lines as one row. Use `<ly:s2>` to attach to the latest preceding line with attacks in S2, or `<ly2:s2>` for its second verse. `<ly:d>` and `<ly:r>` label drums and percussion, including sticking such as `R L R L`.

The script holds melody, rhythm and harmony. Opening older documents removes their script articulation delimiters. The counted repeat spelling is `:|*N`. Import preserves repeat stars, lyric skip markers and stars in metadata/comments. Legacy `:|xN` is also accepted.

MusicXML expression marks stay attached to score events and are stored in the project.

## 3 November amendment: the note script (View as notes)

The numeric script is relative (degrees of the key); the note script is absolute. They translate into each other.

- Notes are lowercase `c d e f g a h`; `h` is B. Bare letters follow the current key signature. In E major, `e f g` writes E–F♯–G♯. Use `♮` to write a natural, for example `f♮`. Written `#` and `b` specify the absolute sharp or flat spelling. Octave `8`/`9`, rhythm `_` `'`, tie `~` and holds `-` work exactly as with numbers.
- T, S and D are not typed in the note script. A function is written as a chord symbol in brackets with an international root: `[C] [Cm] [Cdim] [Caug] [Csus2] [Csus4] [Cmaj7] [C7] [Cm7] [Cm7b5] [Cdim7] [C7sus4]` (also `[Cmmaj7]`, `[C7sus2]`), e.g. `[Bbmaj7]`, `[F#m]`. Long spellings are accepted with the same meaning: `maj` = nothing (`[Cmaj]` = `[C]`), `min` = `m` (`[Cmin]`, `[Cmin7]`, `[Cmin7b5]`, `[Cminmaj7]`); `maj7` stays the major seventh. Equivalent suffixes include `min7` / `-7` → `m7`, `M7` / `Δ7` / `△7` / `^7` → `maj7`, `min7b5` / `ø7` / `h7` → `m7b5`, and `°7` / `o7` → `dim7`. Accepted source spellings survive typing, paste, Undo, view changes and project save/reopen. Format Bars preserves the author’s spelling, as do the score and chord chart. This preserves its pitches and voicing, and never rewrites literal lyric text. Uppercase after `[` means a chord symbol; lowercase means literal notes (`[gec]`).
- `[C/E]` asks the engine for that bass (the terminator `,`); `/` and `\` figures appear as `[C/D]` and `[C/F]`. Letters written against the bracket are the soprano and bass: `e9[C]c8` = `39T18.`. A letter typed right after `]` becomes the bass; leave a space for a new melody note. Drop voicings show as `[C drop2]` / `[C drop3]`. Function rhythm follows the bracket: `[C]_`.
- Untouched chords keep their original function path. A new or edited symbol takes the conventional path for the key (Tp, Sp, Dp, DD, tP, DP, Dg, …), otherwise the shortest path of up to three letters with the same spelling; a chord with no path is refused with a hint to write its notes.
- Harmonies with compound soprano/bass rhythms, ties or no standard chord name still show as literal notes.


## 4 November 2026 amendment — grace notes and trills (supersedes brace event groups)

- `{ }` holds grace notes written against the note, chord or SFB they touch: `{2}1`, `{32}1`, `{2_}1`. Grace notes take no written time; one unmarked grace is a slashed eighth, several are beamed sixteenths, and written rhythm marks choose the value. Playback puts them on the beat, a 32nd each (at most half the note).
- `{tr}` trills the top note of the next event with the upper neighbour of the key's major scale (literal degrees); `{tr#}` / `{trb}` alter that neighbour; `{2tr}1` combines a grace note and a trill. Write the prefix directly before the note, including inside a tuplet, e.g. `(1_{tr}2_3_)`. The Score trill button adds or removes the same script ornament. MusicXML exports `<trill-mark/>` with an `<accidental-mark>` when the neighbour differs from the key signature.
- `{mo}` adds the plain symbol (upper neighbour); `{mo/}` adds the symbol with a central stroke (lower neighbour). Both ornament the top pitch and play the main note, a neighbour from the current key signature, and the main note again inside the written duration. They export as MusicXML `<inverted-mordent/>` and `<mordent/>`, respectively. Existing `{im}` prefixes still read as upper mordents.
- `{mo+}` is the upward-ending upper mordent and `{mo~}` is the long upper mordent. Their distinct symbols export as `<inverted-mordent departure="above"/>` and `<inverted-mordent long="yes"/>`. Older `{mo/up}` and `{mo/long}` prefixes still open; MusicXML imports generate the short forms.
- The one-event brace groups `{soprano[chord]bass}` and layered `{[..][..]}` are retired; opening an old file removes those braces (layers become one bracket chord with the same notes).

## Score articulations

Use a brace prefix directly before a pitched note or chord to write articulation. For example, `{st}1` is staccato, `{te}2` is tenuto, and `{ac}[531]` accents a chord. Use `{ma}` for marcato and `{fe}` for fermata. The **{} Articulation** menu in Script tools writes these prefixes. Grace notes, trills and pitched tremolo also use their established brace prefixes. Select a chord and press Arpeggio in Score tools. The mark rolls the first attack from the lowest pitch to the highest without changing its written duration. TonalScript stores the mark with the score and includes it in MusicXML. Opening an older script moves its arpeggio prefixes into the score.

Write `{tm}` for 32nds, `{tm/}` for eighths, or `{tm//}` for sixteenths directly before a note, chord, or drum hit. For example, `{tm}1` repeats a pitched note in 32nds, `{tm//}[531]` repeats a chord in sixteenths, and `<d> {tm}s` writes a snare roll. The rate is independent of the host's written duration. The Tremolo menu beside Trill writes these same prefixes. MusicXML represents the subdivision with the number of strokes needed for the written note value. Legacy `{tm:2}` and drum slashes retain their original stroke-count behavior; `s/` still writes a cross-stick. In plain drum script, write `{t m}s` for two grace hits before a snare.


## 8 November 2026 amendment: soprano-driven completion

An unqualified function with a written soprano uses root-relative spelling to complete its chord: second → sus2, fourth → sus4, sixth → relative triad, seventh → matching major/minor seventh. In C: `1T 2T9 3T 4T~ 5T 6Tp 7T"`. Explicit chord modifiers take precedence. This replaces the implicit soprano-sixth seventh rule: `6T` supplies A–C–E, not A–C–E–G. Bare bass-sixth input and explicit seventh structures remain distinct. Source normalization commits on whitespace/barline or editor blur; the realized sound uses the same rule immediately, including Smart voicing. Exact written bass, octave, rhythm, tie and voice timing remain authoritative.

## Hybrid memo document amendment — 20 November 2026

User documents apply the boundaries in [Memo and tagged music documents](MEMO_AND_TAGS.md). Untagged memo text is literal and silent; musical staff/measure paragraphs, settings and silent chord/lyric data retain distinct scopes. Numeric/letter conversion and bar formatting preserve memo blocks. Native projects mark these semantics with `sourceMode: "tagged"`; the legacy musical-fragment API remains available to internal transformations.

### Chord names in chord charts and instruments

- The `<ch>` chart recognizes the [Strudel default chord-symbol vocabulary](https://strudel.cc/understand/voicings/#the-default-dictionary) with the TonalScript major-added-sixth exception. Case matters: `CM7` is major seventh, `Cm7` is minor seventh. Strudel pattern syntax and custom voicing dictionaries are not imported. The picker can copy supported root-position names such as `C^7`; it does not strip an authored slash bass for export.
- `C6` and the same major-added-sixth quality on other roots are not valid chord symbols. An automatic readout of C–E–G–A over C is `Am7/C`, the inversion of `Tp'` in C major. The automatic reader does not offer `C6` or any alternate harmonic interpretation.
- The keyboard and fretboard share the same detector. Standard and Jazz spelling choices change only the label. An authored spelling such as `C^7` or `CM7` is kept. **Add to score** writes one label at the current position when it is empty, without inserting or replacing notes.
- Chart-only extensions use explicit accompaniment generation when they do not have a supported four-voice function. Tone sets are TonalScript interpretations, not a promise of matching Strudel's exact register or voicing.
