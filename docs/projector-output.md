[ReaScratch](../README.md) › Projector output

<!-- Generated from the manual's source, which is not in this repository (tools/make_docs.py). A change made here is lost at the next build: please report it as an issue -->

## Projector output

1. Set Windows' display to "Extend" and set the projector's resolution to match the projector (for example 1280×800). With "Duplicate", the whole REAPER screen is shown.
2. Move REAPER's video window to the projector screen and make it fullscreen with the action `Video: fullscreen` (search for "fullscreen" in the action list).
3. A 16:9 video on a 16:10 projector gets black bars above and below (the aspect ratio is preserved).

- If the projector drops out and comes back, the video window returns to the projector still fullscreen and keeps running. While it is disconnected, the video window is not visible.
- If the video window still stays frozen (this has happened after a monitor was switched off, for example), run `reascratch_video_reopen.lua`. Assign it to a key so you are not caught out during a show.
- If you close and reopen the video window, REAPER treats it as "not fullscreen" even though it still is. Pressing `Video: fullscreen` then leaves fullscreen, so press it once more.
- Some computer and projector combinations keep connecting and disconnecting. In that case, put a switcher (such as an ATEM Mini) or an HDMI EDID emulator (a small device that makes the computer believe a screen is always connected) in between.

---

---

← [Two decks with layered video (deck B)](two-decks-with-layered-video-deck-b.md)   |   [Contents](../README.md#documentation)   |   [Listening to a deck on headphones (Cue)](listening-to-a-deck-on-headphones-cue.md) →
