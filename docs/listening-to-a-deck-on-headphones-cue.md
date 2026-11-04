[ReaScratch](../README.md) › Listening to a deck on headphones (Cue)

<!-- Generated from the manual's source, which is not in this repository (tools/make_docs.py). A change made here is lost at the next build: please report it as an issue -->

## Listening to a deck on headphones (Cue)

Like the CUE (PFL) on a DJ mixer, you can preview a deck on headphones even while the crossfader has cut it.

To hear the cue apart from the main output, your headphones need an output of their own, other than the main channels 1/2 (3/4, for example): an audio interface with four or more output channels, or a DJ controller with a built-in audio interface. In the cases below you cannot hear them apart. The main output plays as usual in all of them.

- **Only the PC's built-in audio**: there is one pair of outputs (1/2), so the cue and the main output mix on it. REAPER cannot use separate Windows audio devices (the built-in headphone jack and HDMI, for example) at the same time.
- **A unit whose headphone jack plays the same sound as the main output** (such as one with two output channels): you cannot give the headphones an output of their own.
- **A unit whose own mixer sets what goes to the headphones** (such as RME TotalMix): if the headphone output also has the main sound mixed in, they will not be separated. In the unit's mixer, send only the `Cue` track's output to the headphones.

If separate outputs are not available, do not pick the main output in the setup output list (the cue would be added to the main output). Instead, close the list without choosing (`Esc` or a click outside it): the `Cue` track then goes to no output (setup asks again the next time you run it). To hear the metronome in the main output, set `Metronome out` to `Headphones and main` ([“Listening to a metronome while you play”](listening-to-a-metronome-while-you-play.md)).

1. Running setup creates a `Cue` track. Each deck (`scratch engine`, `scratch engine B`) becomes 8 channels and sends its cue sound from channels 5/6 and its metronome from channels 7/8 to the `Cue` track.
2. Cue is switched on/off per deck. On the Reloop Buddy, each deck's headphone button toggles it; on the DDJ-FLX4 and DDJ-FLX2, each deck's headphone `CUE` button (set by their presets). Clicking the `phones` lamp on the JSFX screen or the `H` key also toggles it. The lamp lights while it is on.
3. The headphones receive the pre-fader and pre-crossfader sound (post-effects). Switching fades over 5 ms, so there is no click.
4. `Cue mix` in the `Cue` track's FX (`DJ cue mix (headphones)`) sets the blend between the cue sound and the main sound: 0 = cue only, 1 = main only, 0.5 = an equal mix. When you turn a controller knob (such as BROWSE on the Buddy), the screen shows both shares, such as `headphones: cue 70 % / master 30 %`. `Level` is the headphone volume (dB).

- The main sound is each deck track's sound after its fader (the master's effects are not applied).
- The `Cue` track's fader and mute work too. To change the headphone output, choose it under `Hardware output` in the `Cue` track's `ROUTE` button (the chosen output is kept even if you run setup again, unless the current audio device does not have that output; then you are asked again).
- The note number of the headphone button is `Cue button note` on the setup screen's `More` tab (`Buttons` group) (on the channel of `Mixer MIDI channel`, where 0 = the deck's channel; −1 = not used). 27 for the Buddy, 84 for the DDJ-FLX4 and DDJ-FLX2; other controllers' presets set it too (−1 on controllers without a headphone CUE button).

---

← [Projector output](projector-output.md)   |   [Contents](../README.md#documentation)   |   [Listening to a metronome while you play](listening-to-a-metronome-while-you-play.md) →
