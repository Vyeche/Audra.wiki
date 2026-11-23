# Quick Setup

Quick is the fastest way to "my mic, at a good level, in my headphones". It walks you through three steps, and each one ticks itself off when it's right, read from the mix itself. You can stop there, or go on to the Mixer for the rest.

Audra opens on it the first time. To open it later, click **Quick setup** in the top bar, or press **Ctrl + Tab** until it shows. The right-hand column stays where it is, so the Main and Phones levels and the Control Room keys are still at hand.

At the top, **Quick setup** says what's left: *Audra runs your Babyface’s mixer. Set up your mic, its level, and where you hear it, one step at a time.* Once all three steps tick, it says *All set: you'll hear yourself where you listen. The Mixer has the rest.* (If a mic is open in your speakers too, it says so instead, and points at the warning in the right-hand column.)

## What are you doing?

At the top, four cards set the unit up in one press, with one Undo (a card stays lit while the mix is still what it set; after you change something its note says so and its Undo steps aside, since it would take back your change instead; clicking 48V when the card asks for it counts as part of the setup, and the card's Undo turns 48V off again too; a setup changes only the levels its note names, whatever Trim Gains or fader groups are set to). With the plain words on, the whole page speaks them (the cards, their notes and step 3 all say *your headphones*): *Your mic (AN1) in your headphones at −3 dB, computer audio at −10 dB. Your speakers don't play the mic.* While your mic's 48V is still off, the note says so (*48V is still off: step 1 says how to tell if your mic needs it*), and step 1 says how: *Speak first: if step 2’s meter moves, leave 48V off. If not, click 48V? once.* Once you click it, that line goes. A **Podcast or call** card also says what to pick in your call app (*Next: in your call app, pick the Babyface as the mic and as the speaker*), and a **Record** card reminds you that **Rec** at the top records your mic with no other app. **I can't hear it**: under step 3, one press fixes whatever Audra holds back in the mix you listen on (a mute, a send at nothing, the output turned down, Dim, a solo on another strip) as one Undo step, and says what it did (the key reads *Fix it: I can't hear it*, outlined in amber, while step 3 says there is a problem; it never sends a mic into your speakers, since that could howl: every live mic already playing there (any mic, muted or not) is taken out first, then the speakers come up; while step 3 warns about an open mic in your speakers, only its **Listen on your headphones** key shows; an output turned far down, below −30 dB, comes up to −20 dB); when nothing in Audra is in the way it says where else to look. **Two mics** (a guest on AN2): Quick setup works on one mic at a time, so pick the second in **Source** and do the steps again; **Rec** records both mics to one file, AN1 on the left and AN2 on the right, so each voice can be set on its own later (played as it is, each voice sits in one ear; the key says *Rec AN1 + AN2*), once the second is sent to a mix that plays (not muted or all the way down) and is not muted itself; while Voice shapes your mic, Rec records that mic alone, and a second mic with Voice on it goes into the two-mic take without its Voice (Rec's hover says so). The Record card's mix holds a second mic only once you raise it there in the Mixer. Don't link two people's mics as a **Stereo pair**: that is for one stereo source. **Podcast or call** (your mic and the computer in the Phones, the mic kept out of the speakers), **Headphone mix** (the Phones play the speakers' mix), **Record** (a spare output's mix of mic and computer, looped back for your recording app; the mic kept out of the speakers; for just your voice, dry, its card says to pick the Babyface's mic input instead) and **Stream** (both; its card also says to mute your streaming app's Desktop Audio. With **Voice** on for your mic, Stream sends your voice shaped, as *Audra processed mic*, and the looped mix carries the computer alone: add both inputs in your streaming app, and **Cough** silences the stream too. With Voice off, pick the looped mix alone, not *Audra processed mic* as well, or your voice goes out twice). The looped-back output then reads *your apps* in the Mixer. **Call on my speakers** (for anyone who doesn't wear headphones): the call plays in your speakers and your mic goes only to the call, straight from the Babyface, never into the speakers; step 3 then listens on the speakers and says you needn't hear yourself. Others hear an echo? Turn the speakers down a little, or use headphones. Step 3's open-mic warning offers it too (**No headphones: Call on my speakers**). Record and Stream need the Babyface in its normal PC mode: in Class Compliant mode the unit can't loop a mix back, and the card says so and changes nothing. Under them, **Keep this mix as My setup** saves the mix you have now as your own. Once kept, it becomes a fifth card, **My setup**, which brings that mix back in one press, levels gliding as a snapshot's do (Undo takes it back); the card is lit while the mix is still exactly your setup, and goes out on your first change, as a snapshot does. To keep a different mix instead, press **Keep this mix instead…** beside it: it asks first (**Replace**, or **Cancel** or Esc), so a slip never loses your setup.

The step to do next carries the weight: its number and its line stand out, the done ones step back.

## 1. Your mic

- **Source**: the input you're setting up, named as the Mixer names it ("AN1 · MIC").
- **Mic preset**: once you've saved a mic preset (see [Inputs and EQ](Inputs-and-EQ#mic-presets)), pick it here to load the mic's whole setup at once.
- **48V**: phantom power, for a condenser mic. It takes two clicks, as everywhere in Audra: the first shows **48V?**, the second switches it on.

The line under the step says what to do, for example *48V is off. A condenser mic needs it: click 48V twice. A dynamic mic doesn't.* A dynamic mic's preset (one saved with 48V off) finishes this step without 48V.

## 2. Its level

A large meter with a band marked **speak here** (−18 to −6 dB), and the **Gain** knob beside it, reading like the strips do ("+35 dB"). In the Mixer, the same band shows as a thin green bracket beside your mic strip's meter (−18 to −6 dB on its scale) until you've done the mic guide, so you can set the gain there too. The meter goes amber above the band and red from −3 dB, as every meter in Audra does. Under them, the **AutoSet** switch: on, Audra turns the gain down by itself if you get too loud (never up); see [Inputs and EQ](Inputs-and-EQ).

To set your level, talk as you will on the call or the stream and turn the gain until your peaks land in the band. The line under the meter tells you how it's going:

- *Too quiet: about 18 dB more gain (to +53 dB) puts your peaks in the band (−18 to −6 dB), without raising your voice.* It works out how much from your peaks, so turn the gain up by about that much rather than speaking louder. If Audra's own **Pad** (−20 dB) is on, it says to switch that off first; at the top of the gain, it says to check the mic's own pad.
- *Good level: your peaks sit in the band.*
- *A little too loud: turn the gain down a few dB.*
- *Too loud, about to distort: turn the gain down.*

While your voice sits in the band, the band glows. A source without a gain knob (playback, say) asks you to set it at the source instead.

## 3. Hear it

- **Listen on**: the mix you listen on. For a mic it starts on the Phones.
- **Send**: how loud your source is in that mix, with its level in dB.
- **Unmute**: shows when the source is muted.

The line says what stands in the way (*AN1 is muted: unmute it below.*, *Nothing is sent to Phones 3/4 yet: raise the send.*, *Phones 3/4 is turned all the way down: raise it on the right.*), then where you'll hear it: *You'll hear AN1 in Phones 3/4 (your headphones).*

Quick's **Listen on** is its own. Choosing a mix there doesn't change the mix the Mixer is editing, the Matrix or the light on the strips. When the two differ, the Now Mixing card at the top right says so under its name: "Quick listens on Phones 3/4".

### An open mic on the speakers

If you pick Main (or Main B) for a mic with 48V on or 20 dB of gain or more, step 3 doesn't tick. It stays in its warning colour and says *Speakers and an open mic can howl: AN1 plays in Main 1/2 (your speakers). Listen on the Phones, or keep the send low.* Press **Listen on the Phones** to move it to your headphones.

The same warning shows in every view, on the Now Mixing card. See [Control Room](Control-Room#open-mic-in-your-speakers).

## 4. Make your voice sound good (optional)

After the three steps comes an optional fourth, right on the page: under **A sound for others**, three sounds, **Clear Calls**, **Streamer** and **Podcast** (Voice's own presets). Picking one turns Voice on with it. The **Voice: shapes how others hear you** switch turns Voice on or off, and the line under the title says the one thing to do in your call app: pick *Audra processed mic* as the mic. **Open Voice** opens the mic's full Voice panel in the Mixer without changing anything (from the keyboard, the keyboard follows into it and lands on its **ON**). **Not now** folds the step to one quiet line, *4 Make your voice sound good (optional)*, with a **Show** key that brings it back. It ticks once Voice is on (the tick draws in, as the other steps' do), and it isn't one of the three that make *All set*. In the simulation it says *On, but this is the simulation: nothing is shaped*, as the Voice panel does. See [Voice and Loudness: the D key](Inputs-and-EQ#voice-and-loudness-the-d-key).

![Quick setup's fourth step](images/quick-step4.png)

## On wide and short windows

On a wide window (about 1280 px across or more with the right-hand column open, such as 1280x700, 1440x900 or 1920x1080), the four steps stand in two columns, every one open: **Your mic** and **Its level** on the left, **Hear it** and **Make your voice sound good** on the right. The level meter stays in view while you talk.

On a window that's narrow and short too (such as 900x700), they stay in one column and a finished step folds to one line: its tick, its name and its status, with a **Change** button that opens it again. A folded step stays folded while your level comes and goes as you talk, and opens by itself if it needs you (too loud, or a mic open into your speakers).

## When a step ticks

A step that becomes done draws its tick in, as if by a pen, with one soft note (once a session for each step, while Quick is on screen). Finishing all three is a milestone, **All set**. See [Learning, Guides and Milestones](Learning-Guides-and-Milestones).

## From the keyboard

In Quick, **Tab** and **Shift + Tab** walk the setup's controls in the order they stand. On a control:
- **←** **→** or **+** **−** turn the gain, move the send, or choose the option before or after in a list (a list's menu itself opens with the mouse);
- **Space** or **Enter** presses a key (48V still takes two presses).

**Ctrl + Tab** goes on to the next view.
