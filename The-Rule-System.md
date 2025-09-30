> [!NOTE]  
> Page under construction

Harmonizer 01 is a rule-based harmonizer for SuperCollider, built on classic harmony principles. The purpose of this project is to translate many of the rules that guide voice leading in four-part harmony into code, thereby constraining the backtracking process. It is important to note that these rules are not monolithic: they are often products of theoretical constructs and conceptions that vary with time, context, taste, and aesthetic sensibility.

The primary source informing and shaping the rule system is Arnold Schöenberg’s [*Theory of Harmony*](https://archive.org/details/SchoenbergArnoldTheoryOfHarmony). This project is not intended to replicate every aspect discussed in the book exhaustively; rather, it draws from it as a solid reference and guide. For a more concrete listing of rules and principles extracted from the book, see the [Rule Implementation Guidelines](https://github.com/iamsiriil/sc_harmonizer01/wiki/Rule-Implementation-Guidelines).

<!-- For more detail see the Rule Implementation Guide-Lines -->

The rule set, currently being implemented into code is:

| **Scope** | **Enforcement Flag** | **Description** | **Implementation** |
|----------|-----------------------|-----------------|---------------------|
| Voice crossing | `\enforceVoiceCrossProhibition` | Determines whether crossings between voices are allowed | Implemented in `chordrules.scd/~checkVoiceSpacing` |
| Melodic intervals | `\enforceMelodicIntervals` | Determines which melodic intervals are prohibited | Defined in `dicts.scd/~data[\voice][\invalidIntervals]`, enforced in `range.scd/~resolveMelodicIntervals` |
| Voice range | `\enforceVocalRange` | Determines the register range of each voice | Defined in `dicts.scd/~data[\voice][\range]`, enforced in `range.scd/~getChordVocalRange` |
| Common tones | `\enforceCommonTones` | Determines whether common tones between chords should remain in the same voice | Implemented in `range.scd/~resolveCommonTones` |
| Parallel octaves | `\enforceParallelOctaves` | Determines whether parallel octaves are allowed (does not account for hidden octaves) | Implemented in `chordrules.scd/~checkParallelOctaves` |
| Parallel fifths | `\enforceParallelFifths` | Determines whether parallel fifths are allowed (does not account for hidden fifths) | Implemented in `chordrules.scd/~checkParallelFifths` |
| Note duplication | `\enforceNoteDuplicate` | Determines whether note duplication rules should be enforced | Implemented in `chordrules.scd/~checkNoteDuplicate` |
| Root duplication | `\enforceRootDuplicate` | Along with note duplication, specifies that the root should be repeated | Implemented in `chordrules.scd/~checkNoteDuplicate` |
| Third duplication | `\enforceThirdDuplicate` | Along with note duplication, specifies that the third should be repeated | Implemented in `chordrules.scd/~checkNoteDuplicate` |
| Fifth duplication | `\enforceFifthDuplicate` | Along with note duplication, specifies that the fifth should be repeated | Implemented in `chordrules.scd/~checkNoteDuplicate` |
| Chord position | `\enforceChordPosition` | Determines whether a specific chord position should be enforced | Implemented in `chordrules.scd/~checkChordPosition` |
| Root position | `\enforceRootPosition` | Along with chord position, specifies that root position should be enforced | Implemented in `chordrules.scd/~checkChordPosition` |
| First inversion | `\enforceFirstInversion` | Along with chord position, specifies that first inversion should be enforced | Implemented in `chordrules.scd/~checkChordPosition` |
| Second inversion | `\enforceSecondInversion` | Along with chord position, specifies that second inversion should be enforced | Implemented in `chordrules.scd/~checkChordPosition` |

The enforcement flags can be found in the dictionary [`dicts.scd/~rules`](https://github.com/iamsiriil/sc_harmonizer01/blob/master/src/chordrules.scd).