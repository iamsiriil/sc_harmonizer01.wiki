```mermaid
flowchart LR
 subgraph Step
  direction TB
  S1[Pass arguments]
  S2[Get MIDI and note degree data]
  S3[Get chord note range per voice]
  S4[Check for common tones]
  S5[Check for invalid melodic intervals]
  S6[Feed to backtracking algorithm]
 end
 subgraph Data
  direction TB
  D1["[CM, FM, GM, CM]"]
  subgraph MIDI 
    direction LR
    D3[CM] --> D4[Notes] --> D5[0, 4, 7, 12, 16, 19, 24, 28, 41, ..., 127]
    D3 --> D6[Degree] --> D7[Rt, M3, P5, Rt, M3, P5, Rt, M3, P5, ..., P5]
  end
 end
 subgraph Function
  direction TB
  F1[~harmonizeProg] --> F2[~getChordDegreeArrays]
 end
 S1 --> D1 --> F1
 S2 --> D3 --> F2
```