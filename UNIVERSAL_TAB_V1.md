# Universal TAB Grammar v1.0

Script and Score share physical course placements. Ear and Sight use the existing musical model. Written pitch, SFB, voice, lyric and rhythmic values stay in their respective layers. An attack with no physical assignment can be arranged automatically. An authored course and fret is a lock.

## Writing TAB

```text
<guitar>
<tuning=E2 A2 D3 G3 B3 E4>
<capo=2>
<tab>
{-32010}- {-02210}- | {133211}- {320003}- |
</tab>
```

The example sounds a whole tone above the same shapes on an uncapped guitar. Braces contain one slot per **fretted course**, in descending physical course order. A slot of `-` makes no new attack. It does not send an instruction to damp another voice or cancel its written duration. A slot of `x` plays a dead attack. A pitched ghost note uses the existing articulation notation. All skips advance time according to the existing rhythmic syntax. TAB-only cells generate pitches from their tuning. Single notes, chords, arpeggios, rests, ties and tuplets use the ordinary Script clock.

| Fret | 123 | CDE | Fret | 123 | CDE |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | a | 12 | 0̇ | ȧ |
| 1 | 1 | b | 13 | 1̇ | ḃ |
| 2 | 2 | c | 14 | 2̇ | ċ |
| 3 | 3 | d | 15 | 3̇ | ḋ |
| 4 | 4 | e | 16 | 4̇ | ė |
| 5 | 5 | f | 17 | 5̇ | ḟ |
| 6 | 6 | g | 18 | 6̇ | ġ |
| 7 | 7 | h | 19 | 7̇ | ḣ |
| 8 | 8 | i | 20 | 8̇ | i̇ |
| 9 | 9 | k | 21 | 9̇ | k̇ |
| 10 | A | l | 22 | Ȧ | l̇ |
| 11 | B | m | 23 | Ḃ | ṁ |
| 24 | 0̈ | ä | | | |

The base alphabets are case-sensitive. One combining dot U+0307 adds 12. One diaeresis U+0308 adds 24. NFC and NFD spellings have the same meaning. A second combining mark, mixed alphabets, fret 25 and an instrument-specific out-of-range fret are invalid. The active 123/CDE view changes the spelling of frets while preserving source ownership and timing. For example, `{8AA988}` and `{illkii}` store the same high C shape. The diagram may print position 8. The Script has no internal position offset.

## Physical instruments, strings and tuning

Use a physical instrument tag before its TAB block. A short instrument block can extend to the end of the document. Use `</tab>` and an explicit staff such as `<g1>` or `<g2>` around multiple instruments or when returning to other music. The legacy explicitly scoped `<tab>…</tab>` continues to work.

| Instrument configuration | Tag | Default course layout in the instrument-led grammar |
| --- | --- | --- |
| Classical, steel-string and electric guitar | `<guitar>`, `<steelguitar>`, `<cleanguitar>` | 6 fretted; explicit tuning can describe extended ranges |
| Bass guitar | `<bass>`, `<fingerbass>`, `<acousticbass>` | 4 |
| Ukulele | `<ukulele>` | 4, high-G reentrant |
| Mandolin | `<mandolin>` | 4 unison pairs |
| Baroque guitar | `<baroque-guitar>` | 5, reentrant, single first course |
| Renaissance lute | `<lute>` | 7 fretted |
| Baroque lute | `<baroque-lute>` | 13 total, 7 fretted |
| Archlute | `<archlute>` | 14 total, 6 fretted |
| Theorbo | `<theorbo>` | 14 total, 7 fretted, reentrant |

These are editable physical presets. The playback instrument catalog supplies sound separately. Use the actual tuning of the edition, especially for historical music. The archlute's G tuning uses the Lute Society's published course pitches. [Tuning reference](https://www.lutesociety.org/pages/lute-tuning)

New `<tuning=…>` lists absolute pitches from course N to 1. Brackets describe the strings of a single course. Thus `<tuning=[E2 E3] [A2 A3] [D3 D4] [G3 G4] [B3 B3] [E4 E4]>` has twelve strings and six TAB slots. A string sounded alone in a partially played double course needs additional performance information. A three-string course can be written as `[G3 G3 G4]`. The parser reads brackets inside the tuning tag separately from played harmony brackets.

Playing a locked course sounds each physical string in its tuning group. Two strings in unison share a notated pitch and have independent audio attacks and MIDI releases. A tie sustains both until its written end. Extra unison lanes in a MIDI file can use additional ports. Live output reports when the selected port runs out of pitched channels.

An optional `;fretted=7` inside the tuning tag specifies the number of stopped courses. Use `;frets=19` for the instrument's physical fret limit. `<capo=2>` raises the open pitches of stopped courses, including their partners. Written frets count from the capo. Open diapasons stay at their declared pitches. A legacy `<tuning:g1=G4 D4 A3 F3 C3 G2 D2;fretted=6>` retains its original **course 1 to N** order and its explicit six-course constraint. An explicit modern tuning enumerates every string. Paired strings are not added implicitly to a written list of single pitches.

## Open basses

With seven fretted courses, `{--00332}` plays the stopped-course chord alone. `{13/--00332}` adds open course 13. In CDE this is `{13/--aaddc}`. `{14/-------}` plays only course 14. The decimal prefix must identify an existing open-only course. The slash is interpreted inside this container and does not change SFB slash basses or note modifiers.

Legacy full-width shapes remain readable, including old shapes with several simultaneous basses. Internally each open-bass course has its own entry. The comma-list candidate `{8,14/--00332}` is reserved for a later grammar decision. No existing comma punctuation was repurposed. New single-bass cells use compact slash notation.

## Fingering ownership and editing

Inside a TAB scope, a cell immediately following an existing Pitch or SFB event attaches positions to that event. A fully specified cell must agree with the sounding voicing. A partial set of matching positions reserves those courses and lets the arranger find positions for the other notes. Invalid assignments retain a diagnostic. The engine does not pick substitute chord tones. Grace and expression prefixes outside TAB keep their established meaning. For a one-course tuning `{f} {5}` plays two attacks; a touching `{f}{5}` applies forte to one.

Source-only copying and interchange use verified course placements. A project can retain score data outside the writable alphabet, including an external fret above 24. A conflicting pin cannot be silently promoted to writable Script. The editor keeps the source and retained interchange data available for correction. Transposing measures that contain written or saved locks leaves the selection intact and reports the conflict. An explicit retuning changes what a fixed physical position sounds like. An attached written pitch that disagrees with that tuning requires an explicit edit.

Modern TAB prints decimal frets with course 1 at the top. Italian TAB puts course 1 at the bottom. French TAB puts course 1 at the top and uses letters. These Score properties are independent of Script spelling. Standard MusicXML file exports use physical course numbers across all three styles. Existing `.mscx`/`.mscz` and MusicXML inputs use the established conversion path. For Guitar Pro exchange, use a MusicXML export.

## Diagrams and interchange

Open **Instrument → Fretboard → Chord Diagram**. SVG and PDF run locally and share the same geometry. Fret wires end at the last fretted course; open-only basses remain visible. Authored fingers and barres can be rendered when available. External `songs` code uses documented single-digit starting positions 2–9 and relative fret digits 1–9. Muted attacks, wider ranges and other unrepresentable shapes use TikZ. An unplayed course becomes `X` in gtab. See the [diagram format and limits](UNIVERSAL_TAB_DIAGRAMS.md).

MusicXML `string` and `fret` carry the physical index and relative fret. Standard staff tuning has one pitch per line and a staff-wide capo. A paired or partially capoed setup may need standard notation for the sounding pitches. For source-included TonalScript XML, a verified source snapshot can restore that setup when re-export reproduces the file exactly. After an external edit the XML data takes precedence; keep the project or the original instrument Script for information a score exchange program cannot encode.

For measure copying, the editor first tries its normal multi-voice formatter. A simple physical TAB measure can also be copied with its tuning and course locks after reparsing confirms equivalent notes and positions. If surrounding notation or manual marks need a larger context, the editor keeps the source and explains why an isolated measure cannot be copied. Copying the complete Script preserves its authored scopes.
