# SE-02 Controller guide

SE-02 Controller is a Max for Live MIDI device that controls the Roland SE-02 analog synthesizer from Ableton Live. It gives every function its own control, including the ones the SE-02 hides behind secondary menus. The layout keeps the basic arrangement of the synth, but groups some controls differently to make the sound easier to understand.

## Why I made this

I love the sounds the Roland SE-02 can make, and I appreciate how little space it takes up. But its small dials and switches make it hard to explore, and some of its settings are hidden in menus.

I created the SE-02 Controller to learn how to program the synth and to study its built-in patches. Every setting has its own control, so you can see how a sound is made, change it, and hear what each part does.

I hope it helps you explore the SE-02 too.

Only the Pro Edition shows the settings of a built-in patch when you select it. If you use the Free Edition, you can look them up in the [list of internal patches](patches.md).

## In this guide

This guide covers Pro Edition 1.3 and Free Edition 1.1. See the [release notes](release-notes.md) for what changed in each version.

Version 2 of the Pro Edition isn't released yet. You can read about it in the [version 2 guide](guide-v2.md).

- [Free and Pro editions](#free-and-pro-editions)
- [Versions and updates](#versions-and-updates)
- [Setup](#setup)
- [Selecting patches](#selecting-patches)
- [Local patches (Pro)](#local-patches-pro)
- [Morphing (Pro)](#morphing-pro)
- [MIDI section](#midi-section)
- [Playing the SE-02 from another keyboard](#playing-the-se-02-from-another-keyboard)
- [The panel sections](#the-panel-sections)
- [More about the SE-02](#more-about-the-se-02)

## Free and Pro editions

Both editions control the same SE-02 parameters.

| | Free | Pro |
|---|---|---|
| Controls for the SE-02's parameters | Yes | Yes |
| Random oscillator settings | Yes | Yes |
| MIDI routing and PANIC | Yes | Yes |
| Select patches in banks A to D and USER | Yes | Yes |
| Controls and patch name follow the patches in banks A to D | No | Yes |
| 128 local patches, saved with your set or to a file | No | Yes |
| Morph between two patches | No | Yes |
| Send all settings, or one section, with a click | Yes | No |

In the Free Edition, the round button in the PATCH section sends all the settings shown in the device to the SE-02. Click the title of a section to send only that section.

Every parameter can also be controlled from [Ableton Push](https://www.ableton.com/en/push/). The device maps its parameters to the Push's knobs automatically.

![SE-02 parameters on the display of an Ableton Push](images/push.jpg)

## Versions and updates

I continue to maintain version 1 of both editions, but its updates only fix bugs. New features will come in version 2, which will be for the Pro Edition only.

| Version | Editions | Updates | Guide |
|---|---|---|---|
| 1 | Free and Pro | Bug fixes only | This guide |
| 2, not released yet | Pro | New features and bug fixes | [Version 2 guide](guide-v2.md) |

A Live set keeps using the version you made it with until you replace the device, so you can stay on version 1 if it does what you need.

## Setup

You need Ableton Live with Max for Live.

1. Create a MIDI track. Add the SE-02 Controller, then Live's External Instrument after it. Ableton explains [how to use hardware synthesizers with Live](https://help.ableton.com/hc/en-us/articles/209774265-How-to-use-hardware-synthesizers-with-Live).
2. On the track, set **MIDI From** to the SE-02 and **Monitor** to **In**. The device then receives patch and parameter changes from the SE-02 even when the track isn't armed.
3. In External Instrument, set **MIDI To** to the SE-02 and **Audio From** to the input that carries its sound.

These steps assume a USB connection. If you use the MIDI IN and OUT ports instead, choose the MIDI interface the SE-02 is connected to.

![A Live set with MIDI From and Monitor set on the SE-02 track, and MIDI To and Audio From set in External Instrument](images/track-setup.png)

*This picture shows Pro 1.1. In Pro 1.3 the PATCH section has more squares and a MORPH slider.*

### Audio over USB

I recommend receiving the SE-02's audio over USB. If you also use another audio interface on a Mac, you can combine the two into an aggregate device. Ableton explains [how to use aggregate devices](https://help.ableton.com/hc/en-us/articles/209071609-Using-Aggregate-Devices-and-multiple-audio-interfaces).

The example below combines the SE-02 with a Native Instruments interface that carries two other synths, a Yamaha DX7 II and a Sequential Pro 3.

1. Create the aggregate device in Audio MIDI Setup.

   ![An aggregate device that contains two Komplete Audio interfaces and the SE-02](images/audio-devices.png)

2. Select it as the input and output device in Live's audio settings.

   ![Live's audio settings with the aggregate device selected](images/audio-preferences.png)

3. Turn on the inputs you need in **Input Config**. You can name them there too.

   ![Live's Input Config window with stereo inputs named DX7, PRO 3 and SE-02](images/input-config.png)

## Selecting patches

Click a bank (A to D or USER), then choose the patch number. You can type the number, drag it up or down, or click it and use the up and down arrow keys.

![The bank buttons and patch number in the PATCH section](images/patch-bank.png)

- **Banks A to D, Pro:** the device shows the name and all the settings of the patch. This works whether you change the patch in the device or on the SE-02.
- **Banks A to D, Free:** the SE-02 changes patch, but the controls don't show its settings. You can look them up in the [list of internal patches](patches.md).
- **USER bank, both editions:** the SE-02 changes patch, but the controls don't show its settings. The device can't read the patches stored in this bank.

The current settings are saved with your Live set.

## Local patches (Pro)

The LOCAL bank gives you 128 more patches, which are stored in the device instead of the SE-02. Each square is one patch.

![The grid of 128 local patches with READ and WRITE below it](images/local-patches.png)

| To do this | Do this |
|---|---|
| Store the current settings | Shift-click a square |
| Recall a patch | Click its square |
| Clear a patch | Shift-Option-click its square (Shift-Alt-click on Windows) |
| Rename a patch | Edit its name, then store it again |

Local patches are saved with your Live set. Use **WRITE** to save them to a file and **READ** to load them in another set.

Local patches are a good place for variations of the internal patches. You can also line up patches in the order you need them for a performance.

Patch 128 is a starting point for new sounds, called INIT. It resets every parameter and sets all three oscillators to a triangle wave. If you store something else there, you replace it.

## Morphing (Pro)

The MORPH slider moves gradually between the patches stored in LOCAL 1 and LOCAL 2. [Watch the demo](https://youtu.be/j-vPlay_Rl0).

![The MORPH slider between LOCAL 1 and LOCAL 2](images/morph.png)

1. Select a patch and shift-click the first square to store it in LOCAL 1.
2. Select another patch and store it in LOCAL 2.
3. Move the slider and listen to the sounds in between.
4. To keep one, store it in another square, such as LOCAL 3.

## MIDI section

![The ROUTE buttons and the PANIC button](images/midi-section.png)

### ROUTE

By default, the device doesn't pass on the MIDI messages that arrive on its track. It uses program changes and control changes to update its display, and doesn't echo them back to the SE-02. This prevents a MIDI feedback loop.

Turn on a button to pass messages through:

| Button | Messages it passes on |
|---|---|
| All MIDI | Everything |
| PGM | Program changes |
| CC | Control changes |
| PERFORMANCE | Notes, pitch bend and aftertouch |

Use either All MIDI or the other buttons. If you turn on both, messages are sent twice. The release notes list [known issues](release-notes.md#130-december-29-2021) with these buttons.

### PANIC

PANIC sends the MIDI message All Notes Off. Use it when a note is stuck.

If the sound continues:

- Release the hold pedal. PANIC doesn't end notes that the pedal is holding.
- Check the GATE and LFO buttons in the VCA section. With LFO selected, a patch can sound without a key being pressed. Select GATE to stop it.

## Playing the SE-02 from another keyboard

I recommend letting the SE-02 track receive MIDI only from the SE-02. Then program changes and control changes from your other synths can't reach it. Use a second track for the keyboard:

1. Create another MIDI track.
2. Set **MIDI From** to your keyboard.
3. Set **MIDI To** to the SE-02 track, and choose **1-Ext. Instrument** below it.
4. Set **Monitor** to **In**, or arm the track.

![Extra MIDI tracks that send other keyboards to the External Instrument on the SE-02 track](images/keyboard-routing.png)

### Recording what you play

You can record on the keyboard's track with the setup above.

To record on the SE-02 track instead:

1. On the keyboard's track, change **1-Ext. Instrument** to **Track In**. The External Instrument setting goes around the SE-02 track's input, so nothing would be recorded there.
2. In the SE-02 Controller, turn on **PERFORMANCE** so that the notes reach the synth.

![The keyboard track set to Track In, and PERFORMANCE turned on in the device](images/recording-routing.png)

## The panel sections

Point at any control to read its description in Live's Info View.

![A control's description in Live's Info View](images/info-view.png)

### Pitch and Control

![The PITCH and CONTROL sections](images/pitch-control.png)

- **OCTAVE** shifts incoming notes by up to 3 octaves up or down.
- **TRANSPOSE** shifts them by up to 12 semitones up or down. Turn on the button to use the dial.
- **GLIDE** sets how long the pitch takes to slide from one note to the next. **TYPE** selects the curve, or turns glide off.
- **BEND RANGE** sets how far the pitch wheel bends, in semitones.
- **WHL MIX** sets the balance between LFO and cross modulation (XMOD) for the mod wheel.
- **XMOD** selects which cross modulation the mod wheel controls.

### Modulation and XMOD

This section differs most from the SE-02. It brings together everything that modulates the oscillators (VCO) and the filter (VCF). Each arrow points from the source of the modulation to the controls for its target.

![The MODULATION and XMOD sections](images/modulation.png)

### LFO

![The LFO section](images/lfo.png)

**PWM RATE** and **PWM DEPTH** have their own dials here. On the SE-02 they are in a secondary menu. They control a second LFO with a triangle wave, which changes the pulse width of all three oscillators. You only hear it on oscillators set to a square or pulse wave.

### VCO and Mixer

![The VCO and MIXER sections, with the randomize button marked](images/vco-mixer.png)

The round button above OSC 1 picks a random range and waveform for all three oscillators. Try it on a patch you like to get a new variation.

The mixer sets the level of the three oscillators, the feedback (FB) and the noise (N).

### VCF and VCA

![The VCF and VCA sections](images/vcf-vca.png)

The SE-02 has no release controls. Its decay settings can also act as the release. The **R** sliders show the result, and **RELEASE** chooses where it applies:

| RELEASE | Effect |
|---|---|
| OFF | Decay isn't used as the release |
| VCA | The VCA's decay also sets the release of the VCA |
| F & A | The VCA's decay also sets the release of the VCF and the VCA |

### Delay

![The DELAY section](images/delay.png)

**TIME** sets the delay time, **REGEN** the number of repeats and **AMOUNT** the volume of the delayed sound.

## More about the SE-02

- [The Missing Manual](https://sunshine-jones.com/roland-boutiquestudio-electronics-se-02-the-missing-manual/) by Sunshine Jones, a must-read for getting the most out of the SE-02
- [Roland's SE-02 manuals](https://www.roland.com/global/support/by_product/se-02/owners_manuals/)
- [Names and settings of the internal patches](patches.md)
- [MIDI control changes](midi-cc.md) for every setting
