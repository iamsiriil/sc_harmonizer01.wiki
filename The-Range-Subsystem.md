> [!NOTE]  
> Page under construction

The range subsystem handles all MIDI chord ranges so they can be used to generate each chord. The process starts after a function call to `harmonizeProg`, 

```mermaid
flowchart LR

  subgraph "~harmonizeProg"
    direction TB
    F1["~getChordDegreeArrays"]
    subgraph "~backtrackProg"
      direction TB
      subgraph G1[~getFirstChords / ~getNextChords]
        subgraph G3[~getValidNotes]
          direction TB
          F4[~getChordVocalRange]
          F5[~resolveMelodicIntervals]
          F6[~resolveCommonTones]
          I1{\enforceMelodicIntervals}
          I2{\enforceCommonTones}
          F4 --- I1 -->|true|F5
          F5 --- I2 -->|true|F6
        end
      end
      subgraph G2[~getNextChords]
        subgraph G4[~getValidNotes]
          direction TB
          F7[~getChordVocalRange]
          F8[~resolveMelodicIntervals]
          F9[~resolveCommonTones]
          F7 --> F8 --> F9
        end
      end
    end
    F1 --> G1
    F1 --> G2
  end
```