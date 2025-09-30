> [!NOTE]  
> Page under construction

## Voice crossing

* Voice crossing should be avoided (p.40).

> The rule is flagged by `\enforceVoiceCrossProhibition`, and enforced with the function `~checkVoiceSpacing`. Currently the rule either applies to all, or none of the voices.

## Melodic intervals

* Successive leaps of a fourth, or of a fourth followed by a fifth, in the same direction, should be avoided in the bass (p.44).
> Not currently implemented. This would require a function to check the melodic movement of the bass across three successive chords. If implemented, it should be included as a progression rule.

* Leaps larger than a fifth should be avoided, except for octave leaps (p.45).
> Valid intervals described in `data[\voice][\validIntervals]`. The rule is flagged by `\enforceMelodicIntervals`, and enforced with the function `~resolveMelodicIntervals`. Currently there is no way of changing the listing of valid intervals dynamically, during backtrack. 

## Voice range
Current vocal ranges being implemented according to Schöenberg's *Theory of Harmony* (p.35):

* **Soprano**: C4 – A5 (MIDI 60–81)
* **Alto**: G3 – E5 (MIDI 55–76)
* **Tenor**: C3 – A4 (MIDI 48–69)
* **Bass**: E2 – D4 (MIDI 40–62)

> Voice registers are described in `data[\voice][\range]`. The function `~getChordVocalRange` filters MIDI chord note ranges, to that of each vocal register.

<!-- Voice spacing -->

## Common tones

* As a matter of principle, common tones should be maintained in the same voice (p.39).

> Common tone enforcement is flagged by `\enforceCommonTones` and enforced with the function `~resolveCommonTones`. Currently, it does not allow for common tones in the bass to be sustained, and, apart from the bass, it either sustains all existing common tones or none.

## Parallel octaves

* Parallel octaves are forbidden (p.61).

> This rule is flagged by `\enforceParallelOctaves`, and enforced with the function `~checkParallelOctaves` during backtrack.

## Hidden octaves

* Hidden octaves are permissible if they occur between two middle voices, or between the top and bottom voice (p.62).
* They work better if one voice moves by a leap of a fourth or fifth, and the other by step (p.62).

> In its current form, the rule system does not check for hidden octaves.

## Parallel fifths

* Parallel fifths are forbidden (p.61).

> This rule is flagged by `\enforceParallelFifths`, and enforced with the function `~checkParallelFifths` during backtrack.

## Hidden fifths

* Hidden fifths are permissible if they occur between two middle voices, or between the top and bottom voice (p.62).

> In its current form, the rule system does not check for hidden fifths.

## Note duplication

* The first tone to be considered for doubling is the root, then the fifth, and finally the third (p.36, 59).

## Chord position

## Root position

## First inversion

* The six chord should be avoided as an opening chord and never used as a closing chord (p.55).
* It should be avoided in stereotyped structures, such as cadences (p.56).
* Apart from these exceptions, it may be used unconditionally (p.56).

## Second inversion