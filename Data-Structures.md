## Current Data Structures

Data flow throughout the program.

### Data Dictionary

```supercollider
~data = Dictionary[
	\voice -> Dictionary[
		\range -> Dictionary[                            // Vocal range per voice
			\bas -> [40, 62],
			\ten -> [48, 69],
			\alt -> [55, 76],
			\spn -> [60, 81]
		],
		\validIntervals -> Dictionary[                   // Invalid melodic intervals per voice (within range)
			\bas -> [0, 1, 2, 3, 4, 5, 7, 12],
			\ten -> [0, 1, 2, 3, 4, 5, 7],
			\alt -> [0, 1, 2, 3, 4, 5, 7],
			\spn -> [0, 1, 2, 3, 4, 5, 7]
		],
		\number -> 4,                                    // Number of voices
		\names  -> ['bas', 'ten', 'alt', 'spn']          // Voice names
	],

	\state -> Dictionary[
		\currChord       -> progState[\result][i - 1],  // Updated in ~getChords. [bas, ten, alt, spn]

		\nextChord       -> Array.fill(4, {0}),         // Initialized in ~getChords
	
		\validNotes      -> Dictionary[                 // Initialized in ~getChordVocalRange
			\bas -> [...],
			\ten -> [...],
			\alt -> [...],
			\spn -> [...]
		],
		
		\validNextChords -> Array.new(20),              // Initialized in ~getChords

		\nextCipher      -> progState[\progression][i]  // Updated in ~backtrackProg
	],

	\chords -> Dictionary[                              // Initialized in ~getChordDegreeArrays

		\CM -> Dictionary[
			\notes  -> [0, 4, 7, ...].as(OrderedIdentitySet),
			\degree -> ["Rt", "M3", "P5", ...]
		],
		\FM -> Dictionary[
			\notes  -> [0, 5, 9, ...].as(OrderedIdentitySet),
			\degree -> ["P5", "Rt", "M3", ...]
		],
		(...)
	]
];
```

### ProgState Dictionary

```supercollider
~progState = Dictionary[
	\ruleEnforcement -> nil,
	\validChords     -> nil, // Gets all valid chords from ~data[\validNextChords] (redundant?)
	\result          -> nil, // Stores result from backtrack
	\dump            -> nil, // Result to be used in score export (redundant?)
	\return          -> nil, // Stores version of progression to be returned (voice/chord)

	// Argumens (Maybe nested dictionary for all arguments?)
	\progression     -> nil,
	\durations       -> nil,
	\direction       -> nil,
	\output          -> nil,
	\sustain         -> nil
];
```