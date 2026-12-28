## MIDI MONARCH - PAINT AUDIO MINI 6👋

​A zero-dependency, single-file browser editor for the PaintAudio MIDI Captain MINI 6 (Super Mode / FW5.0). Configure banks, footswitch actions, Off/On LED colours, and hold-to-test behaviour, then import or export pageX.txt files with lossless round-tripping.

​Features:
​- 1,2,3 / A,B,C Footswitch Matrix: Mirrors the MINI 6 physical layout ([key1]–[key3] over [keyA]–[keyC]) with 3-LED strip previews and active command summaries.

- ​Direct Off / On LED Controls: Per-switch colour pickers with Grouped (All 3) vs Individual (1 · 2 · 3) sync and an RGB888 SysEx copy helper (0x00 0x04 0x10)—no standalone LED control cards or animation loops.

- ​Streamlined Action Authoring: 10 banks, 4-choice + Add Option presets (Momentary, Long Press, Home / Tap Tempo, Toggle), independent short_dw1 / short_up1 / long1 / long_up1 editors with 0/127 quick buttons, gated long_up1, and slot-scoped Bank Up/Down (Auto).

- ​Hold-to-Test Simulator: Live ring and 3-LED preview with Auto / Off (0) / On (1) states, non-latching momentary release, long-release ON transition, 450ms bank-step hold-repeat, global pointerup recovery, and a Reset LED button.
​Safety & Round-Tripping: 25-step Undo, FW5.0 Reference & Validator modal, and exact pageX.txt import/export.


​Quick Start
1. Download or clone index.html.
2. Open index.html directly in any modern desktop browser (no build step, server, or dependencies required).
3. Mount your MIDI Captain in USB Setup mode (hold Key 1 while powering on), back up the MIDICAPTAIN drive, and import a pageX.txt bank to edit.


​Firmware & Hardware Notes
​Stock FW5.x limits: PaintAudio's stock FW5.x builds do not support custom wallpaper/*.bmp backgrounds or arbitrary 3×2 graphical tile injection on the pedal screen. Use MIDI MONARCH as your visual bank map and keep on-screen labels concise.

​Backups first: Always copy the entire MIDICAPTAIN drive (including any device/license files) to your computer before editing banks or testing firmware changes.

​Export a fresh copy of pageX.txt after major LED or preset changes and verify it against the FW5.0 Reference modal before unmounting.

​Use Reset LED if you want to clear simulated preview states back to Auto after testing latch/momentary transitions.
