# Troubleshooting

## "No device" when Audra starts

- Is the interface plugged in and switched on, in **PC mode** (the meters show nothing at power-on, not "CC")?
- Is the driver loaded? `cat /proc/asound/cards` should list `BabyfacePro`. If not: `sudo modprobe snd-usb-babyface-pro`.
- After a kernel update, DKMS rebuilds the driver only if that kernel's headers are installed.
- Is another mixer, such as TuxMix, holding the interface?

Audra waits for the interface and picks it up when it appears.

## My mix was different after a reboot

The interface can't report its mixer back, and the driver resets the mixer when it loads. Linux's ALSA state saves it at shutdown and restores it at boot. After your first setup, run once:

```sh
sudo alsactl store BabyfacePro
```

so a replug before the next shutdown doesn't lose it.

## One side of my headphones is silent

This happened with a linked stereo pair whose two sides had different levels in a mix: the strip showed the left side's level, while the right side's send stayed down. For example, AN1/2 linked by a mic preset, with AN2's send to the Phones left at nothing.

Audra now prevents it: linking a pair gives its right side the left's level in every mix (and the left's mute), as TotalMix does, and each time Audra starts it makes every linked pair whole again. If you still hear one side:

- Move the strip's fader a little, or set the send in [Quick](Quick-Setup#3-hear-it): a move writes both sides.
- Turn **Stereo pair** off and on again in the strip's Settings panel: linking copies the left side to the right.
- One mic on AN1, with AN1/2 linked, plays on the left only. Switch on **AN1 on both sides (AN1 → 2)** in AN1's Settings panel to hear it on both sides. A mic preset saved that way keeps it.

## I switched Reverb on and hear nothing

The Reverb & Echo page says what's missing, one thing at a time, and the On key stays *armed* (an outline, not lit) until the effect can be heard. Read the line under the page's bar, and work down:

1. **"Needs the updated driver…"** or **"The driver opens 12 channels…"**: the driver from 2026-11-05 on opens the FX channels. Install it as the [README](https://github.com/Vyeche/Audra/blob/main/README.md) says, then reboot (a replug isn't enough). `amixer -c BabyfacePro contents | grep -A2 "FX Return"` should then list six controls. Loading it without a reboot stops all sound for a few seconds, and on Wayland it also stops screen sharing: if you're working over a remote desktop such as RustDesk, you'll be cut off, so do it at the machine.
2. **"Needs the Pro Audio profile…"**: press **Switch to Pro Audio**. If that fails, the notice says so: choose **Pro Audio** for the Babyface in your sound settings, or in `pavucontrol` → Configuration.
3. **"Needs pw-record and pw-play…"**: install PipeWire's command-line tools.
4. **"Not heard yet: … are off."**: press **Make it heard**. It sets AN1/2's FX send and this mix's FX return to −12 dB.
5. **"Reverb and Echo hear nothing yet: AN1/2 is down…"**: the FX send follows AN1/2's faders, so with AN1/2 down in every mix nothing reaches the effects. Bring AN1/2 up in a mix, or set Audra settings → Mixer → **FX send follows** to *nothing (a fixed send)*.
6. **"Mute FX is holding Reverb and Echo off…"**: press **Release** (or **Mute FX** in the Control Room).

Two more things to check:
- **The page speaks for the mix you're editing.** If it says *Running at 48 kHz, into Main 1/2.* but you listen in your headphones, the Phones' FX return may still be off. Pick the Phones on the placard and press **Make it heard** there, or raise **FX return** in the Phones' Settings panel.
- **Only AN1/2 has a send.** The driver opens one FX send, AN1/2's, so a guitar on IN3/4 can't go to the effects yet.

See [Reverb and Echo](Reverb-and-Echo).

## "Open mic in your speakers"

The Now Mixing card says this (click the line to see why and what to do) when a mic input with 48V on, or 20 dB of gain or more, is unmuted and sent into Main or Main B. With the mic near your speakers it can howl, so Audra says it in any view.

- **Take it out** sends that mic nothing in that mix, and only that: your headphones keep it. **Undo** brings it back.
- **Hide: I listen on headphones** if it is: no more warning for that mic in that mix, remembered between starts. **Audra settings → App → Warn about open mics in the speakers again** brings the warnings back.

To hear yourself without the risk, listen on the Phones instead: in Quick, **Listen on the Phones**. See [Control Room](Control-Room#open-mic-in-your-speakers).

## Other apps only see two channels

PipeWire picks a stereo profile by default. Switch the card's profile to **Pro Audio** in your sound settings (or `pavucontrol` → Configuration) to get every channel. The Reverb & Echo page has a key for it too. With the 2026-11-05 driver the Pro Audio nodes have 14 channels: the 12, then the FX pair.

## Glitter on the controls (AMD RX 9000 graphics)

Audra turns off the colour compression that causes it on RDNA4 cards. If you set your own `RADV_DEBUG` flags, Audra keeps them; `AUDRA_KEEP_DCC=1` turns its fix off.

## The UI sounds play in my headphones

They play on the default output, usually the Babyface. To silence them, press the **notes** button in the top bar, or use Audra settings → **Look** → **Motion and sound** (**Sounds when clicking and moving around**, and **Celebration sounds** for the milestones' notes). Or keep them and send the "Audra UI sounds" stream to other speakers in your system's sound settings, which also keeps them out of your recordings. Audra already holds back its win notes and the clip tick while it's recording or an app is using your mic, makes no sound when you lock it, and makes none for presses from a control surface or remote.

## "Some settings couldn't be read"

Audra keeps its settings in `~/.config/audra/gui.json`. If part of that file is damaged, Audra keeps everything it can still read (your mic presets and names included), puts the rest back to their defaults, keeps a copy of the old file as `gui.json.bad` beside it, and says so in a notice. If saving the settings ever fails (a full disk, a read-only folder), a notice says so too: what you change is then lost when Audra closes.

## "Reverb and Echo work up to 48 kHz"

At 88.2 kHz and above, the Babyface's connection to the computer has no room for the effects' channels, whatever the profile. Set 44.1 or 48 kHz in the device panel (F3) to use Reverb and Echo.

## Something else

Open an issue on this repository with what you did, what you expected and what happened. A screenshot helps.
