# Layer inference and musical priorities

The user's latest instruction permits automatic layer optimization when its meaning is logically determined, and explicitly permits deferral when it is ambiguous. The established bracket rule means simultaneous pitches. SFB supplies additional structural roles and independent outer-note sequences.

## Why a mixed bracket cannot determine sequence

Consider the proposed direct input [5_6_31]. Two interpretations of a future extension would produce different music:

| Interpretation | G4 onset / duration | A4 onset / duration | E4 and C4 |
| --- | --- | --- | --- |
| Four simultaneous tones with independent lengths | 0 / 1/2 beat | 0 / 1/2 beat | Both start at 0, last 1 beat |
| Sequential upper melody and sustained accompaniment | 0 / 1/2 beat | 1/2 / 1/2 beat | Both start at 0, last 1 beat |

The pitch/duration text does not encode the different A4 onset. Matching the sum of two eighths to a quarter cannot decide the intended interpretation. Pitch ordering cannot decide it either: simultaneous seconds and voice crossings exist. The required distinction is an onset or a role, not a duration sum.

Direct mixed-rhythm bracket inference is therefore deferred. The parser keeps the written source and explains the ambiguity without creating a guessed event. It no longer replaces every duration with the first note's duration. Equal-duration brackets retain their simultaneous meaning.

## Supported deterministic method

SFB already provides the missing information. In 5_6_T1., 5_6_ is an ordered soprano sequence and 1 is a quarter-note bass. The 1 November correction makes the function's inner tones share the first soprano duration. Voice 1 starts with a G4/E4 eighth chord, then continues with A4 eighth. Voice 2 contains only the C4 quarter bass. Its initial summary [5_3_1] is descriptive; it is not accepted as ambiguous direct bracket input.

The same note timeline can be written with explicit source layers:

~~~text
<1> [5_3_] 6_
<1.2> 1
~~~

The SFB form additionally preserves its original function. Written bass notes always keep a separate lane, including when their durations match the soprano. Independent ties are validated by role and coalesced into the same upper notation voice with per-note tie flags. Explicit user voice tags are preserved; reducing the number of voices is not a reason to erase them.

Safe optimization requires known onsets and durations, compatible tie state, retained pitch spelling and exact source selection. Only generated events with compatible roles are grouped. An optimization must not move a written note, change its duration, infer a missing onset, or force an ambiguous source into an apparently playable chord.

## Bassless compound soprano

For 5_6_T there is no written bass duration. The first soprano note supplies the harmonic duration, so the initial chord is [5_3_1_] for one eighth. The following 6_ keeps its own onset and length. The table displays Initial chord and separately lists the soprano continuation. It does not stretch the harmonic event to the sum of the soprano group or automatically repeat the harmony.

## Priority before minimality

Literal outer pitches, written rhythm and functional spelling are preserved. The required inversion structure is satisfied within those bounds; generated registers and duplicate counts are optimized after that structure. Drop operations also respect the specified outer bounds. Impossible ranges and the four-pitch ceiling retain their existing notices instead of silently moving an external note.

In 19T. the soprano is C5 and the root-position bass must be C below the other voices. The nearest solution is C5–G4–E4–C4, [19531]. The two Cs serve different structural roles. In 19T, the nearest E4 already supplies the third, giving C5–G4–E4, [1953]. These are different requests, so minimality must not collapse them into the same result.

0.12.0 touching soprano–[chord]–bass supplies explicit roles without ambiguous mixed-member rhythm inference. Spaces separate sequential independent objects.
