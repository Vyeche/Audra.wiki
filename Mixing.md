# Mixing

Remember: a fader sets a channel's level **in the mix you're editing** (the placard's name). See [Getting Started](Getting-Started#the-one-idea-every-output-has-its-own-mix).

## Faders and pan

Levels are TotalMix's (with the driver from 2026-11-09): **0 dB** on a stereo source (a playback, AS, ADAT) is the unit's own unity, and the faders go to **+6 dB**. A mono source (a mic or instrument input) pans by TotalMix's law: centred, each side sits 3 dB lower; panned hard to a side, it plays at the fader's level there. Mixes saved before this (snapshots, workspaces, files) are converted when they're read, so they sound exactly as they did: only the numbers changed (a playback that read 0.0 now reads −3.0).

- Drag a fader, or scroll over it. **Shift + drag** for fine moves. A fader stops at **0 dB** as it passes, like a console's detent: a few pixels more of movement take it on, and it never holds more than half a dB either side (**Shift** goes straight through, to set a tenth of a dB either side). When Audra moves a fader for you (a snapshot recall, Undo, a reset), it glides there and lands like a motorised fader, just past the mark and back; the level itself is set at once. The pointer shows what a press will do: an open hand over a cap or knob, a closed one while you hold it, crosshairs for a fine move, a pointing hand on the fader's lane (a click brings the cap there).
- **Double-click** a fader to put it back at 0 dB (Audra settings → Mixer → **Double-click resets a fader to 0 dB** switches this off).
- **Double-click the dB value** under it to type a level.
- **↑** and **↓** nudge the fader of the strip the keyboard is on, else the one under the pointer, else the selected strips (**Shift** for a finer step).
- Pan works the same way, per mix. A stereo pair pans as one: its knob is a balance, which lowers the far side and leaves the near one at the fader (playback pairs included). Its value shows in the little box beside the knob, and the knob's middle lights green while you turn it.
- A **split** channel (a playback pair split into two strips, or one side of an optical pair, AS or ADAT, that isn't linked) has a knob too: it places that channel between the two speakers, each mix its own. It starts on its own side (the left channel hard left, the right hard right), as TotalMix puts a fresh split; at the centre each side plays 3 dB lower, as a mic does. A double-click puts it back on its own side. Joining or linking the pair forgets the places; snapshots keep them, and Cue plays the cued mix's.
- Where the unit's Linux driver can't pan a channel, its knob rests greyed and its tip says why: a linked optical input pair (AS, ADAT), which has no balance here yet.
- Under M and S, each strip shows its channels' **peak** in dB (the loudest moment held for a while, then the level), so you can set gain by the numbers: −∞ in silence, red at 0 dB or over. The fader's own value sits in the little box at the foot of the strip; double-click it to type a level.
- The numbers beside a row's first meter read like a console fader's scale: **0 10 20 40 ∞** are dB below 0. Every meter also shows the scale inside itself as small dashes, the 0 dB one longest. On a short fader the scale keeps 0 and ∞ and drops a middle number.

### Levels never jump up

A click that would turn a level up a lot glides it there instead. A double-click reset, or a click on a fader's lane far above the cap, that raises a level by more than 6 dB glides it up over a third of a second. Grabbing the fader stops the glide.

A double-click never turns up what you listen on: Main, Main B and the Phones stay where they are, and a notice says to drag them up instead.

A snapshot, Undo, Redo or a workspace that turns an output, a preamp gain or a channel's level in a mix up by more than 6 dB slides it up the same way, and so does Main when one of them lets go of Dim.

## Plain words under the names

The outputs and the playback strips carry a quiet line under their names, in the room an input uses for its gain (so no fader gets shorter), saying what they are: *your speakers* and *your headphones* (the outputs Main and the Phones play from), *optical 1/2* to *optical 7/8* (the optical outputs), *your apps* for an output with **LOOP** on (the mix your apps record or stream, as after the Stream setup; the placard then reads *Now mixing · your apps (LOOP)*), *XLR outs* or *phones jacks* where Main or the Phones are elsewhere, and on the playback where it plays (*to speakers*, *to headphones*, else *computer audio*). Hover a strip's name (or press **?**) to read the same words. The optical inputs (AS1/2, ADAT3/4 to 7/8) carry *optical in 1/2* to *optical in 7/8* in the same place, matching the optical outputs below; a folded row's head speaks the same way (*computer audio feeds your speakers*). An input's hover says what kind it is: *mic or line in (XLR)*, *instrument or line jack*, *optical in (S/PDIF)* or *optical in (ADAT)*. Audra settings → **Learning as you go** → **Plain words and the sockets sketch** turns them off, and the sketch below with them. The optical input (AS1/2) is tagged **SPDIF**. A strip's Settings panel (the wrench), at the top of **On the unit**, also shows a small sketch of the Babyface's connections with that strip's own lit: the mic/line XLR inputs AN1 and AN2, the instrument jacks IN3 and IN4, the optical in, and the XLR outs, the two phones jacks (both play the Phones) and the optical out. It's a sketch, not to scale: it shows the kind of socket, not where it sits on the unit.

## A strip's keys, as in TotalMix

Beside each fader, from the top:
- **The small FX fader**: how much of the channel goes to Reverb & Echo (on an input or playback strip, its **send**, filled coral), or how much of them an output plays (on an output, its **return**, filled green). Drag it, scroll over it, or double-click it to turn it off; it moves with the knob in the strip's Settings panel. It's only there where it works: the Linux driver has one send, AN1/2's, on AN1's strip (the two share it), and every output has its return. Where a fader is too short to hold it, a small **FX** key takes its place and opens the Settings panel where its knob is (on AN1 to AN4, **Ø** gives its place to it if needed; Ø is in the Settings panel too).
- **T**: Trim Gains for this strip (see [Trim Gains](#trim-gains)), lit while it's on. On every input and playback strip.
- **Ø** (AN1 to AN4): flips the channel's phase.
- **The wrench**: the strip's Settings panel (stereo pair, gain and 48V, its sends, its mix).
- **EQ** on inputs and outputs: the EQ panel. The unit has an EQ on every input and output. With the driver from 2026-11-09 on, Audra opens it on AN1 to ADAT 4 and on the outputs up to ADAT 3/4; ADAT 5 to 8 follow once TotalMix has been recorded using them. A stereo pair's EQ goes to both its channels, as in TotalMix. Where there's no EQ key, the strip's Settings panel says why.
- **D**: the Voice panel (on an output, Loudness).

**EQ** and **D** are solid coral only while that effect is **on**. With the panel open and the effect off, the key is an outline instead, so it never looks on beside a panel that says Off.

At the foot, beside the field that says where the strip's fader goes (an output's **LOOP**), and at its height, **◀** narrows the strip to its meter (**Ctrl** + click narrows every strip to its right too). The dB value sits alone above it. Folding closes first: the value and the field fold into the switch, then the strip narrows (at once with Animations off). A narrow strip's **▶** stands at the same height, so it doesn't jump, and brings the strip back.

Under that, every input and playback strip has its **routing field**: the mix its fader edits, by name (**Main 1/2**, **Phones 3/4**), as in TotalMix. Click it for the list of outputs: an arrow (▸) marks the ones the channel already plays in. Pick one to edit that output's mix: every strip follows, as when you click that output (in [free routing](#free-routing-several-mixes-at-once), only this strip goes there).

## Picking a mix

Pick another mix (click an output, its key, or the Now Mixing card) and the strips that feed it light up one after another, then settle into the lamp's glow, so you see at once what that mix is made of. Audra settings → Look → **Animations** turns this off.

## The map: where sound goes

![The map beside AN1's Settings panel: AN1 heard in Main 1/2 at −6 dB and Phones 3/4 at −3 dB, not in the other mixes](images/map.png)

A picture of where a sound goes, so you don't have to read the Matrix:
- **Where it goes**: in an input's or a playback's Settings panel (the wrench), under Trim Gains. It shows every mix that channel could play in: a solid line with dots running along it where it's heard, with its level; a dashed line that stops short, with a bar across its end, where it isn't, saying why ("not in this mix", "muted on its strip", "the output is muted"). With Reverb or Echo on, one more box: what the channel sends into the effects ("Reverb −13.0 dB send"), or why nothing goes in ("its FX send is off"; in the simulation "the sim runs none"). For AN1/2, whose send follows its faders, a line right under the map ties the two numbers together, in the send's own words: "FX send knob −10.0 dB. One send for AN1 and AN2; it moves with their loudest fader, so the effects get −13.0 dB." (In the simulation: "on the unit the effects would get …".)
- **What plays here**: the same row in an output's Settings panel (Main, the Phones, …). It shows what plays in that output, then what doesn't, dashed, so you can see why you don't hear something; past seven, the rest are counted in a line of words ("+7 more, not in this mix"). Playback channels are named as on their strips ("PH3/4 PB"). With Reverb or Echo on, the effects have a box too: their FX return's level where you hear them, or why you don't ("held by Mute FX", "its FX is down", "nothing sent yet"; in the simulation always "the sim runs none", since it plays no effects).
- **The placard's "Fed by …" line** (at the top right, with a small map icon before it: two dots joining into one, what feeds this mix) opens the map of the mix you're editing.

The map opens right beside the panel, as tall as it, on the side away from the strip; where there's no room to the strip's right it opens on its left. Press the row again (it says **Close**), the map's **×**, or **Esc** to close it. The keyboard reaches the row too (Space opens it).

## Mute and solo

- **M** mutes the channel in every mix.
- **S** solos the channel in the mix you're editing only; the other mixes keep playing. The View page's **solo** switch picks several solos at once or exclusive (one at a time). Letting go of a solo (or a PFL, or Cue) brings back what it silenced over half a second, the gentle way Dim does, instead of all at once (TotalMix returns at once).

## The M, S and F masters

Beside Undo and Redo in the right-hand column, TotalMix's three masters:

- **M**, the Mute master: lit while any strip is muted. A press unmutes them all; a second press mutes them again.
- **S**, the Solo master: the same for solos.
- **F**, the Fader master: lit while faders move together, that is while a Fader group (Groups page) is on or two or more strips are selected. A press lets them all go, so every strip moves on its own; a second press links the Fader groups back.

Every press says what it did in a notice, since the strips it touched may be folded or out of sight: for example *Mute master: IN3/4 and ADAT7/8 unmuted. Press M again to mute them.* With nothing to act on, a press says what the key would do. Hover a master for the same.

## PFL (Live Mode)

Set the View page's **S button** to **PFL**. The S button then plays the channel **before its fader and mute**, at 0 dB, on the Cue output (usually the Phones), without changing any mix. Good for checking a source during a live show.

## Trim Gains

With Trim Gains on, a channel's fader moves its level in **every** mix by the same amount, like a trim on the input. Small coral triangles beside the fader show where its other mixes sit, and move with it.

![With Trim Gains on, the coral triangle beside the Vocal fader marks its level in the other mix](images/trim-marks.png)

- One strip: its **T** key (or **Trim Gains (T)** in its Settings panel). On every input and playback strip. While it's on, the fader's slot glows coral.
- Every strip: the View page's **trim gains: all**.
- An output whose **Follows Trim Gains** is off (in its Settings panel) is left out: Trim Gains never changes what is sent to it.

## Free routing: several mixes at once

Normally every strip edits the mix on the placard, and its routing field names it. Set the View page's **routing** to **free** and each strip's routing field picks the output that strip alone edits. The list puts an arrow on the outputs the channel already reaches. A strip you don't set follows the placard.

![Free routing: a routing field under each strip](images/free-routing.png)

Useful when you build a headphone mix for each musician: set each strip to the output you're working on, without switching the placard back and forth.

## Selecting several strips

Ctrl + click or Shift + click strips to select them. Their faders, mutes and solos then move together, and the **F** master lights.

## Groups

The Groups page sets up to four groups. A group links its members' faders, mutes or solos: move one and the others follow. Faders follow by the same travel, as ganged faders on a console do: two at the bottom rise together, and a fader pulled up from silence never throws the others to the top.

To make one: **Ctrl**- or **Shift**-click the strips to select them, press **Edit**, then the group's cell under **Mute**, **Solo** or **Fader**; press **Edit** again to finish. Strips in a Fader group move by the same travel on their faders, as a ganged console fader does. Near the bottom of a fader a little travel is a lot of dB, so a member that would jump up more than 6 dB glides there instead, and its other mixes (with Trim Gains on) follow it gently. A note says how many strips the group links; with nothing selected, it tells you to pick strips first instead of making an empty group. **Clear** empties every group; it asks first ("Clear all?", press it again), since Undo doesn't keep groups. The page says so under its keys, and while you edit it tells you what the next press does.

![The Groups page, with how to make a group under its keys](images/groups-tab.png)

## Copy, paste, clear and mirror

In a strip's Settings panel (right-click the strip), under **Its mix** on an output, or **Its sends** on an input or playback:

![A strip's Settings panel, open beside it](images/strip-settings.png)

- On an **output**: **Copy** its submix, **Paste** it onto another output, **Clear** it, or **Mirror** it (the other output then follows every change, until **Stop mirror**). **Undo** takes a mirror back with its mix, and brings one back that you stopped or ended by moving the mirrored output's own fader.
- On an **input or playback**: **Copy** its sends to every output, **Paste** them onto another channel of the same kind, or **Clear** them.

Every paste and clear is one Undo step.

## The Matrix

The Matrix (press **X**) shows every source against every output as a grid; each cell is that source's level in that output. With the plain words on, each column head has a second line saying what that output is (*your speakers*, *your headphones*, *optical 1/2*). The rows say theirs too, under each pair's name: *optical in 1/2* for the optical inputs and *computer audio* for what the computer plays. The "What plays here" map names the computer's sound *computer audio* (its TotalMix code in the line under it) and the mix *your speakers*; "Where it goes" says *speakers* and *headphones* beside the levels. An unrouted cell is a small cut in the panel; a routed one is a raised key with its dB on it. A send at 0 dB lights in the faders' metal, a muted source's sends in the mute colour, and a phase-inverted one's in red. The mix you're editing has a band of the lamp's light behind its columns.

Point at a cell and the line above the grid says what it means in a sentence ("AN1 plays in Phones 3/4 (left) at −6.0 dB"), and what a click or a drag there would do.

When you patch a cell that was off, it blooms and a pulse runs out along its row and its column, so you see which source and which output it joined.

- **Drag** a cell up or down to set its level (**Shift** for fine). **Ctrl + click**: 0 dB or off. **Double-click**: 0 dB, gliding up if that's a big step.
- Hover a cell and the line above the grid reads it out ("AN1 → Main 1/2 L (Out 1)").
- From the keyboard: the arrows move between cells, **Tab** walks them in reading order, **+** and **−** change the cell's level, and **Space** switches it between 0 dB and off.
- **edit pairs: stereo / mono** beside the title. In **stereo** (the default) a cell moves both channels of a stereo pair, as the mixer's stereo strip does. In **mono** it moves only its own row's channel, so you can send just the left of a playback pair (a click track on Pb 1, say) somewhere. Back in stereo, the pair moves together again from where each side is.

![The Matrix's edit pairs switch, set to mono](images/matrix-mono.png)

## Undo

Ctrl + Z undoes, Ctrl + Shift + Z redoes (or the **Undo** and **Redo** keys in the right-hand column, or the **Undo** key on a notice that says what changed). Undo covers the mix: levels, pans, mutes, EQ, links, output levels, and the Reverb and Echo send and returns.

An Undo, Redo or snapshot that raises an output or a preamp gain by more than 6 dB glides it up rather than jumping.
