# Verified first scores

These short examples were written for this bundle. Download or copy a script and open it in [the editor](https://app.tonalscript.com/editor/).

| File | Demonstrates |
| --- | --- |
| [Soprano and lyrics](examples/soprano-lyrics.tonalscript.txt) | Relative melody, silent chord labels and Korean lyric syllables. |
| [Piano hands](examples/piano-hands.tonalscript.txt) | Relative pitches with separate right and left hands. |
| [Guitar TAB](examples/guitar-tab.tonalscript.txt) | A physical six-course fingering and its tuning. |
| [Drums](examples/drums.tonalscript.txt) | A kick and snare pattern in a drum lane. |
| [SFB](examples/sfb.tonalscript.txt) | A basic T–S–D–T progression with written outer voices. |

[Expected diagnostics](expected.json) give the public, machine-readable score-check summaries from the reference engine. The file names are relative to this directory. They are small test inputs, not a training corpus or a score render. In a TonalScript app checkout run `npm run --silent score:check -- --files-from /path/to/tonalscript-spec/ai/examples-batch.json` to reproduce them.
