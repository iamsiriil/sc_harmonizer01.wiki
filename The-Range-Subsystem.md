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
      subgraph "~getFirstChords"
        F2["~getValidNotes"]
      end
      subgraph "~getNextChords"
        F3["~getValidNotes"]
      end
    end
    F1 --> F2
    F1 --> F3
  end
```