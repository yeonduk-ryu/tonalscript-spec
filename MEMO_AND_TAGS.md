# Memo and tagged music documents

TonalScript keeps one editable text document for notes and music. A new document starts empty. Text without a musical/data tag is a memo: digits, chord-like words, dates, punctuation, smart quotes and examples remain literal. It does not create notes, playback, syntax notices or an engraved score. The Note heading, writing font and Add staff action keep this state quiet.

Start musical rows with an explicit staff or measure tag. Settings tags configure the document; chord and lyric tags retain their separate silent data roles. Existing compact staff/layer tags and measure/section syntax remain supported.

```text
수업 메모: 다음 시간에 코드를 복습합니다.
2026-11-20 / 1234 / Cmaj7 / T S D

<tempo=120> <4/4> <1=C>
<m1>
<s> 1 2 3 4 |
<ch> C |
<ly> do re mi fa |

다음 수업 준비 사항을 여기에 적습니다.
1234
```

The first two and last two lines remain memo text. Only the tagged staff sounds. Chords and lyrics remain data associated with that music. A wholly musical continuation line belongs to its preceding tagged paragraph; a blank line or prose line ends that continuation. Prefer explicit staff tags on music rows when mixing prose and notation. Inline tag examples inside ordinary prose and fenced code examples remain literal. A top-level fence closes on its own line with the same marker and at least as many backticks or tildes as the opening fence. Only spaces or tabs may follow a closing fence.

The script reads like Markdown. `# Title`, `## Subtitle` and `### Composer` set the document names. Any other untagged line is plain text, silent and off the score, unless it sits directly under a music line with no blank line between. To put words on the score, write `<tx> … </tx>` on one line: inside a music row it marks that beat, `<tx> rit. </tx>` as its own row belongs to the first measure of the row above, and `<tx> <m5> rit. </tx>` names measure 5. The Score **Text** tool writes such a row, and editing, moving or deleting the text on the score updates it. Score text is saved in MusicXML.

Only musical scopes receive smart octave/rhythm/bar completion, note-modifier deletion, automatic voice continuation, music keyboard shortcuts, input audition and instrument Step writes. Native typing, deletion, Enter and Undo work in memo text. A real caret move into memo text can close its automatic music tools; temporary keyboard/browser blur still does not dismiss tools while the caret is in music.

123/cde changes musical notation while retaining memo text and caret positions. Whole-document bar formatting protects memo blocks, restores them, and validates the final sounding timeline before committing. Existing score engraving, voice timing, silent chord rows and lyric synchronization remain authoritative for tagged music.

New native projects carry `sourceMode: "tagged"`. This prevents memo lines and fenced examples from passing through legacy music migrations on reopening. Existing project formats retain their legacy migration path. Internal music-fragment APIs still accept compact untagged fragments for chord, instrument and transformation calculations; the user-facing document parser always applies explicit scopes.

Plain memo edits reuse an empty musical model for the same metadata and skip MusicXML/ScoreView generation. They scan text for scope boundaries without running the musical event/harmony pipeline. No new editor, renderer, timer or audio scheduler is introduced.
