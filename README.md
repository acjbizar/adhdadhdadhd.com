# [ADHDADHDADHD](https://adhdadhdadhd.com/)

Animated Internet artwork from 2014.

![Screenshot.](https://netplasticism.com/images/screenshot-1024x768-457.jpg)

## Inquiries

* [Mimesia Gallery](https://mimesia.gallery/artworks/31)

## Implementation

The artwork is self-contained in `www/index.html`, with the original 36 ×5 glyph PNGs and Ogg Vorbis recording. The three colors, four sizes, weighted letter selection, eight-pixel placement grid, and one-in-eight solid squares are unchanged. The drawing surface uses CSS-pixel coordinates on all screens. Marks accumulate at up to 60 per second (one per rendered frame, without catch-up bursts); the first second of the original recording repeats.

The start screen warns about rapid high-contrast animation and repetitive audio. The native button starts playback after all glyphs load; click/tap again or press Escape to stop. Hidden pages pause drawing and audio, and resizing resets the drawing surface without starting another loop. Audio playback is requested directly from the user gesture; if the Ogg recording cannot play, the visual artwork can still run. No external runtime dependencies or analytics remain.
