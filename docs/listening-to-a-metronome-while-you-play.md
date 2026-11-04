[ReaScratch](../README.md) › Listening to a metronome while you play

<!-- Generated from the manual's source, which is not in this repository (tools/make_docs.py). A change made here is lost at the next build: please report it as an issue -->

## Listening to a metronome while you play

ReaScratch can play a click in the headphones on a deck's beats. The beats are the deck's own (its BPM and beat grid, or its beat map for a song whose tempo changes), and the first beat of each bar (the thicker line on the waveform) is higher. REAPER's own metronome only sounds while REAPER plays or records; the ReaScratch decks play with REAPER stopped, so you do not hear REAPER's metronome.

- **On/off**: the `N` key, a click on the window in the record's corner, or a MIDI button entered as `METRONOME button` in the `Metronome` group of the setup screen's `More` tab (its channel and note). Most controllers get one from their preset ("Metronome and preview buttons by controller"). With two controllers, the second APC40's `METRONOME` button switches it ([“Two controllers at once”](controller-setup-and-midi-mapping.md#two-controllers-at-once-eg-reloop-buddy--apc40-mkii)). While it is on, the rim of the window in the record's corner glows in the lamp colour, brighter for a moment each time a click sounds on this deck's beats.
- **The sample needs a BPM.** A sample without one gets no clicks (tap `T`, or enter it in setup).
- The settings are in the `Metronome` group of the setup screen's `More` tab. Deck A's settings work for both decks (changing them on deck B's screen changes deck A's).

| Setting | Choices | Default |
|---|---|---|
| `Metronome` | On/off | Off |
| `Metronome follows` | `Playing deck` = the beats of the deck that plays (both playing: the one that started first; both stopped: the one that played last) / `SYNC base deck` = the deck the other deck follows with SYNC (without SYNC, as `Playing deck`) / `Each deck` = each deck on its own (its own on/off, its own beats) | Playing deck |
| `Metronome out` | `Headphones` = the headphones only / `Headphones and main` = the headphones and the main output | Headphones |
| `Stopped / in hand` | `Keeps time` = it keeps clicking at the deck's BPM while the deck is stopped, touched or searched / `Silent` = no clicks then | Keeps time |
| `Metronome volume` | −30 to 0 dB | −12 dB |

- While the deck plays, the clicks fall exactly on the beats of the read position. Jumping onto a beat with a hot cue or a loop clicks too. With `Keeps time`, after you stop or touch the deck it keeps clicking at the deck's BPM; when it plays again, the clicks follow the beats of the read position again.
- In the headphones, the click sounds at the same volume wherever the `Cue mix` of the `Cue` track is set, and `Headphones and main` does not change its level there.
- Without headphones (no `Cue` track), set `Metronome out` to `Headphones and main` to hear it in the main output. A click in the main output is also in the "Rec Mix" track (the finished sound) of a performance capture, but not in the "Rec A" and "Rec B" tracks of the decks.
- In a project set up before 0.7, the video sync script adds the sends from each deck's channels 7/8 to the `Cue` track when it runs (no need to run setup again).

### Metronome and preview buttons by controller

Choosing a preset also sets the metronome on/off button and the preview button. For the metronome, a beat button (SYNC, TAP and so on) pressed with `SHIFT` came first; where none was free, an unused button. For the preview: on controllers with pad mode buttons and `LOAD`, `LOAD` pressed while holding the mode button; on the others, an unused button. Where it says none, or to use another button, enter it on the setup screen's `More` tab (the metronome in the `Metronome` group, the preview in the `Browser` group). In brackets: the channel and note as setup shows them. On controllers marked ⚠︎ (not tried on hardware) the numbers come from their documents. A button pressed with `SHIFT` may not light on some controllers.

| Unit | METRONOME button (deck 1 / deck 2) | Preview (deck 1 / deck 2) |
|---|---|---|
| APC40 mkI | REC ARM 3 (ch3 48) / REC ARM 7 (ch7 48) | REC ARM 2 (ch2 48) / REC ARM 6 (ch6 48) |
| APC40 mkII | REC ARM 3 (ch3 48) / REC ARM 7 (ch7 48) | REC ARM 2 (ch2 48) / REC ARM 6 (ch6 48) |
| Behringer CMD Micro | BEATLOOP 8 (ch1 19 / ch1 36) | previous playlist (ch1 48) / next playlist (ch1 49) |
| Denon SC5000/SC6000 | MASTER DECK (ch1 21 / ch1 21) | none |
| Denon Prime 4 | GRID EDIT (ch5 27 / ch6 27) | mode button + LOAD |
| Gemini FirstMix | SCRATCH (ch1 72 / ch1 53) | PREVIEW (ch1 13) / push of BROWSE (ch1 79) |
| Hercules DJ Control MP3 e2 | MASTER TEMPO (ch1 19 / ch1 39) | FOLDER (ch1 44) / FILES (ch1 43) |
| Hercules DJControl Compact | pad 4 in FX mode (ch1 12) / FX pad 4 (ch1 60) | none |
| Hercules DJControl Starlight | SHIFT + SYNC (ch5 5 / ch6 5) | none |
| Hercules DJControl MIX | SHIFT + SYNC (ch5 5 / ch6 5) | none |
| Hercules DJ Control Instinct | FX 4 (ch1 4 / ch1 30) | browser: previous playlist (ch1 57) / browser: next playlist (ch1 56) |
| Hercules DJ Control AIR | beat grid adjust (ch1 2 / ch1 24) | FOLDERS (ch1 54) / FILES (ch1 53) |
| Hercules DJ Console Mk4 | K4 (ch1 4 / ch1 24) | FOLDER (ch1 44) / FILES (ch1 43) |
| Hercules DJ Console 4-Mx | Pitch scale  +  (ch1 19 / ch1 51) | Nav FOLDER (ch1 63) / Nav FILES (ch1 62) |
| Hercules DJ 4Set | MOD  +  (ch1 19 / ch1 51) | FOLDERS (ch1 63) / FILES (ch1 62) |
| Hercules DJControl Jogvision | SHIFT + SYNC (ch1 53 / ch2 53) | EJECT A (ch1 83) / EJECT B (ch2 83) |
| Hercules Inpulse 200/300 (MK2) | SHIFT + SYNC (ch5 5 / ch6 5) | mode button + LOAD |
| Hercules Inpulse 500 | SHIFT + SYNC (ch5 5 / ch6 5) | mode button + LOAD |
| ION Discover DJ | SCRATCH (ch1 72) / SCRATCH (both decks) (ch1 72) | LIBRARY (ch1 79) / none |
| ION Discover DJ Pro | KEYLOCK (ch1 81 / ch1 82) | SCRATCH (ch1 72 / ch1 80) |
| Korg KAOSS DJ | TAP (ch7 11) / TAP (both decks) (ch7 11) | SCRATCH MODE (ch8 22 / ch9 22) |
| HID bridge (NI S2/S3/S4) | none | none |
| Numark Party Mix | SCRATCH (ch1 7 / ch2 7) | mode button + LOAD |
| Numark Party Mix II/Live | none | mode button + LOAD |
| Numark DJ2GO2 | none | none |
| Numark DJ2GO2 Touch | none | none |
| Numark Mixtrack | KEYLOCK (ch1 81 / ch1 82) | SCRATCH (ch1 72 / ch1 80) |
| Numark Mixtrack Pro | KEYLOCK (ch1 81 / ch1 82) | SCRATCH (ch1 72 / ch1 80) |
| Numark Mixtrack 2 | TAP (ch1 92 / ch1 96) | SCRATCH (ch1 72 / ch1 80) |
| Numark Mixtrack (Pro) 3 | TAP (ch2 10 / ch3 10) | PFL (ch1 14 / ch1 15) |
| Numark Mixtrack Platinum | TAP (ch9 4 / ch10 4) | mode button + LOAD |
| Numark Mixtrack Pro/Platinum FX | TAP (ch9 9 / ch10 9) | mode button + LOAD |
| DDJ-FLX2 | SHIFT + CUE (ch1 72 / ch2 72) | none |
| DDJ-FLX4 | SHIFT + IN (ch1 76 / ch2 76) | mode button + LOAD |
| DDJ-FLX6 | SHIFT + MASTER (ch1 96 / ch2 96) | mode button + LOAD |
| DDJ-FLX10 | SHIFT + TEMPO RESET (ch1 96 / ch2 96) | mode button + LOAD |
| DDJ-REV1 | SHIFT + SYNC (ch1 92 / ch2 92) | mode button + LOAD |
| DDJ-REV5 | SHIFT + SYNC (ch1 26 / ch2 26) | mode button + LOAD |
| DDJ-200 | SHIFT + CUE (ch1 72 / ch2 72) | none |
| DDJ-RB | SHIFT + SYNC (ch1 92 / ch2 92) | none |
| DDJ-400 | SHIFT + LOOP IN (ch1 76 / ch2 76) | mode button + LOAD |
| DDJ-800 | SHIFT + BEAT SYNC (ch1 92 / ch2 92) | mode button + LOAD |
| DDJ-1000 | SHIFT + MASTER TEMPO (ch1 96 / ch2 96) | mode button + LOAD |
| DDJ-SB | SHIFT + SYNC (ch1 92 / ch2 92) | none |
| DDJ-SB2 | SHIFT + SYNC (ch1 92 / ch2 92) | none |
| DDJ-SB3 / SX | SHIFT + SYNC (ch1 92 / ch2 92) | mode button + LOAD |
| DDJ-SX3 | SHIFT + SYNC (ch1 92 / ch2 92) | mode button + LOAD |
| CDJ-2000NXS2 | MASTER (ch1 30 / ch2 30) | none |
| CDJ-3000/3000X | MASTER (ch1 21 / ch2 21) | none |
| XDJ-RX3 / XZ | MASTER (ch1 30 / ch2 30) | mode button + LOAD |
| Reloop Buddy | SHIFT + MODE (ch13 17 / ch14 17) | mode button + LOAD |
| Reloop Ready | SHIFT + KEY LOCK (ch1 41 / ch2 41) | mode button + LOAD |
| Reloop Mixage | SHIFT + push of the loop length knob (ch1 95 / ch1 97) | SHIFT + LOAD (ch1 76 / ch1 90) |
| Reloop Mixon 4 | SHIFT + SYNC (ch5 78 / ch6 78) | mode button + LOAD |
| Reloop Mixon 8 Pro | SHIFT + SYNC (guessed) (ch1 3 / ch2 3) | mode button + LOAD |
| Reloop Touch | SHIFT + SYNC (ch2 97 / ch3 97) | SHIFT + LOAD (ch2 121 / ch3 121) |
| Reloop Beatpad | SHIFT + SYNC (ch1 29 / ch2 29) | mode button + LOAD |
| Reloop Beatpad 2 | SHIFT + SYNC (ch1 29 / ch2 29) | mode button + LOAD |
| Reloop Beatmix 2/4 | SHIFT + SYNC (ch2 97 / ch3 97) | none |
| Reloop Terminal Mix 2/4 | SHIFT + TAP (ch1 76 / ch2 76) | SHIFT + LOAD (ch1 120 / ch2 120) |
| Reloop Terminal Mix 8 | SHIFT + SYNC (ch1 66 / ch2 66) | mode button + LOAD |

---

---

← [Listening to a deck on headphones (Cue)](listening-to-a-deck-on-headphones-cue.md)   |   [Contents](../README.md#documentation)   |   [Scratching from envelopes (patterns)](scratching-from-envelopes-patterns.md) →
