# SE-02 MIDI control changes

The control change (CC) number of each setting. Use it to automate the SE-02 from a clip, or to control it from other equipment. The name is the one Live shows for automation and mapping.

Every CC goes from 0 to 127. A dial covers its whole range in that span. For a switch, the table gives the value the controller sends for each position.

| Setting | Name in Live | CC | Range or positions |
|---|---|---|---|
| Octave | `COM_OCTAVE` | 112 | -3 to 3 |
| Transpose | `COM_TRANSPOSE` | 113 | -12 to 12 |
| Transpose Toggle | `COM_TRANSPOSE_SW` | 114 | Off = 0, On = 127 |
| Bend Range | `COM_BENDRANGE` | 87 | 0 to 24 |
| Glide | `CTRL_GLIDE` | 5 | 0 to 10 |
| Glide Type | `CTRL_GLIDE_TYPE` | 9 | OFF = 0, EXP = 64, LINEAR = 127 |
| Wheel Mix | `CTRL_WHL` | 13 | 0 (LFO) to 127 (XMOD) |
| Cross Modulation | `OSC_XMOD` | 31 | O3-PW1,2 = 0, O3-O2 = 64, O2-VCF = 127 |
| MIDI Velocity to VCF | `COM_DYNAMICS` | 81 | 0 to 10 |
| Aftertouch to VCO | `COM_AFT_SENS1` | 84 | 0 to 10 |
| Aftertouch to VCF | `COM_AFT_SENS2` | 85 | 0 to 10 |
| MOD Wheel to VCF | `COM_MOD_SENS` | 80 | 0 to 10 |
| MOD Wheel LFO to VCO | `LFO_OSC_SEL` | 106 | OFF = 0, 50% = 64, 100% = 127 |
| MOD Wheel LFO to VCF | `LFO_FLT` | 107 | OFF = 0, 50% = 64, 100% = 127 |
| OSC 1 Pitch Range | `OSC_RANGE1` | 22 | LO = 0, 32' = 25, 16' = 51, 8' = 76, 4' = 102, 2' = 127 |
| OSC 1 Waveform | `OSC_WAVEFORM1` | 24 | TRIANGLE = 0, TRI-SAW = 25, SAW = 51, SQUARE = 76, PULSE-W = 102, PULSE-N = 127 |
| OSC 2 Pitch Range | `OSC_RANGE2` | 19 | LO = 0, 32' = 25, 16' = 51, 8' = 76, 4' = 102, 2' = 127 |
| OSC 2 Waveform | `OSC_WAVEFORM2` | 20 | TRIANGLE = 0, TRI-SAW = 25, SAW = 51, SQUARE = 76, PULSE-W = 102, PULSE-N = 127 |
| OSC 2 Fine Tune | `OSC_FINE1` | 27 | -7.5 to 7.5 |
| VCF Envelope to OSC 2 | `OSC_ENV1` | 29 | -5 to 5 |
| OSC 2 Sync | `OSC_SYNC` | 21 | Off = 0, On = 127 |
| OSC 3 Pitch Range | `OSC_RANGE3` | 25 | LO = 0, 32' = 25, 16' = 51, 8' = 76, 4' = 102, 2' = 127 |
| OSC 3 Waveform | `OSC_WAVEFORM3` | 26 | TRIANGLE = 0, SAW-R = 25, SAW = 51, SQUARE = 76, PULSE-W = 102, PULSE-N = 127 |
| OSC 3 Fine Tune | `OSC_FINE2` | 28 | -7.5 to 7.5 |
| OSC 3 Keyboard Tracking | `OSC_KYBD` | 30 | Off = 0, On = 127 |
| OSC 2 to VCF | `XMOD_O2FLT` | 16 | 0 to 10 |
| OSC 3 to OSC 2 | `XMOD_O3TO` | 17 | 0 to 10 |
| OSC 3 to OSC 1, 2 PW | `XMOD_O3PW` | 18 | 0 to 10 |
| PWM Rate | `COM_PWM_RATE` | 116 | 0 to 10 |
| PWM Depth | `COM_PWM_DEPTH` | 117 | 0 to 10 |
| OSC 1 Level | `MIX_OSC1` | 48 | 0 to 10 |
| OSC 2 Level | `MIX_OSC2` | 49 | 0 to 10 |
| OSC 3 Level | `MIX_OSC3` | 50 | 0 to 10 |
| Feedback Level | `MIX_FEEDBACK` | 51 | 0 to 10 |
| Noise Level | `MIX_NOISE` | 41 | 0 to 10 |
| VCF Cutoff | `FLT_CUTOFF` | 74 | -5 to 5 |
| VCF Emphasis | `FLT_EMPHASIS` | 71 | 0 to 10 |
| VCF Contour | `FLT_CONTOUR` | 59 | 0 to 10 |
| VCF Key Track 1/3 | `FLT_KEY13` | 57 | Off = 0, On = 127 |
| VCF Key Track 2/3 | `FLT_KEY23` | 58 | Off = 0, On = 127 |
| VCF Key Trigger | `FLT_MTRIG` | 60 | Off = 0, On = 127 |
| VCF Polarity | `FLT_NORM` | 61 | INVERT = 0, NORM = 127 |
| VCF Attack | `FLT_ATTACK1` | 47 | 0 to 10 |
| VCF Decay | `FLT_DECAY1` | 52 | 0 to 10 |
| VCF Sustain | `FLT_SUSTAIN1` | 53 | 0 to 10 |
| VCA Attack | `FLT_ATTACK2` | 73 | 0 to 10 |
| VCA Decay | `FLT_DECAY2` | 75 | 0 to 10 |
| VCA Sustain | `FLT_SUSTAIN2` | 56 | 0 to 10 |
| VCA Release Control | `FLT_REL` | 62 | OFF = 0, F & A = 64, VCA = 127 |
| VCA Trigger | `FLT_GATE` | 63 | GATE = 0, LFO = 127 |
| LFO Rate | `LFO_RATE` | 102 | 0 to 10 |
| LFO Waveform | `LFO_WAVE` | 104 | RANDOM = 0, SINE = 16, TRIANGLE = 32, SAW = 48, SAW-R = 64, SQUARE = 79, SQUARE-W = 95, SQUARE-N = 111, RANDOM-S = 127 |
| LFO to VCO | `LFO_OSC` | 103 | 0 to 10 |
| LFO to VCF | `LFO_FILTER` | 105 | 0 to 10 |
| LFO Mode | `LFO_MODE` | 108 | FREE = 0, KEY = 64, 1X = 127 |
| LFO Sync | `LFO_SYNC` | 109 | OFF = 0, LFO = 42, DELAY = 85, L&D = 127 |
| Delay Time | `DLY_TIME` | 82 | 0 to 10 |
| Delay Regeneration | `DLY_REGEN` | 83 | 0 to 10 |
| Delay Amount | `DLY_AMOUNT` | 91 | 0 to 10 |
| VCA Volume | `COM_VOLUME` | 115 | 0 to 10 |

## Selecting a patch

Send the bank as CC 0, then a program change.

| Bank | CC 0 |
|---|---|
| A | 0 |
| B | 1 |
| C | 2 |
| USER | 3 |
| D | 4 |

Program changes count from 0 in MIDI, so patch 1 is program 0. Live and many keyboards show this as 1.
