# SlideCheck

Drop a .pptx in your browser and see, slide by slide, whether anyone can actually read it.

## What it does

SlideCheck parses a PowerPoint file entirely in the browser. For every slide it reports the share of body text below a readable-size threshold (adjustable, default 18pt), the smallest and median font sizes, character count, longest paragraph, and counts of images, tables and charts. Each slide gets a traffic-light rating and a concrete fix list. No server, no API key, the file never leaves the browser.

The share-below-threshold metric exists because the minimum font size alone is misleading: source lines and page numbers set the minimum on almost every real deck.

## Status

v0 prototype, single HTML file. Verified against a real 22-slide deck: at an 18pt threshold 21 slides rate red, at 14pt 13 rate green and 4 red, so the threshold slider is the calibration that matters. Font sizes inherited from layouts are not resolved yet, and image-baked charts are inferred from image counts, not detected directly.

## AI disclosure

Built with AI coding assistance (Muse). Project concept and problem statement are the author's, from a school research deck whose body text, footnotes and image-baked charts were only discovered to be unreadable after the fact.
