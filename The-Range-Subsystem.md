```mermaid
flowchart LR
 subgraph Step
  direction TB
  S1[Pass arguments]
  S1 --> S2[Get MIDI and note degree data for each chord, from static library]
  S2 --> S3[Get chord note range per voice]
  S3 --> S4[Check for common tones]
  S4 --> S5[Check for invalid melodic intervals]
  S5 --> S6[Feed to backtracking algorithm]
 end
 subgraph Data
  direction TB
  D1["[CM, FM, GM, CM]"]
 end
 S1 --> D1
 subgraph Function
 end

```