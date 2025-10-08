```supercollider
~data = Dictionary[
	\voice -> Dictionary[
		\range -> Dictionary[                      // Vocal range per voice
			\bas -> [40, 62],
			\ten -> [48, 69],
			\alt -> [55, 76],
			\spn -> [60, 81]
		],
		\validIntervals -> Dictionary[         // Invalid melodic intervals per voice (within range)
			\bas -> [0, 1, 2, 3, 4, 5, 7, 12],
			\ten -> [0, 1, 2, 3, 4, 5, 7],
			\alt -> [0, 1, 2, 3, 4, 5, 7],
			\spn -> [0, 1, 2, 3, 4, 5, 7]
		],
		\number -> 4,                            // Number of voices
		\names  -> ['bas', 'ten', 'alt', 'spn']  // Voice names
	],

	\state -> Dictionary[
		\currChord       -> nil,
		\nextChord       -> nil,
		\validNotes      -> nil,
		\nextValidChords -> nil,
		\nextCipher      -> nil
	],

	\chords -> nil
];
```