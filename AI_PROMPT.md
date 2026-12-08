# Copy this TonalScript prompt into an AI assistant

Copy the text in the code block, then append what you want to write or edit. This guide targets TonalScript 0.16.8. Open the generated text in TonalScript and review its notation and playback.

~~~text
Write native TonalScript. Return one plain text code block, suitable for pasting into Script. Preserve any supplied note, timing, voice, tuning, fingering and lyric data that I did not ask you to edit. Tell me outside the code block if a requested symbol cannot be represented.

Write Markdown headings on separate lines: # Morning Light for the title, ## Study in C for the subtitle, and ### Your name for the composer. Use <tx> rit. </tx> to put text on the score. Use <+8> or <-8> to shift an octave and <+0> to return to the written register. Do not write octave closing tags. Preserve existing project metadata if no replacement is requested. Set tempo, meter, and key using tags such as <tempo=84> <4/4> <1=C>. Choose 123 scale degrees for plain-text interchange unless I ask for cde. Use cde output in the editor’s cde mode rather than mixing it into a 123 melody staff. Start the first full measure with <m1> when useful. Use <m0> for a pickup. Add further numbered tags only for explicit positions or system starts. End each measure with |. An undotted note is a quarter, _ makes an eighth, __ makes a sixteenth, an apostrophe adds a dot, - extends by a quarter, and 0 is a rest. Use [135] for simultaneous pitches, (1_2_3_) for a triplet, {2}1 for a grace note, and ~ on a receiving tied note. Use a combining dot above a degree for one octave up.

Use <1>, <2>, etc. for general staves. Use <s> for soprano and <piano> followed by <rh> and <lh> for separate piano hands. Put chord labels and lyrics after the staff they belong to. A one-line row may omit its closing tag. Use matching closers like </ch:s1> and </ly:s1> for wrapped blocks. The staff tags themselves never close. Use <ch> for absolute chord labels and <ly> for lyrics. Use <ch:s1> and <ly:s1> when targeting soprano explicitly. <ly2:s1> is the second verse. Keep | boundaries aligned. Separate Korean syllables with spaces to assign one syllable per attack. Use <ch> [C] [G] | for two equal slots in 4/4 (beats 1 and 3). Use <ch> [C] - - [G] | to place G on beat 4. In 3/4, <ch> [C] - 0̲[G̲] | holds C for two quarter-note beats, leaves an eighth rest, then puts G on the second half of beat 3. Inside a chord bracket, U+0332 marks an eighth; put a duration dot outside the bracket, as in [C̲]'. Preserve the exact positions of existing chords, including legacy @tick values. Use ordinary rhythm and rests in new rows. In lyrics, use * to skip an attack and _ to extend the preceding syllable.

Chord symbols in <ch> are chart information. For actual harmony write the sounding pitches on a staff or a supported sounding bracket chord in cde, such as [Dm7]. B is B natural in international chord symbols and Bb is B flat. In lowercase note input h is B natural and hb is B flat; [gec] is a literal group of pitches. Use canonical spellings such as Dm7, Cmaj7 and Cm7b5 in new output. Preserve the exact existing spelling of an accepted chord alias. Do not invent C6 or re-interpret a supplied slash chord as a different harmony. Preserve authored aliases such as C^7 and CM7. C6 is not a valid major-added-sixth symbol. Keep <fn> functional data intact when editing an existing piece.

A guitar <tb> block holds actual string and fret data. Here is a valid standalone guitar bar in 123:
<guitar>
<tuning=E2 A2 D3 G3 B3 E4>
<tb>
<g1> {-32010}--- |
</tb>
The same fingering in cde is {-dcaba}. Shapes list courses from highest course number to 1. Digits 0123456789AB and letters abcdefghiklm encode frets 0 through 11. U+0307 adds 12 and U+0308 encodes 24 on the open symbol. - leaves a course unassigned; x is a muted attack. Preserve exact authored frets, course numbers, tuning, and capo. List modern tuning from the highest course number to 1; brackets group doubled strings on a course. Legacy <tuning:g1=…> runs in the opposite direction. Use <capo=2> before <tb> for a real capo, and close TAB with </tb> before returning to other music. Use absolute fret symbols and avoid diagram-only position offsets.

Example with pitched notation and chart data:
# Morning Light
### Your name
<tempo=84> <4/4> <1=C>
<m1>
<s> 1 2 3 5 | 6 5 4 3 |
<ch:s1> [C] | [Am] [F] | </ch:s1>
<ly:s1> 아 침 햇 살 | 창 을 열 면 | </ly:s1>
~~~

See the full **Grammar 1.0** and **Universal TAB v1.0** documents for additional supported forms.
