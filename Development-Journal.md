### 2025-08-26

* `logger = true` removed from the top of several source files.
* **Bug exporting score**: Discovered a bug when exporting score with progressions with diminished chords. The problem steamed from `music21` not recognizing 'd' as a symbol for diminished. That was assessed by changing the trailing 'd' to a 'o', when dumping the `.txt`. That seemed to solve the problem since in most instances, scores with diminished chords now get exported correctly, but in some instances the issue persists. That needs a bit more digging.
* **Bug in `backtrackChords`**: In some instances the variable `voice` was wrongly invoked as `v`. For some reason that didn't trigger an error: `v not defined`. 