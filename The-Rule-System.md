Harmonizer 01 is a rule-based harmonizer for SuperCollider, built on classic harmony principles. The purpose of this project is to translate many of the rules that guide voice leading in four-part harmony into code, thereby constraining the backtracking process. It is important to note that these rules are not monolithic: they are often products of theoretical constructs and conceptions that vary with time, context, taste, and aesthetic sensibility.

The primary source informing and shaping the rule system is Arnold Schöenberg’s [*Theory of Harmony*](https://archive.org/details/SchoenbergArnoldTheoryOfHarmony). This project is not intended to replicate every aspect discussed in the book exhaustively; rather, it draws from it as a solid reference and guide.

The rule set, currently being implemented into code is:

| **Rule** | **Implementation Flag** | Description |
|----------|-------------------------|-------------|
| Voice crossing | `\enforceVoiceCrossProhibition` | Determines whether crossings between voices are allowed |
| Melodic intervals | `\enforceMelodicIntervals` | Determines which melodic intervals are prohibited |
| Voice range | `\enforceVocalRange` | Determines the register of each voice | 
| Common tones | `\enforceCommonTones` | Determines whether common tones between chords should remain in the same voice |
| Parallel octaves | `\enforceParallelOctaves` | Determines whether parallel octaves are allowed (does not account for hidden octaves) | 
| Parallel fifths | `\enforceParallelFifths` | Determines whether parallel fifths are allowed (does not account for hidden fifths) |
| Note duplication | `\enforceNoteDuplicate` | Determines whether a note duplication rule should be enforced |
| Root duplication | `\enforceRootDuplicate` | In conjunction with note duplication, determines that the root should be repeated |
| Third duplication | `\enforceThirdDuplicate` | In conjunction with note duplication, determines that the third should be repeated |
| Fifth duplication | `\enforceFifthDuplicate` | In conjunction with note duplication, determines that the fifth should be repeated |
| Chord position | `\enforceChordPosition` | Determines whether a specific position should be enforced |
| Root position | `\enforceRootPosition` | In conjunction with chord position, determines that root position should be enforced |
| First inversion | `\enforceFirstInversion` | In conjunction with chord position, determines that first inversion should be enforced |
| Second inversion | `\enforceSecondInversion` | In conjunction with chord position, determines that second inversion should be enforced |


| Rule |	Implementation Flag |	Description |
|------|----------------------------|---------------|
| Voice crossing |	\enforceVoiceCrossProhibition	 | Determines whether crossings between voices are allowed |
| Melodic intervals |	\enforceMelodicIntervals	 | Determines which melodic intervals are prohibited |
| Voice range |	        \enforceVocalRange	         | Determines the register range of each voice |
| Common tones |	\enforceCommonTones	         | Determines whether common tones between chords should remain in the same voice |
| Parallel octaves |	\enforceParallelOctaves	         | Determines whether parallel octaves are allowed (does not account for hidden octaves) |
| Parallel fifths |	\enforceParallelFifths	         | Determines whether parallel fifths are allowed (does not account for hidden fifths) |
| Note duplication |	\enforceNoteDuplicate	         | Determines whether note duplication rules should be enforced |
| Root duplication |	\enforceRootDuplicate	         | In conjunction with note duplication, specifies that the root should be repeated |
| Third duplication |	\enforceThirdDuplicate	         | In conjunction with note duplication, specifies that the third should be repeated |
| Fifth duplication |	\enforceFifthDuplicate	         | In conjunction with note duplication, specifies that the fifth should be repeated |
| Chord position |	\enforceChordPosition	         | Determines whether a specific chord position should be enforced |
| Root position |	\enforceRootPosition	         | In conjunction with chord position, specifies that root position should be enforced |
| First inversion |	\enforceFirstInversion	         | In conjunction with chord position, specifies that first inversion should be enforced |
| Second inversion |	\enforceSecondInversion	         | In conjunction with chord position, specifies that second inversion should be enforced |