> [!NOTE]  
> Page under construction


The range subsystem handles chords and voice note ranges. This is achieved by first gathering all the necessary MIDI note ranges from the static library, that satisfy the requirements of any given progression, and then managing voice register ranges as the program traverses through the progression searching for a solution.
In its current form, the process unfolds as follows:

#### Step One

A call is made to `harmonizeProg`, with an array of symbols representing the progression, passed as argument.

```supercollider
	harmonizeProg.(['CM', 'FM', 'GM', 'CM'], ...);
```

#### Step Two

Inside `harmonizeProg`, the progression is passed to `~getChordDegreeArrays`, which gathers all MIDI note ranges, as well as a degree array, which maps all chord notes to its degree representation (e.g. *Rt* - root, *M3* - major third, *P5* - perfect fifth) by index position, and returns nested dictionaries with the data, formatted as such:
	
```supercollider

data['chords'] = Dictionary[
    'CM'  -> Dictionary[
        'notes' -> [0, 4, 7, 12, 16, 19, …], // As Ordered Identity Set
        'degree' -> ["Rt", "M3", "P5", …]    // As Array
    ],
    'FM' -> Dictionary[
        'notes' -> [0, 5, 9, 12, 17, 31, …],
        'degree' -> ["P5", "Rt", "M3", …]
    ],
    'GM' -> Dictionary[
        'notes' -> [2, 7, 11, 14, 19, 23, …],
        'degree' -> ["P5", "Rt", "M3", …]
    ]
]
```

At this stage, `notes` is type-cast to ```supercollider OrderedIdentitySet```, since it allows for set operations to be performed when gathering valid notes for each of the voices, checking for invalid melodic intervals and enforcing common tones. During backtrack, when testing is necessary to assert that candidate notes are valid, `notes` gets temporarily type-cast to `Array`. This is achieved by calling the utility functions `~getNoteDegree` and `~getChordNotesDegree`.

#### Step Three

Once step two is complete and all chord data is properly stored in `data[\chords]`, the backtracking process begins, and the data dictionary is passed to `~backtrackProg`. `~backtrackProg` traverses the original progression passed as argument and for each of the chords calls either `~getFirstChords` or `~getNextChords`. Both these functions are wrappers to `~backtrackChords` and work by setting up the necessary data so that the chord generating process can occur. 
It’s inside these wrapper functions that `~getValidNotes` is called to manage voice ranges for each of the chords. This is achieved by, first, collecting all chord notes within the range of each voice (`~getChordVocalRange`), and then, depending on the rule’s setup, checking for invalid melodic intervals (`~resolveMelodicIntervals`) as well as checking whether common tones exist within each voice (`~resolveCommonTones`). These last two checks only occur from the second chord onwards as they presuppose there being a previous chord.

#### Step Four

Once this process is complete, we’re left with four sequences of valid candidate notes, ready to be passed to `~backtrackChords`. 

```mermaid
---
config:
  markdownAutoWrap: true
---
flowchart LR

  subgraph "~harmonizeProg"
    direction TB
    F1["~getChordDegreeArrays"]
    subgraph G1["~backtrackProg"]
      direction TB
      subgraph G2["~getXChords"]
        subgraph G3[~getValidNotes]
          direction TB
          F4[~getChordVocalRange]
          F5[~resolveMelodicIntervals]
          F6[~resolveCommonTones]

        end
      end
    end
    F1 ~~~ G1
  end
```