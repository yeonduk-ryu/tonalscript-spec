# TonalScript in five minutes

This is a tested subset of TonalScript Grammar 1.0, using the editor engine at `8c24cfb` (0.16.8). It documents working notation, not proposed syntax. See [the full specification](SPECIFICATION.md) for additional rules.

## Write and play

Paste this into the [TonalScript editor](https://app.tonalscript.com/editor/) in **Script**, check **Score**, then play it:

```text
# Morning Steps
<tempo=84> <4/4> <1=C>
<m1>
<s> 1 2 3 5 | 6 5 4 3 |
<ch:s1> [C] | [Am] [F] | </ch:s1>
<ly:s1> 아 침 햇 살 | 창 을 열 면 | </ly:s1>
```

| To write | Use |
| --- | --- |
| Relative pitches | `1 2 3` means C D E under `<1=C>`. |
| Absolute pitches | Switch to **cde** in the editor and enter `c d e` for C D E in C major. Bare letters follow the key signature. In lowercase note input, `h` is B natural and `hb` is B flat. In uppercase chord labels use `B` and `Bb`. |
| Rhythm | `1` is a quarter note, `1_` an eighth, `1__` a sixteenth, `1'` a dotted quarter, `1-` a half note and `0` a quarter rest. Use `\|` at the bar line. |
| Chords on a chart | `<ch:s1> [C] [G7] \|` puts two silent chord labels on soprano staff `s1`. |
| Sounding harmony | `[135]` sounds three pitches at once. In Soprano–Function–Bass input, `5T1.` sounds G4–E4–C4 in C major. |
| Lyrics | `<ly:s1>` targets the soprano staff. Separate syllables with spaces and align the bar lines with the music. |
| Other staves | Use `<rh>` and `<lh>` for piano hands, `<d>` for drums, and a `<tb>…</tb>` block for physical guitar fingerings. Start from the [checked examples](ai/README.md). |

Use Markdown headings for metadata: `# Title`, `## Subtitle`, and `### Composer`. Matching closers let chord and lyric rows wrap as shown above. Staff tags do not close. Use `<+0>` to reset an octave shift from `<+8>` or `<-8>`.

## Edit with an AI

1. Give the AI this quickstart or the [copyable prompt](AI_PROMPT.md), the existing source if any, and a specific musical request.
2. Ask for plain TonalScript. Preserve everything outside the requested change, including meter, staff links, chord spelling, lyrics, and tuning and fingering.
3. Check the result in the editor. Count beats, review pitches and lyrics, and listen. When a compatible project checkout is available, automated workflows can also run `npm run --silent score:check -- file.tonalscript.txt`.

This bundle does not provide a public CLI, API, or MCP server. The checker command above runs in a TonalScript application checkout. It checks parser and score-export diagnostics, not the sound, print layout, or the user's musical intent.
