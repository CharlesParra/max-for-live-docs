# SE-02 Controller guide: version 2

**Version 2 isn't released yet.** This guide shows what is coming, and details can still change. For the versions you can download now, see the [version 1 guide](guide.md).

SE-02 Controller is a Max for Live MIDI device that controls the Roland SE-02 analog synthesizer from Ableton Live. It adds two things the synth itself can't give you:

- **You can see the settings.** The knobs on the SE-02 don't show its current settings. The controller shows the setting of every parameter, and its dials follow the changes you make on the synth and the automation in your clips.
- **Every setting has its own control.** You don't need to go through menus to reach the functions that the SE-02 hides there.

Version 2 puts all the controls in a larger window with four layouts, and keeps 16 controls of your choice in the device. It is for the Pro Edition only.

![The version 2 device in Live](images/v2/device.png)

## Why I made this

I love the sounds the Roland SE-02 can make, and I appreciate how little space it takes up. But its small dials and switches make it hard to explore, and some of its settings are hidden in menus.

I created the SE-02 Controller to learn how to program the synth and to study its built-in patches. Every setting has its own control, so you can see how a sound is made, change it, and hear what each part does.

I hope it helps you explore the SE-02 too.

## In this guide

- [Versions and updates](#versions-and-updates)
- [Setup](#setup)
- [The device](#the-device)
- [Choose your 16 controls](#choose-your-16-controls)
- [The window and its layouts](#the-window-and-its-layouts)
- [Selecting patches](#selecting-patches)
- [Local patches](#local-patches)
- [Morphing](#morphing)
- [MIDI section](#midi-section)
- [The sound controls](#the-sound-controls)
- [More about the SE-02](#more-about-the-se-02)

## Versions and updates

I continue to maintain version 1 of both editions, but its updates only fix bugs. New features will come in version 2, which will be for the Pro Edition only.

| Version | Editions | Updates | Guide |
|---|---|---|---|
| 1 | Free and Pro | Bug fixes only | [Version 1 guide](guide.md) |
| 2, not released yet | Pro | New features and bug fixes | This guide |

Both versions control the same SE-02 settings. Version 2 adds:

- a larger window with four layouts
- a device about half as wide, with 16 controls of your choice, which also come first on Push
- lists to choose programs from, including 18 groups of similar sounds
- on/off switches for the mixer's sources
- colors that follow Live's theme

A Live set keeps using the version you made it with until you replace the device, so you can stay on version 1 if it does what you need.

## Setup

You need Ableton Live with Max for Live.

1. Create a MIDI track. Add the SE-02 Controller, then Live's External Instrument after it. Ableton explains [how to use hardware synthesizers with Live](https://help.ableton.com/hc/en-us/articles/209774265-How-to-use-hardware-synthesizers-with-Live).
2. On the track, set **MIDI From** to the SE-02 and **Monitor** to **In**. The device then receives patch and parameter changes from the SE-02 even when the track isn't armed.
3. In External Instrument, set **MIDI To** to the SE-02 and **Audio From** to the input that carries its sound.

These steps assume a USB connection. If you use the MIDI IN and OUT ports instead, choose the MIDI interface the SE-02 is connected to. The version 1 guide explains how to receive the SE-02's [audio over USB](guide.md#audio-over-usb), which works the same way in version 2.

![Two tracks in Live: one for clips or a keyboard, and the SE-02 track with the controller and External Instrument](images/v2/track-setup.png)

### Setting up your tracks

Use two MIDI tracks: one for the SE-02, and one for your clips or keyboard.

| | SE-02 track | Clip track |
|---|---|---|
| Holds | SE-02 Controller, then External Instrument | Your clips |
| MIDI From | The SE-02 | Your keyboard, or No Input |
| Monitor | In | Auto |
| MIDI To | Set in External Instrument | The SE-02 track, then a destination below it |

#### Why two tracks

The Monitor setting decides what a track listens to:

- **In:** the controller always receives changes you make on the SE-02, but clips on the same track don't play.
- **Auto:** clips play, but the controller only receives changes from the SE-02 while the track is armed and no clip is playing on it.

With two tracks you get both. Your clips play, and the controller keeps following the synth.

#### Choose where the clips go

Below **MIDI To**, choose one of these destinations:

| | Track In | 1-Ext. Instrument |
|---|---|---|
| Path | Through the controller, then to the SE-02 | Straight to the SE-02 |
| What reaches the synth | Everything, unless you choose less under [ROUTE](#route) | Everything in the clip |
| The controller shows the clip's patch and control changes | Yes | No |
| You can record on the SE-02 track | Yes | No |

**Choose Track In** to see your automation on the controller. When a clip contains control changes, such as a filter cutoff envelope, the dials move with it. You always see the current settings, which the knobs on the SE-02 can't show you. Leave **All MIDI** on, and everything in the clip reaches the synth.

If you want only some messages to reach the synth, turn All MIDI off and turn on the buttons you need:

- **PERFORMANCE** for notes, pitch bend and aftertouch
- **PGM** for patch changes, including the bank
- **CC** for control changes, including automation, the mod wheel and the hold pedal

The controller can still change its display for messages that you don't pass on. For example, if a clip selects a patch while All MIDI and PGM are off, the controller shows that patch but the SE-02 doesn't change.

**Choose 1-Ext. Instrument** if your clips only play notes, or if you don't need to see their changes on the controller. The ROUTE buttons have no effect on this path. If a clip changes the patch or moves a control, the SE-02 follows but the controller may keep showing the earlier settings.

You can switch between the two at any time.

#### Record on the SE-02 track

1. On the keyboard's track, set the destination below **MIDI To** to **Track In**. 1-Ext. Instrument goes around the SE-02 track's input, so nothing would be recorded there.
2. In the SE-02 Controller, keep **All MIDI** on, or turn on **PERFORMANCE**, so that the notes reach the synth.

## The device

Version 2 is about half as wide as version 1. The device holds the controls you choose, and a larger window holds all of them. From left to right, the device has:

- **CONTROLS:** 16 controls of your choice
- **BANK:** the bank buttons, patch number, patch name, local patches, READ and WRITE, and the morph slider between L1 and L2
- **MIDI:** the ROUTE buttons and PANIC
- **LAYOUT:** a button for each of the window's four layouts

A new device opens with the INIT patch, which is LOCAL 128.

## Choose your 16 controls

CONTROLS starts with a set for shaping a sound: the filter and its envelope, glide, volume, oscillator levels, LFO, the amplifier's attack and decay, and the delay amount. To change it:

1. Click **CONFIGURE**. The window opens, and the 16 slots in the device are numbered.
2. Click a slot in the device.
3. Click a control in the window. It goes into that slot. You can switch layouts to find it.
4. Click **CONFIGURE** again when you're done.

While CONFIGURE is on, clicking a control in the window doesn't change its setting.

![CONFIGURE turned on, with the 16 slots numbered](images/v2/configure-device.png)

![The window while CONFIGURE is on](images/v2/configure-window.png)

| To do this while CONFIGURE is on | Do this |
|---|---|
| Move a control | Drag it to another slot. The ones in between move along |
| Empty a slot | Click the slot, then its × |
| Empty all 16 slots | Click CLEAR |
| Go back to the starting set | Click DEFAULT |

Each control can be in one slot only. If you choose one that is already there, its slot is selected. Your choice is saved with your Live set, and choosing a patch doesn't change it.

You can choose any of the 60 sound settings and the five mixer switches.

### Push and other controllers

Your 16 controls come first on Ableton Push, and on other controllers that use Live's banks. The top row is the first bank, CONTROLS 1, and the bottom row is the second, CONTROLS 2. An empty slot is empty on the controller too. The banks after them hold every sound setting, sorted by section, and don't change with your choice.

![The first bank on Push](images/v2/push-controls.png)

### Automate and map other controls

Controls that aren't among your 16 are still in the device, out of sight. You can choose any of them in Live's automation menus. To map one to a MIDI controller or a macro, put it in one of the 16 slots first.

## The window and its layouts

The window shows the controls in four layouts. LIVE, SE-02 and VINTAGE have all 60 SE-02 sound settings that the controller can change, and BASS has the ones a simple bass needs. Click a layout in the LAYOUT section at the right end of the device to open it:

- **LIVE** has the sections of version 1, with the kind of controls Live uses, arranged in two rows: VCO, mixer, VCF, VCA and delay above, and pitch, control, modulation, XMOD and LFO below. It takes its colors from Live's theme, like the device itself, and changes with it. Only the colors that mark the sources of modulation are its own. The other layouts keep their own colors.
- **SE-02** arranges every control like the synth's own panel, with dials, scales and switches drawn to match it. A row at the bottom holds the settings that the SE-02 keeps in menus.
- **VINTAGE** is inspired by the Minimoog Model D. The controls are arranged in a similar way, with dials to match: pointers for range and waveform, and larger dials for the fine tuning of oscillators 2 and 3. The cutoff dial is larger too, which is my own addition.
- **BASS** is inspired by the Moog Minitaur, a bass synth with two oscillators. It has fewer controls and shows you what else the patch uses.

![The LIVE layout in a dark theme](images/v2/layout-live.png)

![The LIVE layout in a light theme](images/v2/layout-live-light.png)

![The SE-02 layout](images/v2/layout-se-02.png)

![The VINTAGE layout](images/v2/layout-vintage.png)

![The BASS layout](images/v2/layout-bass.png)

To switch layouts, use the LAYOUT buttons in the device or the four buttons at the top left of the window. The lit button is the layout you used last. After you load a set, that is LIVE.

The window and the device show the same settings, so a change in one place appears in the other, along with automation and changes you make on the synth. You can't map the controls in the window; see [Automate and map other controls](#automate-and-map-other-controls).

- **Turn a knob or move a slider:** drag up or down. Hold Shift for finer steps.
- **Reset a knob or slider:** double-click it.
- **Move a switch:** click the position you want.
- **Follow the modulation (LIVE):** velocity, aftertouch, the mod wheel, the filter envelope and the LFO each have a color, used for the label, the arrow and the dials they drive. An arrow is dimmed while its dials are at zero, so you can see which modulation a patch uses. In XMOD, the arrows dim the same way.
- **See an envelope's shape (LIVE):** the curve above the A, D, S and R sliders follows their settings. Its width shows the settings, not the time in seconds.
- **Use a menu (LIVE and BASS):** click it to open the list, then click a position. Click anywhere else to close the list.
- **See a value:** point at a control. Its name and value appear at the top of the window, where a hint is shown the rest of the time.
- **Attack and decay times:** these dials have the SE-02's own time scale, from milliseconds to seconds, in SE-02, VINTAGE and BASS. In every layout, the value at the top also shows the time, such as "5.5 (about 840 ms)". Between the printed marks the time is an estimate.
- **Randomize the oscillators:** click RANDOM in the oscillator section, in every layout except BASS. It picks a range and waveform for all three oscillators. Tuning and levels stay as they are.
- **Read what a control does:** point at it. The INFO section describes it, with the same text as Live's Info View. Controls that only BASS has, such as VCO 2 FREQ, have a text of their own.

You can choose the bank and patch number in the window. The name of the current patch is shown beside its number; to rename a local patch, use the name box in the device. These are only in the device: storing and renaming local patches, READ and WRITE, morphing, the ROUTE buttons and PANIC. To reach PANIC while another track is selected, map it to a key or a MIDI button in Live. The **R** sliders that show the release are only in the LIVE layout. You can't move them, so they have an open handle.

### How the VINTAGE layout maps to the SE-02

| VINTAGE | SE-02 |
|---|---|
| TUNE | Transpose. The switch beside it turns transpose on. |
| MODULATION MIX | Wheel Mix, turned the other way round: cross modulation on the left and LFO on the right, because the Model D has oscillator 3 on the left |
| GLIDE switch | Glide Type: off, exponential or linear |
| DECAY switch | REL: off, filter and amp, or amp only |
| OSC MODULATION, FILTER MODULATION | The MWHL switches: how much the mod wheel's modulation reaches the oscillators and the filter |
| OSC 3 CONTROL | KYBD: whether oscillator 3 follows the keyboard |
| EXTERNAL INPUT VOLUME | Feedback |
| Blue mixer switches | New switches that turn each source on or off, described below |
| KEYBOARD CONTROL 1 and 2 | Key Track 1/3 and 2/3 |

Some Model D controls aren't there because the SE-02 has no MIDI control for them: the white and pink noise switch, A-440, the main output switch and the headphone volume.

The row underneath holds the SE-02 settings that a Model D doesn't have, such as the LFO, delay, oscillator sync and cross modulation.

### How the BASS layout works

Opening BASS doesn't change the sound. Some of its controls work two SE-02 settings at once:

| BASS | SE-02 |
|---|---|
| Buttons 1 and 2 | OSC 1 and 2 Waveform: lit for SQUARE, unlit for SAW |
| VCO 2 FREQ | OSC 2 Range and Fine 2 together, up to an octave each way. The semitones shown are an estimate, so use a tuner for an exact interval. At RANGE 2' it stops about 8 up, and at 32' about 8 down |
| EG AMOUNT | Contour and Polarity: right of center is NORM, left is INVERT |
| RELEASE | On is F & A, off is OFF. Both envelopes then release at the speed of the amplifier's DECAY |
| GLIDE | Off is OFF, on is the glide type used last, or LINEAR |
| RANGE, under MORE SETTINGS | OSC 1 Range. OSC 2 moves along with it where its range allows |

**MORE SETTINGS**, the row underneath, has the range, octave, bend range, oscillator sync, LFO wave and mode, glide type, key tracking and retriggering, and what velocity and the mod wheel do. To change a number there, drag it up or down.

An orange label on a control shows a setting that BASS doesn't have, such as TRIANGLE or AMP ONLY. It stays until you use that control.

**ALSO ON IN THIS PATCH** lists settings outside the panel that can change the sound, such as oscillator 3, noise or the delay. Click one to switch it off, or **SWITCH THESE OFF** for all of them. Use another layout to switch them back on. Five factory programs use nothing beyond the panel: A19, A49, A71, A75 and A82.

Turning the level of an oscillator that is switched off in the mixer switches it back on. BASS has no RANDOM button.

### Mixer on/off switches

Each source in the mixer has an on/off switch: the three oscillators, feedback and noise. They are in every layout except BASS. In LIVE, click the name above a level slider: 1, 2, 3, FB or N. It's lit while the source is on. In SE-02, click the name above a dial, which is green while the source is on. In VINTAGE, use the blue switch. You can also put a switch in one of the 16 slots, where it's called O1 ON, O2 ON, O3 ON, FB ON or NOISE ON. The SE-02 has no such switches, so the controller sends level 0 when a source is off.

- **The level control keeps its setting.** In LIVE its slider turns grey while the source is off, and in the other layouts the ring around its dial turns grey. You can change the level, by hand or with automation, and hear it when you switch the source back on.
- **Turning the source's knob on the synth** switches it back on, because the synth is then playing it.
- **Choosing a patch** switches every source on, unless it is a local patch you stored with a source off.
- **Saving:** the switches are saved with your set and with local patches. You can automate them, and map the ones you put in a slot.

If you save a patch on the SE-02 itself while a source is off, the synth saves level 0.

## Selecting patches

Click a bank (A to D or USER) in the BANK section or in the window, then choose the patch number. In the device, you can type the number, drag it up or down, or click it and use the up and down arrow keys.

![The BANK section of the device](images/v2/bank-section.png)

- **Banks A to D:** the controller shows the name and all the settings of the patch. This works whether you change the patch in the controller or on the SE-02.
- **USER bank:** the SE-02 changes patch, but the controls don't show its settings. The device can't read the patches stored in this bank.

The device selects the patch on the SE-02 a moment after your last change. If you drag through the numbers, only the final patch is sent.

The current settings, the bank and the patch number are saved with your Live set. When you open the set or load a preset, the device shows the saved bank, number and patch name, but the SE-02 stays on the patch it's on. To change it, choose the patch on the SE-02, or play a clip with a program change through the device, with All MIDI or PGM turned on under [ROUTE](#route).

You can also map or automate the bank and patch number in Live.

### Choosing a program from a list

**In the device,** click the arrow beside the patch name. It lists the 128 programs of the bank. Choose one to load it. With USER, LOCAL or MORPH selected, it lists the last of banks A to D you used, or bank A.

**In the window,** you can choose a program by its sound. The programs in banks A to D are sorted into 18 groups of similar sounds, such as Bass: Round, Plucks & Keys and Drones & Sweeps. Click the patch name at the top, choose a group on the left, then click a program to load it. The list stays open, so you can try several. Click outside it to close it. The [list of internal patches](patches.md) shows every group.

![The program groups in the window](images/v2/program-groups.png)

Both lists follow the bank and patch number when you choose a program another way. USER and LOCAL patches aren't in them, because the controller can't know what you stored there.

## Local patches

The LOCAL bank gives you 128 more patches, which are stored in the device instead of the SE-02. Each square in the BANK section is one patch.

| To do this | Do this |
|---|---|
| Store the current settings | Shift-click a square |
| Recall a patch | Click its square |
| Clear a patch | Shift-Option-click its square (Shift-Alt-click on Windows) |
| Rename a patch | Click its name in the device and edit it, then store the patch again |

Local patches are saved with your Live set. Use **WRITE** to save them to a file and **READ** to load them in another set.

Patch 128 is a starting point for new sounds, called INIT. It resets every parameter and sets all three oscillators to a triangle wave. If you store something else there, you replace it.

## Morphing

The slider between **L1** and **L2** moves gradually between the patches stored in LOCAL 1 and LOCAL 2. [Watch the demo](https://youtu.be/j-vPlay_Rl0), which shows an earlier version.

1. Select a patch and shift-click the first square to store it in LOCAL 1.
2. Select another patch and store it in LOCAL 2.
3. Move the slider and listen to the sounds in between.
4. To keep one, store it in another square, such as LOCAL 3.

While you morph, the squares of LOCAL 1 and LOCAL 2 fill to show how much each patch contributes. You need a version of Live that includes Max 9 to see this.

## MIDI section

![The ROUTE buttons and the PANIC button](images/v2/midi-section.png)

### ROUTE

The ROUTE buttons choose which MIDI messages on the track the device passes on to the SE-02. All MIDI is on when you add the device, so everything reaches the synth.

To pass on only some messages, turn All MIDI off and turn on the buttons you need:

| Button | Messages it passes on |
|---|---|
| All MIDI | Everything |
| PGM | Program changes, with their bank |
| CC | Control changes |
| PERFORMANCE | Notes, pitch bend and aftertouch |

While All MIDI is on, the other three buttons have no effect.

The device always uses program changes and control changes to update its display, whichever buttons are on.

If MIDI messages loop in your setup, turn All MIDI off. When the track receives MIDI from the SE-02, All MIDI also sends the synth's own knob movements and patch changes back to it.

You can map the ROUTE buttons and PANIC to keys or MIDI controls, and automate them.

### PANIC

Use PANIC when a note is stuck. It also stops notes that the hold pedal is holding.

If the sound continues, check the GATE and LFO buttons in the VCA section. With LFO selected, a patch can sound without a key being pressed, and PANIC doesn't stop that. Select GATE to stop it.

## The sound controls

These sections are in the window's LIVE layout. The other layouts have the same settings in a different arrangement, except BASS, which leaves some out. Point at any control to read its description in the INFO section.

### Pitch and Control

- **OCTAVE** shifts incoming notes by up to 3 octaves up or down.
- **TRANSPOSE** shifts them by up to 12 semitones up or down. Turn on the button to use the dial.
- **GLIDE** sets how long the pitch takes to slide from one note to the next. **TYPE** selects the curve, or turns glide off.
- **BEND RANGE** sets how far the pitch wheel bends, in semitones.
- **WHL MIX** sets the balance between LFO and cross modulation (XMOD) for the mod wheel.
- **XMOD** selects which cross modulation the mod wheel controls.

### Modulation and XMOD

These sections bring together everything that modulates the oscillators (VCO) and the filter (VCF). Each arrow points from the source of the modulation to the controls for its target.

### LFO

**PWM RATE** and **PWM DEPTH** have their own dials here. On the SE-02 they are in a secondary menu. They control a second LFO with a triangle wave, which changes the pulse width of all three oscillators. You only hear it on oscillators set to a square or pulse wave.

### VCO and Mixer

**RANDOM** picks a random range and waveform for all three oscillators. Try it on a patch you like to get a new variation.

The mixer sets the level of the three oscillators, the feedback (FB) and the noise (N). Each has an [on/off switch](#mixer-onoff-switches).

### VCF and VCA

The SE-02 has no release controls. Its decay settings can also act as the release. The **R** sliders show the result, and **RELEASE** chooses where it applies:

| RELEASE | Effect |
|---|---|
| OFF | Decay isn't used as the release |
| VCA | The VCA's decay also sets the release of the VCA |
| F & A | The VCA's decay also sets the release of the VCF and the VCA |

### Delay

**TIME** sets the delay time, **REGEN** the number of repeats and **AMOUNT** the volume of the delayed sound.

## More about the SE-02

- [Version 1 guide](guide.md), for the Free Edition and version 1 of the Pro Edition
- [The Missing Manual](https://sunshine-jones.com/roland-boutiquestudio-electronics-se-02-the-missing-manual/) by Sunshine Jones, a must-read for getting the most out of the SE-02
- [Roland's SE-02 manuals](https://www.roland.com/global/support/by_product/se-02/owners_manuals/)
- [Names and settings of the internal patches](patches.md)
- [MIDI control changes](midi-cc.md) for every setting

Minimoog, Model D and Minitaur are trademarks of their owner. This device isn't affiliated with or endorsed by Moog Music or inMusic.
