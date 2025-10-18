In `src/range.scd`
* `~getChordDegreeArrays` should become obsolete, since the new library will be capable of returning a Dictionary with the necessary chord data.

In `src/chordrules.scd`
* `~checkChordPosition` will have to be modified to account for third invertions and extended notes as bass. Additional flags should be created to address this:
  * \enforceThirdInversion
  * \enforceNinthInBass (fourth inversion)
  * \enforceEleventhInBass (fifth inversion)
  * \enforceThirteenthInBass (sixth inversion)

* The new library will allow users to use slash notation to indicate the bass note. Provided the bass note is part of the chord, as described by the segment of the chord symbol that anticipates the slash. This information will be used when generating rule profiles. 

* `~checkNoteDuplicates` can remain as is if the plan is to maintain the number of voices and simply compound lines to produce chords with more than four notes. The alternative is to allow for a greater number of voices, in which case this function would have to be modified to accept duplication of more than one note, while ensuring the chord is complete and remains balanced. 

* `~checkParallelOctaves` Checks for an octave in both chords. With a four part voice only one octave is possible within each chord. With more voices more octaves might appear.

* `~checkParallelFifts` already checks for all possible fifths in a chord, since, depending on the layout of notes, it is possible to have more than one (ex: root forms octave between bass and tenor, while alto plays the fifth. Both of the lower voices will form a fifth with the alto.).

In `src/backtrack.scd`

* In `~getChords`, the initialization of `data[\state][\nextChord]` will have to be done to an array of $n$ size. Where $n$ is the number of voices, as set in `data[\voice][\number]`.     