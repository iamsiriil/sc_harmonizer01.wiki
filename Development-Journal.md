### 2025-08-27
* Noticed that when generating a progression comprised of six diminished chords, the voice leading was erratic. With the alto playing a *Cb 3*, at a certain stage, which falls bellow its assigned range. This has to be checked further.
* Continued with the code review. A set of GitHub issues was created, covering aspects of the code that need correction. For more information check the [issues](https://github.com/iamsiriil/sc_harmonizer01/issues) section of `sc_harmonizer01`.
---
### 2025-08-26

* `logger = true` removed from the top of several source files.
* **Bug exporting score**: Discovered a bug when exporting score with progressions with diminished chords. The problem steamed from `music21` not recognizing 'd' as a symbol for diminished. That was assessed by changing the trailing 'd' to a 'o', when dumping the `.txt`. That seemed to solve the problem since in most instances, scores with diminished chords now get exported correctly, but in some instances the issue persists. That needs a bit more digging.
* **Bug in `backtrackChords`**: In some instances the variable `voice` was wrongly invoked as `v`. For some reason that didn't trigger an error: `v not defined`.
* **Bug with venv on Windows**: Program was not detecting Python virtual environments, on Windows, set in `score/python`. Corrected path string, in `dump.scd`, from `venv/bin/python.exe` to `venv/Scripts/python.exe`. Seems to have fixed the issue.