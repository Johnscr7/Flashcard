# News Studio

In-browser tool that builds branded news post and reel images. Made for the @whyynepal Instagram account: type the headline, drop in a photo, pick an accent, export a finished image.

## What it does

- Post mode (450x800) and reel mode (405x720)
- Photo upload with crop (Cropper.js)
- Accent colors and animation styles
- Live clock and date on the card
- English and Nepali text (Noto Sans Devanagari)
- Export the post as PNG (html2canvas, 3x scale) or the reel as video

## Run it

Open index.html in a browser. No build step, no server. The page loads html2canvas, Cropper.js and Google Fonts from CDNs, so it needs internet.

## Files

- index.html — layout and styles
- script.js — modes, clock, crop, export
- style.css — theme
