```mermaid
flowchart LR
 subgraph Step
  direction TB
  S1[Pass arguments]
  S2[Get MIDI and note degree data for each chord, from static library]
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
  end
 end
 S1 --> D1
 S2 --> D3
 subgraph Function
 end

```