[ReaScratch](../README.md) › FAQ (how it works and other software)

<!-- Generated from the manual's source, which is not in this repository (tools/make_docs.py). A change made here is lost at the next build: please report it as an issue -->

## FAQ (how it works and other software)

**Contents**

- [Why not just use DJ software such as rekordbox?](#why-not-just-use-dj-software-such-as-rekordbox)
- [Is there DJ software that scratches without changing the pitch?](#is-there-dj-software-that-scratches-without-changing-the-pitch)
- [Can the Bitwig–rekordbox integration edit scratches?](#can-the-bitwigrekordbox-integration-edit-scratches)
- [How does it scratch without changing the pitch?](#how-does-it-scratch-without-changing-the-pitch)
- [Don't the grains sound muddy when they are simply lined up?](#dont-the-grains-sound-muddy-when-they-are-simply-lined-up)
- [How is this different from key lock (time stretching) in DJ software?](#how-is-this-different-from-key-lock-time-stretching-in-dj-software)
- [Does a record-like movement, where the pitch follows the speed, need a separate engine?](#does-a-record-like-movement-where-the-pitch-follows-the-speed-need-a-separate-engine)
- [Does it use a time-stretching library such as Rubber Band?](#does-it-use-a-time-stretching-library-such-as-rubber-band)
- [If Rubber Band does not play backwards, how does Mixxx play in reverse?](#if-rubber-band-does-not-play-backwards-how-does-mixxx-play-in-reverse)

This section summarizes questions asked since the release. Answers about other software cover what could be checked in public documents and source code in October 2026.

### Why not just use DJ software such as rekordbox?

ReaScratch was made because these two could not be found:

- Scratching without a pitch change
- Editing scratches as automation inside a DAW ([“Scratching from envelopes (patterns)”](scratching-from-envelopes-patterns.md))

Hot cues, memory cues, BPM, beat positions and key can be loaded from an XML exported from rekordbox ([“Loading cues from rekordbox”](basic-use.md#loading-cues-from-rekordbox)).

### Is there DJ software that scratches without changing the pitch?

None was found. Most DJ software turns key lock (Master Tempo in rekordbox) off only while you scratch. Mixxx, for example, turns key lock off while scratching and below 0.1x or above 1.9x speed, and switches to a read where the speed is the pitch (`enginebuffer.cpp` in its source code). For other software, too, there are many reports that key lock turns off by itself while scratching, or that the sound breaks up if it stays on.

### Can the Bitwig–rekordbox integration edit scratches?

No. The integration added in Bitwig Studio 6.1.4 (October 2026) brings in the rekordbox library and its analysis (BPM, key, hot cues, beatgrid, phrases). It does not bring in scratches, jog movements or recorded performances.

### How does it scratch without changing the pitch?

It plays short slices of the sound, called grains (50 ms by default), always at normal speed. The jog only moves the place the grains are taken from. So the pitch stays the same when you move slowly, turn backwards or stop. When you move slowly, the grains are placed at a slowly advancing position; the sound itself is not stretched.

The place a grain is taken from falls between samples, so it is read with interpolation. Normally this is linear (a straight line between the two neighbouring samples). With `Pitch mode` above 0 or a changed key, it is 6-point Lagrange interpolation (a curve through the 6 samples around the position, which keeps more of the highs).

REAPER's own playback (item playback and time stretching) is not used. The sample is loaded into the JSFX's memory and the JSFX plays it itself. From REAPER, ReaScratch uses the tempo and beat information, and envelopes to record and edit what you play.

### Don't the grains sound muddy when they are simply lined up?

They would. Three things keep it clean:

- **Hann window**: each grain fades in and out smoothly, which removes clicks at the edges
- **WSOLA** (`WSOLA search`, ±10 ms by default): before placing the next grain, it is shifted slightly back and forth and starts where its waveform best matches the continuation of the previous grain. This reduces the muddiness of waves cancelling each other where the grains overlap (a flanger-like sound)
- **Jitter** (`Freeze jitter`, 8 ms by default): when the record is held still, the same grain repeats and makes a periodic buzz. The place the grain is taken from is moved slightly at random to break it up. Above `Jitter off above` (0.15x by default) the jitter is gone

### How is this different from key lock (time stretching) in DJ software?

The idea of cutting the sound into small pieces and putting them back together is similar. SoundTouch, one of Mixxx's key lock engines, is described in its official documentation as a WSOLA-like method. The difference is the movement it is made for. Key lock is made to sound clean when playback moves forward at a nearly constant speed. ReaScratch prioritizes keeping the pitch while you go back and forth between stopping, turning backwards and speeding up suddenly. In exchange, at a constant speed more of the grainy character remains than with key lock. The key lock methods of rekordbox, Serato and Traktor are not public, so they were not compared.

### Does a record-like movement, where the pitch follows the speed, need a separate engine?

No. The same grains are used; only the speed at which they are read changes. The `pitch ─ tape` bar under the record (`Pitch mode`) sets how far the pitch follows the speed: 0 = grains with no pitch change, 1 = tape (like a record; silent when held still), and at 0.5 double speed sounds half an octave higher. `Key` (±12 semitones, without changing the tempo) and the PITCH PLAY pads also multiply the speed at which the grains are read.

At first, the in-between values mixed two sounds, the grains and a tape read. They sounded like two copies and cancelled out in places, so it was rebuilt as the single method used now.

### Does it use a time-stretching library such as Rubber Band?

No. Rubber Band, Signalsmith Stretch and Bungee were compared before starting. Rubber Band does not support backward playback (a negative ratio), so it was left out.

### If Rubber Band does not play backwards, how does Mixxx play in reverse?

In Mixxx's source code, Rubber Band only gets the absolute value of the speed. In reverse, Mixxx reads the track from the end and passes the samples in that order, so Rubber Band itself only stretches forward (`enginebufferscalerubberband.cpp`, `readaheadmanager.cpp`, `cachingreader.cpp`). The moment the direction changes is joined with a crossfade. Key lock is off while scratching, so this is not used then.

---

---

← [Troubleshooting](troubleshooting.md)   |   [Contents](../README.md#documentation)   |   [Things that depend on your setup](things-that-depend-on-your-setup.md) →
