# Feature Guide: RME's manual, feature by feature

This page follows the chapters of RME's *Babyface Pro FS User's Guide* that cover the mixer (TotalMix FX), and says for each feature what it does, where it is in Audra, and whether it works yet. The wording is ours; for RME's own description, see their manual.

**Works**: there and usable. **Partly**: there, with a limit noted. **Not yet**: planned; the issue number says what it waits for.

## The unit's own controls (manual chapter 5)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Volume wheel | Sets the level of the selected output | Audra's Main or Phones level follows the wheel | Works |
| Front-panel output select | Picks which output the wheel controls | Audra follows the unit's selection | Works |
| DIM button | Lowers Main | Runs whatever Key Commands give it (Dim to start) | Works |
| Recall by holding DIM, store by holding SET | Jump Main to a stored level | Audra's RECALL key does it; the unit's holds can't be read yet | Partly |
| SET as an assignable button | A free hotkey while a computer is attached | The driver still switches 48V with SET | Not yet |
| DIM LED | Shows Dim | The Babyface has no DIM LED (a capture of TotalMix FX on Windows showed none); Audra's Dim key lights | Works (on screen) |

## Device settings (manual chapter 8)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Sample rate, buffer size | The audio engine's rate and latency | Device panel (F3) | Works |
| Clock source | Internal or optical | Device panel | Works |
| Optical output format | ADAT or S/PDIF | Device panel | Works |
| Varispeed (pitch) | Runs slightly fast or slow | Device panel | Works |
| Input status | Lock / sync of the optical input | Not readable from the driver yet | Not yet |
| EQ for Record | Records with the EQ applied | Needs a driver control | Not yet |

## The mixer (manual 21.1 to 21.3)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Three rows | Inputs, playback, outputs | Mixer view; one row open at a time on short windows | Works |
| Two rows | Inputs and playback side by side | View page → mixer rows; on a mid-height window two rows open by themselves | Works |
| Submix view | Every fader edits the selected output's mix | The placard, or a click on an output | Works |
| Free view | Each strip picks its own output to edit | View page → routing: free | Works |
| Faders, value entry, fine moves | Level into the current mix | Drag, Shift-drag, double-click the dB value | Works |
| Pan and balance | Position in a stereo mix | The knob on each strip | Works |
| Pan of a split stereo channel | Moving one half of a split pair across | The updated driver reaches the crossed routings; Audra doesn't offer this yet | Not yet |
| Mute | Silences a channel everywhere | M | Works |
| Solo | Hears only the soloed channels, in the current mix | S; View page → solo: several or exclusive | Works |
| Stereo / mono strips | A pair as one strip, or two | Stereo pair in the strip's Settings panel | Works |
| 48V, PAD, gain | Mic preamp | The strip and its Settings panel; 48V asks for a second click to switch on; mic presets keep a mic's whole setup (see [Inputs and EQ](Inputs-and-EQ#mic-presets)) | Works |
| Reference level (IN3/4) | +4 dBu, −10 dBV, Boost | The instrument strip's Settings panel | Works |
| M/S | Mid/side on a stereo pair | A stereo input or playback's Settings panel; AN1/2 in the Settings card | Works |
| Width | Stereo width, +1.00 as recorded to 0 mono to −1.00 swapped | A linked stereo input or playback's Settings panel | Works |
| Phase | Polarity invert | Every input and playback, and the outputs (Ø) | Works |
| AN1→2 | One mic on both sides | AN1's Settings panel | Works |
| Loopback | Sends an output back to the computer | LOOP on an output | Works |
| Cue | Hears an output's mix on the Phones | CUE on an output strip, the Cue key | Works |
| Talkback and No Trim flags | Per output | Gets Talkback and Follows Trim Gains in the output's Settings panel | Works |
| Trim Gains | One fader moves a channel in every mix | Trim Gains: all mixes in the Settings panel, or the View page → trim gains: all | Works |
| Temporary fader group | Several faders move together | Ctrl/Shift-click strips | Works |
| Narrow strips | Folds a strip to its meter | The collapse button; applies to the selected strips; Ctrl-click folds everything to the right | Works |
| Rename, show original names | Your own channel names | Double-click a name; View page → names | Works |
| Meters | Peak level | Every strip | Works |
| Peak hold | Holds the highest level briefly | Audra settings → Mixer → Meters | Works |
| RMS level, over count, RMS +3 dB | Average loudness and overload detection | Every meter: a solid RMS bar, the peaks lighter above it; Audra settings → Mixer → Meters: RMS, RMS +3 dB, Over (1 to 10 samples) | Works (the over count on inputs and playback; outputs by their peak) |
| Post-FX metering | Meters after the EQ | Needs a driver meter source | Not yet |
| EQ and low cut | 3 bands and a low cut | The EQ panel on AN1 to IN4 and on the Main, Phones and AS 1/2 outputs (needs the driver from 2026-11-09 on) | Partly: not on the AS 1/2 and ADAT inputs or the ADAT outputs |
| EQ presets | Store, recall, import, export | The EQ panel | Works (Audra's own file format) |
| Copy, paste, clear | A channel's mix or an output's submix | The strip's Settings panel (right-click) | Works |

## The Control Room (manual 21.4)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Assign | Which outputs are Main, Main B, the Phones | Audra settings → Monitor → Control Room | Works |
| Dim, Recall | Lower Main; jump to a set level | DIM, RECALL keys | Works |
| Speaker B, Link | Switch to a second pair of speakers | MAIN B, LINK keys | Works |
| Talkback | Mic to the Phones, the rest lowered | TALKBACK key | Works |
| External Input | Plays an input on Main instead of the mix | EXT IN key | Works |
| Mono | Main in mono | The Control Room's Mono key (needs the driver from 2026-11-07 on; with an older one it stays greyed and says so) | Works |
| Mute FX | Takes the effects off Main | The Mute FX key (see [Reverb and Echo](Reverb-and-Echo#mute-fx)) | Works |

## Snapshots, groups, layouts, markers (manual 21.5)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Undo, redo | Steps back through mix changes | Undo/Redo, Ctrl+Z | Works |
| Mute, solo and fader masters | Clears and restores every mute or solo, or lets every fader link go | M, S and F in the right-hand column | Works |
| Snapshots | Eight stored mixes, named, saved to and loaded from a file | Snapshots page: Store… then a slot, as in TotalMix; right-click a slot to name it; Save to file…, Open a file…; Alt+1 to 8 | Works |
| Groups | Faders, mutes or solos that move together | Groups page | Works |
| Layouts | Stored strip arrangements | Layouts page (collapsed and hidden strips, open panels) | Works |
| Channel Layout (hide channels) | Hides channels from the mixer and matrix, or from MIDI and OSC; All, Sub | Layouts page → Channels (for: mixer / remote), or Hide in a strip's Settings panel; show: all / in mix | Works (MIDI and OSC are hidden together, not per remote slot) |
| Scroll markers | Jumps along a long row | The row's head while it scrolls | Works |

## Effects (manual 21.6)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Reverb and Echo | Effects computed on the computer | The Reverb & Echo page (see [Reverb and Echo](Reverb-and-Echo)); needs the updated driver and the Pro Audio profile | Works (a listening test on the unit is still to come) |
| FX send | What each channel sends to the effects | FX send in AN1/2's Settings panel | Partly: AN1/2 only, the driver's one send |
| FX return | How much of the effects each output plays | FX return in each output's Settings panel | Works |
| Effect presets | Store and recall effect settings | Preset in each effect: ten reverbs and six echoes of Audra's own, and 16 of yours per effect | Works (Audra's own presets and names) |

## Preferences (manual 21.7)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Meter options | Peak hold, over samples, RMS +3 dB | Audra settings → Mixer → Meters: peak hold, Over, RMS, RMS +3 dB | Works |
| Centre pan on split, no double-click, no wheel | Mixer behaviour | Audra settings → Mixer | Works |
| Layouts keep open panels | Layouts store the panels | Audra settings → Mixer | Works |
| Snapshots don't load Main / Phones | Keeps monitoring levels | Audra settings → Mixer → Snapshots | Works |
| FX send follows the faders | The FX send after the fader | Audra settings → Mixer → FX send follows (its highest submix, the Main mix, or nothing) | Works |
| Lock User Interface | Freezes the mix | The padlock in the top bar | Works |

## Settings (manual 21.8)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Talkback and Listenback setup | Mics, dim amounts, outputs | Audra settings → Monitor → Talkback, Listenback | Works |
| Main Out: Dim, Recall, External Input | Amounts and sources | Audra settings → Monitor → Main out | Works |
| Live Mode / PFL | S listens before the fader | View page → S button: PFL | Works |
| Exclusive solo | One solo at a time | View page → solo | Works |

## Hotkeys, menus and workspaces (manual 21.9, 21.10)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Keyboard shortcuts | Views, undo, zoom, panels | See [Shortcuts](Shortcuts-and-Remote-Control); Tab also walks the counter, Audra settings, a strip's panels, Quick and the Reverb & Echo page | Works |
| Workspaces, quick select | The whole setup, 30 quick slots | W, or Workspaces… under the snapshots | Works |
| Key Commands | F4 to F8 and DIM do a function | Audra settings → Remote → Key commands (F4 Dim, F5 Talkback, F6 Mute master to start) | Works |
| Reset Mix | Clean starting points | Audra settings → App → Reset the mix… | Works |
| Zoom, hide the right-hand column | Window layout | Zoom bar, Ctrl+wheel, the panel button | Works |

## The matrix (manual 22)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Matrix view | Every source against every output | Matrix (X) | Works |
| Crossed cells | Left of a source into the right of an output | The updated driver reaches them; the Matrix doesn't offer them yet | Not yet |
| Mono mode | Edits one channel instead of the stereo pair | Matrix → edit pairs: mono | Works |

## Tips and tricks (manual 23)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| Copy, paste, mirror a submix | One headphone mix from another | An output's Settings panel | Works |
| M/S processing | Mid/side recording | M/S on every linked stereo input and playback pair (its Settings, "On the unit") and on output pairs (needs the driver from 2026-11-09 on) | Works |
| Loopback recording | Record what plays | LOOP | Works |
| Dynamics (compressor, expander, Auto Level) | Even out a voice, quiet the room, punch for drums, a volume limit on computer sound | The **D** key on any input or output strip (on the computer; the Babyface has none in the unit) | Works: on an input for recordings and streams ("Audra processed mic"; you monitor straight), on an output for what apps play to its virtual speaker ("Audra Phones 3/4"). Not yet heard on the unit |
| DURec (record without a computer app) | Record to files | Top bar **Rec** (records on the computer: the Babyface has no USB-drive port) | Works (the input Quick setup works on, with Reverb & Echo as you hear them if you like) |

## Remote control (manual 24)

| Feature | What it does | In Audra | Status |
|---|---|---|---|
| MIDI control (notes, CC) | Any controller drives the mixer | Audra settings → Remote → MIDI, learned | Works |
| Mackie Control | Control surfaces with motor faders | Audra settings → Remote → MIDI → Mackie Control surface (and an extender): faders, V-Pots, buttons, banking, the display, meters | Partly: checked with a MIDI monitor, not on a real surface |
| OSC | Apps on the network | `audra --osc` (this computer only) | Partly |

## Beyond the manual

A few things in Audra aren't in RME's manual:

- [Quick Setup](Quick-Setup): your mic, its level and where you hear it, in three steps that tick themselves off.
- Mic presets: a mic's whole setup under a name, which can load each time Audra starts. See [Inputs and EQ](Inputs-and-EQ#mic-presets).
- The open-mic warning on the Now Mixing card. See [Control Room](Control-Room#open-mic-in-your-speakers).
- [Learning, Guides and Milestones](Learning-Guides-and-Milestones): tricks and tips as you work, "How do I…" guides, and milestones.

## Not applicable on Linux

DAW mode, ASIO Direct Monitoring, storing settings for all users, DIGICheck and RME's network remote are Windows/macOS features; on Linux, PipeWire and Audra's OSC cover their jobs.
