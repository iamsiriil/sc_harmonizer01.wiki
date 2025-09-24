> [!NOTE]  
> Page under construction


The range system handles chords and voice note ranges. This is achieved by first gathering all the necessary MIDI note ranges from the static library, that satisfy the requirements of any given progression, and then managing voice register ranges as the program traverses through the progression searching for a solution.
In its current form, the process unfolds as follows:

### Step One

A call is made to `harmonizeProg`, with an array of symbols representing the progression, passed as argument.

```supercollider
harmonizeProg.(['CM', 'FM', 'GM', 'CM'], ...);
```

### Step Two

Inside `harmonizeProg`, the progression is passed to `~getChordDegreeArrays`, which gathers all MIDI note ranges, as well as a degree array, which maps all chord notes to its degree representation by index position (given CM, as an example: 0 - *Rt*, 4 - *M3*, 7 - *P5*, and so on), and returns nested dictionaries with the data, formatted as such:
	
```supercollider

data['chords'] = Dictionary[
    'CM' -> Dictionary[
        'notes' -> [0, 4, 7, 12, 16, 19, …],
        'degree' -> ["Rt", "M3", "P5", "Rt", "M3", "P5", …]
    ],
    'FM' -> Dictionary[
        'notes' -> [0, 5, 9, 12, 17, 21, …],
        'degree' -> ["P5", "Rt", "M3", "P5", "Rt", "M3", …]
    ],
    'GM' -> Dictionary[
        'notes' -> [2, 7, 11, 14, 19, 23, …],
        'degree' -> ["P5", "Rt", "M3", "P5", "Rt", "M3", …]
    ]
]
```

### Step Three

Once step two is complete and all chord data is properly stored in `data[\chords]`, the backtracking process begins, and the data dictionary is passed to `~backtrackProg`. `~backtrackProg` traverses the original progression passed as argument and for each of the chords calls either `~getFirstChords` or `~getNextChords`. Both these functions are wrappers to `~backtrackChords` and work by setting up the necessary data so that the chord generating process can occur.

```supercollider
~backtrackProg.(data, ...);
```

### Step Four

It’s inside these wrapper functions that `~getValidNotes`, is called to manage voice ranges for each of the chords. This is achieved by calling the function `~getChordVocalRange`, which collects all chord notes that fall within the register of each voice, from the `notes` range of the chord about to be built and returns a dictionary. 

As an example, given the note range stored in `data['chords']['CM']`:

```supercollider
[0, 4, 7, 12, 16, 19, 24, 28, 31, 36, 40, 43, 48, 52, 55, 60, 64, 67, 72, 76, 79, 84, 88, 91, 96, 100, 103, 108, 112, 115, 120, 124, 127]
```

We get the following dictionary:

```supercollider
validNotes = Dictionary[
	'bas' -> [40, 43, 48, 52, 55, 60],
	'ten' -> [48, 52, 55, 60, 64, 67],
	'alt' -> [55, 60, 64, 67, 72],
	'spn' -> [60, 64, 67, 72, 76, 79]
]
```


### Step Five

If the flag `\enforceMelodicIntervals` is set to `true`, the function `~resolveMelodicIntervals` is called to detect and remove any notes that form an invalid melodic interval with the note set in the same voice of the previous chord. This process is repeated for each of the voices. Naturally this check can only occur from the second chord onward.

As an example, and taking the *F Major* chord,  *F2 – C3 – A3 - F4*, as the previous chord:

```supercollider
[41, 48, 57, 65]  // bas,  ten,  alt,  spn
```

We get:

```supercollider
validNotes = Dictionary[
    'bas' -> [40, 43, 48],    // removed 52, 55, 60 (E3, G3, C3)
    'ten' -> [48, 52, 55],    // removed 60, 64, 67 (C4, E4, G4)
    'alt' -> [55, 60, 64],    // removed 67, 72 (G4, C5)
    'spn' -> [60, 64, 67, 72] // removed 76, 79 (E5, G5)
]
```

### Step Five

If the flag `\enforceCommonTones` is set to `true`, the function `~resolveCommonTones` is called to detect any common tones between a previous chord, and the current listing of valid notes, per voice. If it finds common tones, all other valid notes are removed.

Keeping with the previous example, of a *F Major* chord,  *F2 – C3 – A3 - F4*:

```supercollider
[41, 48, 57, 65]  // bas,  ten,  alt,  spn
```

We get:

```supercollider
validNotes = Dictionary[
    'bas' -> [40, 43, 48],    // unchanged
    'ten' -> [48],            // Only kept the common tone, 48
    'alt' -> [55, 60, 64],    // unchanged
    'spn' -> [60, 64, 67, 72] // unchanged
]
```

<!---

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

--->