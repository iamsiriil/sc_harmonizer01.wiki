> [!NOTE]  
> Page under construction

The parsing system breaks down the progression into meaningful atomized data so as to profile each chord with a set of rules. In its current form, the parsing system is very simple and does not account for tonality(-ies) of progression. That would require a more robust parser, to be developed at a later stage. Instead, what it does is to assume each chord, from the second one onward, to be a chord degree of the previous. So, given the progression *CM*, *FM*, *GM*, *CM*, *FM* is considered the fourth degree of *CM*, *GM* the second degree of *FM* and *CM* the fourth degree of *GM*. This system always counts upwards. It’s not at all a perfect system, or indeed ideal, but for the time being it will do.

### Step 1
Once a call as been made to the function `~harmonizeProg`, with a valid progression passed as argument, the program calls `~progParser` to initialize the parsing process.

### Step 2
Inside `~progParser` each of the ciphers are broken into the following atomized data:
* Chord type
* Root
* Distance from previous root (ascending interval)
* (The complete cipher is also stored)

This data is then stored in dictionaries. `~progParser` also calls the function `~rootDistance` to determine the distance between roots.

```supercollider
parsedChords = Dictionary[
    0 -> Dictionary[
        \cipher -> 'CM',
        \type -> "M",
        \root -> "C"
        \distance -> 0
    ],
    1 -> Dictionary[
        \cipher -> 'FM',
        \type -> "M",
        \root -> "F",
        \distance -> 5
    ],
    2 -> Dictionary[
        \cipher -> 'GM',
        \type -> "M",
        \root -> "G",
        \distance -> 2
    ],
    3 -> Dictionary[
        \cipher -> 'CM',
        \type -> "M",
        \root -> "C",
        \distance -> 5
    ]
]
```

### Step 3

After the initial data breakdown, the function `~setRules` is called to determine which rules are to be enforced for each chord. This function still needs work. It is at this level that most rule guidelines can be implemented. 

```supercollider
progState[\ruleEnforcement] = Dictionary[
    0 -> [
        [\enforceMelodicIntervals, false],
        [\enforceCommonTones, false],
        [\enforceParallelFifths, false],
        [\enforceParallelOctaves, false]
    ],
    1 -> [...],
    2 -> [...],
    3 -> [...]
]

```
