# Room EQ

A room makes some low notes boom and others vanish, and two speakers at different distances reach you at different times. **Room EQ** tunes your speakers to your room. Each speaker gets:
- **up to eight EQ bands** (bell, low shelf or high shelf);
- a **delay**, so both speakers arrive together;
- a **level**, so both play as loud as each other.

It works on what the **computer** plays to Main: music, videos, a recording app's playback.

![Room EQ: the correction for each speaker drawn as a curve, the bands as chips, and the knobs for the picked band and the speaker](images/room-eq.png)

## Open it

Press the **wrench** on the **Main** output strip. In its Settings panel, press **Room EQ**. (It's on Main only: those are your speakers.)

## Use it

1. **Switch it on:** "Room EQ for Main".
2. **Send your apps to it.** Pick **"Audra Main 1/2"** as your output in the system's sound settings. Room EQ only tunes what plays to that speaker; Audra never changes your sound settings by itself. The line under the switch says when it's running.
3. **Pick which speaker to edit:** **Both** (the default), **Left** or **Right**.
   - **New to EQ? Start from** one of five starting points: **Less boomy bass**, **Speakers near a wall**, **Desk speakers**, **Less harsh** or **Brighter**. Each sets a few gentle bands on the speakers you're editing (it replaces your bands; delay, level and on/off stay). All of them cut, except Brighter's small lift, well under the +6 dB cap. Hover one to read what it does.
   - **What's playing** is drawn in grey behind the curves while the page is open, so you can see a band lift or dip your music. Nothing playing? The page asks you to play some.
4. **Pick a band** from the chips. Each chip shows its frequency and, once it's doing something, its gain.
5. **Shape it:**
   - **Bell, Low shelf or High shelf:** its kind.
   - **Frequency:** where it acts.
   - **Gain:** how much it lifts or cuts. Turning the gain switches the band on.
   - **Width (Q):** how narrow it is. A shelf's width stops at 0.71, where it would start to ring.
6. **Under the band's knobs, set the speaker itself:**
   - **Delay** (up to 20 ms): delay the **nearer** speaker. 1 ms is about 34 cm, so a speaker 40 cm closer needs about 1.2 ms.
   - **Level** (down to −12 dB): it only turns a speaker **down**, so match the louder speaker to the quieter one.

**Make it flat** turns every band off and puts the delay and level back to none. Room EQ stays on, and the change glides.

The curve shows each speaker's correction: the left in coral, the right in blue (drawn only when the two differ). The dashed line is +6 dB.

## Safe by design

- **Boosts are held to +6 dB in all,** at any frequency, from the lowest bass to the top. If your bands would lift more, Audra turns the whole sound down to fit and says by how much.
- **Every change glides,** including switching it on or off. When you switch it off, the bands glide flat before the speaker lets go, so nothing jumps back louder. Quitting Audra waits for that too, briefly.
- **The speaker stays with Loudness.** Room EQ runs in the same place as Main's Loudness, so your speakers are fed from one place, never two.
- **Switching it off while apps play there asks first.** Those apps would move to your speakers untuned, so a second press is needed.

## What it can't do

- **Your mic isn't tuned.** A mic heard straight through the unit never passes through the computer.
- **It follows Main's playback channel:** if you also sent that channel to the Phones, it's tuned there too.
- **On a split Main** (two mono outputs), only the left output gets the tuned sound. Link Main as a stereo pair to tune both speakers.
- **For a quick fix with no delay,** the Main strip's own 3-band EQ runs on the unit itself.

Room EQ needs the unit in Pro Audio mode, like Reverb and Echo.
