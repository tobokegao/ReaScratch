# ReaScratch — Pitch-locked audio and video scratching in plain REAPER

<!-- Generated from the manual's source, which is not in this repository (tools/make_docs.py). A change made here is lost at the next build: please report it as an issue -->

Turn the jog wheel of a DJ controller (or a rotary encoder or plain knob) to **scratch the audio without changing its pitch**, while **REAPER's video window shows the frame that matches the play position**.

Runs on its own in REAPER 7.x on Windows or macOS (on macOS, only an early version of ReaScratch has been tested). The basic features need no extensions and no separate FFmpeg install (for what certain features such as the LOAD button require, see [“What you need”](docs/setup.md#what-you-need) under [“Setup”](docs/setup.md)).

**How it is made, and support**: ReaScratch is made by tobokegao. The code and the manual are written with the help of Claude (Anthropic). The hardware and systems it has been tested on are listed under [“Tested environment”](docs/tested-environment.md). Please report problems on GitHub Issues (https://github.com/tobokegao/ReaScratch/issues). What setup changes in REAPER, and how to undo it, is under [“What ReaScratch changes, and how to remove it”](docs/setup.md#what-reascratch-changes-and-how-to-remove-it).

**Try it in your browser first:** https://tobokegao.github.io/reascratch/play/  
**Install with ReaPack:** Extensions > ReaPack > Import repositories, then add `https://github.com/tobokegao/ReaScratch/raw/main/index.xml`  
**Download the kit:** https://github.com/tobokegao/ReaScratch/releases/latest

The full manual is also in the kit as a PDF (`ReaScratch_manual_en.pdf`). `README_ja.md` and `ReaScratch_manual.pdf` are the Japanese versions.

## Documentation

- [Features](docs/features.md)
- [Files in the kit](docs/files-in-the-kit.md)
- [Setup](docs/setup.md)
- [Basic use](docs/basic-use.md)
- [Pad modes, loops, filter and effects](docs/pad-modes-loops-filter-and-effects.md)
- [JSFX (ReaScratch) parameter reference](docs/jsfx-reascratch-parameter-reference.md)
- [Controller setup and MIDI mapping](docs/controller-setup-and-midi-mapping.md)
- [Two decks with layered video (deck B)](docs/two-decks-with-layered-video-deck-b.md)
- [Projector output](docs/projector-output.md)
- [Listening to a deck on headphones (Cue)](docs/listening-to-a-deck-on-headphones-cue.md)
- [Listening to a metronome while you play](docs/listening-to-a-metronome-while-you-play.md)
- [Scratching from envelopes (patterns)](docs/scratching-from-envelopes-patterns.md)
- [Heavy video (all-intra conversion)](docs/heavy-video-all-intra-conversion.md)
- [Testing on a low-spec PC (load test)](docs/testing-on-a-low-spec-pc-load-test.md)
- [Troubleshooting](docs/troubleshooting.md)
- [FAQ (how it works and other software)](docs/faq-how-it-works-and-other-software.md)
- [Things that depend on your setup](docs/things-that-depend-on-your-setup.md)
- [Tested environment](docs/tested-environment.md)
- [License & credits](docs/license-credits.md)
- [Version history](docs/version-history.md)

## License

GPL-3.0-or-later. See `LICENSE` and `CREDITS.md`.
