### 2025-10-29
* The new dynamic library was moved to the repository `sc_harmonizer02`. Since a lot of changes were needed to integrate the library into Harmonizer 01, I've decided to keep 01 as is, as reference, move on to the next iteration of the project and take the chance to implement a few design changes to the program.
* The README file has been update.
* The `\enforceCommonTones` flag, now defaults to false. The program still assigns common tones, without removing all other candidate notes, which can diminish its ability to solve chord progressions.
* Assigning the parameters `out` to `'chord'`, with `sus` set to `true`, no longer triggers an error. Instead it prompts a warning and sets `sus` to `false` internally.
* Issues consisting of enhancement ideas, from Harmonizer 01, will, most likely, be passed on and implemented in Harmonizer 02.

---
### 2025-10-18
* Started working last week on a dynamic library for midi chord note ranges, to replace the current static library of triads. For the most part, the generative logic to get the ranges, note names and degrees, has been done. It's simply missing a mechanism to add extended notes (9ths, 11ths and 13ths). Next step before integrating into Harmonizer 01, will be the creating of a parser for chord symbols passed as input.
* Began annotating the source files, from the development branch, in places where changes will be needed to integrate the new library.
 
---
### 2025-10-07
* The program now allows the user to choose a per-voice or per-chord output format. This is achieved by a new argument `out` which can take values `'voice'` or `'chord'`.
* An additional argument was added `uni`, that takes a `boolean` value and determines if unisons are allowed or not.

---
### 2025-10-02
* Changes were made so that single chord progressions call `~getChords` directly, instead of `~backtrackProg`.
* The program was set to output single chord progressions as an array containing all voices - [_bas, ten, alt, spn_].

---
### 2025-09-25
* The issue with valid melodic intervals has been solved, and the fixtures for the unit-test to the function `~resolveMelodicIntervals` has been corrected to account for a greater number of exclusions.
* Vocal registers were changed to those proposed in Schöenberg's *Theory of Harmony*, for the sake of consistency.
* Additional implementation details were added to the page *Rule Implementation Guidelines*.
* The issue with the export system, putting notes into score in the wrong octave was resolved. It affected notes such as *B#* or *Cb*, that cross the limits of octaves (*B#3* = *C4* and *Cb4* = *B3*).

---
### 2025-09-24
* New page added to wiki, The Parsing System.
* A new merge was performed, between the Development and Master branches, to include the new validation system. The validation system is comprised of a series of test functions that assert argument validity, when calling on `~harmonizeProg`. Unit-tests and fixtures were also added to test the `~testArguments` function.
* I'm testing using a list of valid intervals, instead of invalid, as it was. It's simpler and requires a smaller sequences of numbers. The `~resolveMelodicIntervals` function was changed to include the method `select`, instead of `reject`. It's not giving me the same problems it did in the past, namely to interfere with the sustain functionality. An issue I didn't really understand at the time.
* Some remarks were added to the rules listed in *Rule Enforcement Guidelines*, pertaining to how these rules are being implemented.
* One last step was added to the page *The Range System*, describing the enforcement of common tones. 
---
### 2025-09-08
* All validator functions were tested, and the updated code pushed to the development branch.
* I want to finish all handler functions for `~harmonizeProg` before merging the development and master branches. I currently have `~testArguments` and `~initData`. Next step is to implement handlers for the parameters `sustain` and `score`. A new GitHub issue was created to this end.

---
### 2025-09-07
* While writing the wiki page *The Range Subsystem* I noticed, once again, the issue regarding the removal of invalid notes. Currently the program removes invalid notes from the `validNotes` sets, given a list of invalid melodic intervals for each voice. As it's currently set up, if any of the voices reaches either limit of its register, melodic leaps over an octave can occur. This needs to be corrected. One way would be to list only the valid intervals and then use `select`, instead of `reject`. Alternatively, a more comprehensive list of invalid intervals should be provided to the program.

---
### 2025-08-28
* Two new wiki pages were created: *The Rule Subsystem* and *Rule Implementation Guidelines*. These document all rule scopes/parameters and provide bibliographic references on classical harmony drawn from Schöenberg’s *Theory of Harmony*.
* The issue regarding score exports containing double-flat notes was solved. The final code was merged into the master branch.
* The `harmonizeProg` function now performs thorough argument validation, though this seems to have slowed the program slightly. I need to verify whether the slowdown is due to the testing.

---
### 2025-08-27
* Noticed that when passing a progression comprising six diminished chords, the voice leading became erratic, with the alto producing a *Cb3* at one point—below its assigned range. This needs further investigation.
* Continued the code review. A set of GitHub issues was created covering aspects that require correction. For more information, check the [issues](https://github.com/iamsiriil/sc_harmonizer01/issues) section of `sc_harmonizer01`.

---
### 2025-08-26
* `logger = true` removed from the top of several source files.
* **Bug exporting score**: Discovered a bug when exporting scores with progressions containing diminished chords. The problem stemmed from `music21` not recognizing **'d'** as a symbol for diminished. This was addressed by changing the trailing **'d'** to **'o'** when dumping the `.txt`. This appears to solve the issue in most cases, though in some instances it persists and requires further digging.
* **Bug in `backtrackChords`**: In some cases the variable `voice` was incorrectly referenced as `v`. For some reason this didn’t trigger an error (“`v` not defined”).
* **Bug with venv on Windows**: The program was not detecting Python virtual environments on Windows set in `score/python`. Corrected the path string in `dump.scd` from `venv/bin/python.exe` to `venv/Scripts/python.exe`. This seems to have fixed the issue.