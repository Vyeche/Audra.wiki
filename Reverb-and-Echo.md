# Reverb and Echo

The Babyface has no effects processor of its own: it leaves Reverb and Echo to the computer, as TotalMix FX does. The unit mixes an **FX send**, Audra runs its own Reverb and Echo on it, and the result comes back as the **FX return**, which each output plays at its own level.

So three things must be up before you hear anything:
1. an effect switched on,
2. a send into it,
3. a return in the mix you listen to.

The Reverb & Echo page tells you which one is missing and gives you the one press that fixes it.

**Audra starts with no effects**: Reverb and Echo off, and every FX send and return off; the knobs keep your settings. The page says so ("Both off: Audra starts dry each time", naming the snapshot that brings them in) with a **Recall its snapshot** key, and an effect that is off keeps its knobs' settings with their arcs muted: a lit arc means it plays. A knob's arc grows from its default, so at the defaults nothing is lit and a lit arc shows what you changed. For reverb and echo, recall the snapshot **"Talking + reverb"** (put on the first free snapshot key once): the talking setup with AN1's send at −10.5 dB and the Phones' return at −1.5 dB, Reverb and Echo switched on. Each snapshot keeps whether Reverb and Echo were on, so recalling another one switches them off again.

The effects come back at their knobs' levels, as TotalMix's do: the unit hands the FX send over 6 dB down (its 0 dB is half the mixer's unity; measured on the unit), and Audra makes it up, as TotalMix does in its returns. Checked end to end: an echo at send −1.5, volume −8 and return −1.5 came back 7.5–7.9 dB under the dry sound, the knobs' 8.

Switching an effect off fades it out over a moment (about 30 ms) rather than cutting its tail, so there's no click in your ears or in a recording.

**In recordings**, at the foot of each effect: whether **Rec** (the red dot at the top) records that effect into your recordings, as you hear it. Both are on to start; press one to leave that effect out of recordings (it still plays in your speakers). A recording's note names the effects it really holds. It lights while the effect would really go in, and shows as an outline with Rec's red dot while it's included but the effect is off or not heard yet. Audra settings → App → Recordings has the same two switches (*Reverb in recordings*, *Echo in recordings*).

While the faders show FX sends with both effects off, the column's header says *FX sends · Reverb and Echo off* and has a **Turn on Reverb** key beside **Back to**; with an effect on but nothing heard in the mix you're on, it says *FX sends · not heard in Main 1/2 yet*, with **Make it heard** where that press is the fix (the return, and a send if none is up, in one press; Undo takes it back). While **Mute FX** holds the mix, it says *FX sends · effects muted in Main 1/2*, or *FX sends · Mute FX is on* when nothing would be heard there anyway, with a **Release Mute FX** key beside **Back to**. So a raised send never just stays silent.

## Before you start

- **The updated driver.** Reverb and Echo need the driver from 2026-11-05 on, which opens the unit's FX channels. If you installed the packages, build and install them again; for a driver installed by hand, the [README](https://github.com/Vyeche/Audra/blob/main/README.md)'s "Updating an installed driver" has the steps. After installing it, reboot: a replug isn't enough. The README also has a way to load it without a reboot, but it stops all sound for a few seconds, and on Wayland it stops screen sharing too, so a remote desktop such as RustDesk drops: do that one at the machine.
- **The Pro Audio profile.** PipeWire's stereo profile opens only two of the unit's channels, and the effects use channels 13/14. The page has a key that switches the card to **Pro Audio**. Audra never switches it on its own.

## Switch an effect on

1. In the right-hand column, open the **Reverb & Echo** page (its bar is under Snapshots). On a window under about 950 px tall, its key (under the snapshot keys) opens the page as a card beside the column instead; its ×, **Esc** or the key again closes it.
2. Press **Reverb** (or **Echo**).

While either effect is on, the page's bar keeps a lit dot, so you can see it even with the page closed.

**Lit means heard.** An On key that is on but can't be heard yet shows *armed*, a tinted outline. It lights only once the effect actually reaches your ears. Its tooltip says *The Reverb is on, not heard yet: the page says what's missing*.

## What the page says

Under the bar, one line says what stands in the way, with a key for it where there is one. In the order Audra checks them:

| The page says | What to do |
|---|---|
| *Needs the updated driver, which opens the unit's FX channels.* | Install the driver (see above). |
| *Needs the Pro Audio profile: the stereo one opens only two channels.* | Press **Switch to Pro Audio**. |
| *The driver opens 12 channels; the FX pair needs the updated one.* | The driver is the old one: update it. |
| *Needs pw-record and pw-play, PipeWire's own tools.* | Install PipeWire's command-line tools. |
| *Looking for the unit…* | Wait a moment; check the unit is plugged in. |
| *Not heard yet: AN1/2's FX send and Main 1/2's FX return are off.* | Press **Make it heard**. Once pressed, the key stays in its place, lit, as **Turn it back down**: press it to lower what Make it heard turned up, and only that, even after other changes (it waits half a second, so a double-click doesn't undo itself). With a live mic (48V, or its gain at 20 dB or more) it never turns the reverb up in your speakers, where it could howl: it turns it up in your headphones instead (and takes the speakers' FX return down if it was up), and its note says so. While the speakers are on, the page then says *Kept out of your speakers*. If a live mic's reverb is already in your speakers (turned up by hand, a snapshot, Mute FX released), the page and the column's top card say so whichever mix you are editing, with **Move it to the headphones** (or **Take it out of the speakers** when no headphones are assigned). |
| *Reverb and Echo hear nothing yet: AN1/2 is down in every mix, and its FX send follows its faders.* | Bring AN1/2 up in a mix (see [The FX send](#the-fx-send)). |
| *Mute FX is holding Reverb and Echo off Main 1/2.* (or *the Reverb*, *the Echo*, whichever is on) | Press **Release Mute FX**. Mute FX is named first, as it's your own switch; once it's released, the page names anything else still in the way. |
| *Mute FX is holding Reverb and Echo off Main 1/2, and no FX send is up yet either.* | Press **Release Mute FX**, then **Make it heard** (or raise a send). Both are in the way: Release alone would still leave the effects with nothing to play. |
| *Running at 48 kHz, into Main 1/2.* | Nothing: you should hear it. Press **Hear a clap** to check: you hear one short clap, then what Reverb and Echo make of it, with no mic needed (not while the mix is locked). If you hear nothing at all, not even the clap, the Babyface isn't playing Audra's return: update the driver (the 2026-11-09 one arms the unit's effects channels). |

**Make it heard** sets AN1/2's FX send and this mix's FX return, whichever are off, to −10.5 dB and −1.5 dB (the levels of TotalMix's own test), in one press and one Undo step; the return glides up. A notice says what it did (*Made it heard: AN1/2’s FX send is up and your speakers' FX return is on.*) with an **Undo** key. While an effect is on with **In recordings** lit but isn't heard yet, the page adds *Rec records an effect as you hear it, so it waits for this too.*

Under the line, two meters show what goes in (**Send**) and what comes back (**Return**).

The first time the effects go from silent to heard by your hand, the lit On key flares for a moment: that's the sound coming in. The first time you hear the reverb is also a milestone, **Reverb in your ears**.

## Types and knobs

Each effect is a framed unit: its On key, its type, its preset, then its knobs, each with its value under it. A double-click puts a knob back.

**Reverb** has ten types (the **Type** list beside its key; a preset sets the type and every knob at once): Small room, Medium room, Large room, Walls, Warm, Slap, Space, Long and bright, Gated and Envelope. Its knobs: **Pre-delay**, **Room**, **Smooth**, **Low cut**, **High cut**, **Width** and **Volume**. "Long and bright" has **Time** and **High damp** in place of Room; Gated and Envelope add **Attack**, **Hold** and **Release**. Point at any knob for what it does.

**Echo** has three: Stereo, Cross and Ping-pong. Its knobs: **Delay**, **Feedback**, **High cut**, **Width** and **Volume**.

## Presets

The capsule under the type is the effect's **Preset** menu.

- **Load** one of Audra's own: ten reverbs, the gentlest first (Just a touch, Close vocal, Small studio, Warm wood, Big hall, Bright and long, Tight slap, Outer space, Gated drums, Swell), and six echoes (Slapback, Dark tape, Ping-pong, Dotted eighth at 120, Cross trails, Quarter at 120). **Default** goes back to the effect's own settings. Loading a preset never switches the effect on or off.
- The capsule names the preset you're on, "Preset: Close vocal", and adds ", changed" once you turn a knob.
- **Save as new…** opens a name field with a name suggested ("My close vocal"). Type a name and press **Save** (or Enter); a name you've used says **Replace** and replaces that preset.
- **Open a TotalMix preset…** opens a TotalMix FX Reverb (`.tmrv`) or Echo (`.tmeo`) preset file. It joins your presets under the file's name (with a number if you have one by that name: a file never replaces yours) and loads. The type, times, cuts and width come in as TotalMix saved them; the volume comes in at 0 dB at most, so a file you haven't heard can't jump in loud (turn it up by hand if you like). It leaves the effect on or off as it was. A file Audra can't read (a reverb type it doesn't have, say) changes nothing and says why. **Esc** gives up. Each effect keeps up to 16 of your own.
- To remove one of yours, load it, then choose **Remove "…"** in the menu, and choose it again to confirm.
- **Your last settings**: if you load a preset over settings you haven't saved, they wait at the top of the menu under this name, so trying presets never loses your own.

Saving your first preset is a milestone, **A sound of your own**.

## The FX send

Every input and playback has an FX send, under **To Reverb & Echo** in its Settings panel (right-click the strip, or Space with the keyboard on it). A pair's two channels share one send, as AN1 and AN2 do: the row under the knob names the channel it's shared with, or says *for both sides of this pair*. This needs the Babyface driver from 2026-11-09; with an older one only AN1/2 has a send, and the other strips say so.

AN1/2's send is the one that can follow a fader; every other send is a fixed level (its row says *A fixed level*). As in TotalMix, AN1/2's send follows its faders: by default its highest submix, so pulling AN1 down in its mixes takes its reverb down too. A muted channel sends nothing. Audra settings → **Mixer** → **FX send follows** picks *its highest submix*, *the Main mix*, or *nothing (a fixed send)*. The row under the knob says which ("Follows its highest fader").

### FX sends on the faders

**FX sends on faders**, on the Reverb & Echo page, turns the mixer into the reverb's mix, as TotalMix's FX-send view does:
- Every input and playback fader sets its FX send instead of its level in the mix. The faders' slots glow amber, and each strip's foot shows an outlined **FX send** band in place of the mix's name.
- The Now Mixing card reads **Reverb & Echo · Now setting FX sends**, says what feeds the effects, and has a **Back to Main 1/2** key; the lamp falls on the strips that send something.
- Output faders stay your listening volume (each output's return is in its Settings panel).
- A double-click turns a send off, never up; ↑ ↓ move the send of the strip the keyboard is on; a typed level goes to the send. The lock holds the sends, and Undo takes a move back.
- Selected strips, and strips in a fader-linked group, move their sends together by the same step, as they move in the mix.
- **F** switches it on and off from the keyboard. To leave: **F**, **Esc** (with nothing else open), the key again, **Back to …** on the card, or any strip's **FX send** band. Audra always starts with the faders on the mix.

## The FX return

Every output has an **FX return** knob in its Settings panel, under **From Reverb & Echo**: how much of the effects that output plays. A double-click turns it off, never up. So you can have reverb in your headphones and none on your speakers, or the other way round.

## Mute FX

**Mute FX** in the Control Room takes the effects off Main (and Main B). Your return levels are kept, and come back when you press it again, or when Audra quits; after a crash they come back at the next start. While it holds, the return row says *Held off by Mute FX*, Main's **FX** key on its strip lights in the mute colour instead of coral (still set, not heard; point at **Mute FX** and a ring lights round that key, point at Main's strip and **Mute FX** is ringed; with Mute FX off, pointing at it rings Main's FX key faintly, to show what it would silence; on a tall window, where FX is a small fader, it fills in the mute colour), and with the faders showing FX sends the header says *FX sends · effects muted in Main 1/2*. Rec leaves the effects out of a take while Mute FX silences the mix you listen on, and its key drops the *+ Reverb*.

## Safe by design

- The driver starts every return at off.
- The effects never feed back into themselves. The unit powers up with the FX return mixed into its own FX send, close to full level, and the driver never clears it, so every echo repeat and reverb tail went round a second time. Audra clears it when it starts, whenever an effect switches on, and after the computer wakes (checked on the unit, 2026-11-09).
- The page's keys never set more than TotalMix's test levels (send −10.5 dB, return −1.5 dB), and the return glides up to them.
- A return knob's double-click turns it off, not up.
- A snapshot or Undo that raises a return by more than 6 dB glides it up.
- Reset Mix's **Clear channel effects** turns the send and every return off.

The send and the returns are part of the mix: Undo covers them, snapshots keep them, and the lock holds them. The effects' own settings, Mute FX and the profile switch are not.

## From the keyboard

With the page open, **Tab** reaches the page's key, each On key, each type, each preset and each knob. **←** **→** or **+** **−** turn a knob, change the type, or load the next preset at once, so you can flip through them while you listen. **Space** or **Enter** presses a key.

## Under the hood

While an effect is on, two PipeWire streams run, `audra-fx-send` and `audra-fx-return`. They stay on the unit (never moved to another device) and add about 16 ms on top of PipeWire's own buffer. The return is silent on every channel but the FX pair, so it adds nothing to what other programs play.

If you hear nothing, see [Troubleshooting](Troubleshooting#i-switched-reverb-on-and-hear-nothing).

Checked on the unit (2026-11-09, driver from that day): a tone sent into Reverb came back on the Phones as a tail of about 0.4 s, Echo as repeats every 0.4 s, and **Hear a clap** as a clap with its tail. Before that driver the unit ignored the FX return, so nothing was heard, not even the clap.

## Hearing it without the Babyface

In the simulation the effects don't run live, so with Reverb or Echo on the page offers **Hear a sample**: a clap as it is, then the same clap through Reverb and Echo as you've set them, played once and quietly on this computer (about 3 seconds, at the interface sounds' volume). Change the room or the echo and press it again to hear the difference. It never plays while the window is locked.
