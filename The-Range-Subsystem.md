```mermaid
flowchart TD
 subgraph Step
  direction LR
  S1[Pass arguments]
  S1 --> S2[Get MIDI data for add chords]
  S2 --> S3[Get chord note range per voice]
  S4[Check for common tones]
  S5[Check for invalid melodic intervals]
  S6[Feed to backtracking algorithm]
 end
 subgraph Data
  direction TB
  D1["[CM, FM, GM, CM]"]
 end
 S1 --> D1
 subgraph Function
 end

```