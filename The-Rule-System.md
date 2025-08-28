Harmonizer 01 is a rule-based harmonizer for SuperCollider, built on classic harmony principles. The purpose of this project is to translate many of the rules that guide voice leading in four-part harmony into code, thereby constraining the backtracking process. It is important to note that these rules are not monolithic: they are often products of theoretical constructs and conceptions that vary with time, context, taste, and aesthetic sensibility.

The primary source informing and shaping the rule system is Arnold Schöenberg’s [*Theory of Harmony*](https://archive.org/details/SchoenbergArnoldTheoryOfHarmony). This project is not intended to replicate every aspect discussed in the book exhaustively; rather, it draws from it as a solid reference and guide.

The rule set, currently being implemented into code is:

| **Rule** | **Implementation Flag** | |
|----------|-------------------------|-|
| Voice crossing prohibition | \enforceVoiceCrossProhibition | Determines whether crossings between voices are allowed |
|  | \enforceMelodicIntervals |
|  | \enforceVocalRange |
|  | \enforceCommonTones |
|  | \enforceParallelOctaves |
|  | \enforceParallelFifths |
|  | \enforceNoteDuplicate |
|  | \enforceRootDuplicate |
|  | \enforceThirdDuplicate |
|  | \enforceFifthDuplicate |
|  | \enforceChordPosition |
|  | \enforceRootPosition |
|  | \enforceFirstInversion |
|  | \enforceSecondInversion |