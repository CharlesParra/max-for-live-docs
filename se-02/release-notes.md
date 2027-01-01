# SE-02 Controller release notes

[Back to the guide](guide.md)

## Pro Edition

### 1.3.0, December 29, 2021

**New**

- Local patches and MIDI route settings are saved with your Ableton Live set. You only need READ and WRITE to share patches between sets.
- You can edit the names of local patches. Store the patch again to keep the new name.

**Known issues**

- CC swaps the controller number and its value when it passes messages on.
- PGM passes on a program number that is one too low.
- PERFORMANCE swaps the key and the pressure of polyphonic aftertouch.

These three affect only messages that the ROUTE buttons pass through the device. The dials, and patch changes you make in the device, are not affected.

### 1.2, September 16, 2021

**New**

- Patch morphing: move gradually between two patches with a slider. [Watch the demo](https://youtu.be/j-vPlay_Rl0).

### 1.1, October 2, 2020

**New**

- Pitch controls: shift the notes played by the SE-02 by octave or semitone.
- MIDI routing controls: choose which incoming MIDI messages the device passes on.
- The name of the selected internal patch is displayed.

### 1.0.5, August 15, 2020

**Changed**

- The way bank and program selections are synchronized was completely reworked.

### 1.0.4, August 12, 2020

**Fixed**

- The bank, the program number and any parameter changes saved in a Live set are restored when you reopen the set.

### 1.0.3, August 8, 2020

**Fixed**

- The bank and program number are set correctly when Live loads a default set.

### 1.0.2, August 8, 2020

**Fixed**

- The bank and program number are set correctly when you save and reload a Live set.

### 1.0.1, July 17, 2020

**Fixed**

- Changing the bank loaded patch 1 instead of the selected patch. The device now shows the values of the patch that was loaded.

### 1.0, July 15, 2020

- First release.

## Free Edition

### 1.1, September 16, 2021

- The current version on maxforlive.com. Its ROUTE buttons have the same known issues as Pro 1.3.0.

### 1.0, July 15, 2020

- First release.
