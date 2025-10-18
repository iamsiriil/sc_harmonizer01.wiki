In `src/range.scd`
* `~getChordDegreeArrays` should become obsolete, since the new library will be capable of returning a Dictionary with the necessary chord data.

In `src/chordrules.scd`
* `~checkChordPosition` will have to be modified to account for third invertions and extended notes as bass. Additional flags should be created to adress this:
       * \enforceThirdInversion
       * \enforceNinthInBass (fourth inversion)
       * \enforceEleventhInBass (fifth inversion)
       * \enforceThirteenthInBass (sixth inversion)
