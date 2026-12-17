# Postcard at Dusk

**Tier:** 2-Intermediate

Make a postcard that opens at sunset. A sender draws a mountain ridge and writes a note. A reader moves the sun down the sky to reveal the note, then back up to hide it. The shape of the ridge determines when the sun sets.

Build both views on one device. An SVG polyline and a circle are enough for the landscape. Store points as fractions of the drawing area so the scene also works on a narrow screen. No external images, accounts or API keys are required.

## User Stories

-   [ ] User can draw a ridge from left to right with a mouse or a finger and start over if needed.
-   [ ] User can enter a plain-text note of up to 200 characters and preview the card with the note hidden.
-   [ ] User can drag the sun straight down at the horizontal midpoint of the card or use the arrow keys on a labeled slider.
-   [ ] User can read the note as soon as the top edge of the sun drops below the ridge at that midpoint. Moving the sun back above that point hides the note again.
-   [ ] User can tell when the note is revealed using a screen reader and can choose a button to read it without dragging.
-   [ ] User can resize the card without changing the relative positions of the sun and ridge or losing the note.
-   [ ] User can return to the editor and revise the ridge or note without losing the other.

## Bonus features

-   [ ] User can change the color of the sky as the sun moves and disable animations.
-   [ ] User can copy a shareable URL containing a compact version of the ridge and note in its fragment. Warn the sender that anyone with the link can read the note.
-   [ ] User can open a shared card in a fresh tab with the sun back at the top and the note hidden.

## Useful links and resources

-   [Using Pointer Events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events/Using_Pointer_Events)
-   [SVG polyline](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/polyline)

## Example projects

-   [Postcards from Afar by tingfeng347 on DSH Explore](https://dshapp.ai/w/5eed1215-ffb2-5780-aa3e-4e42aae60a21?lang=en) lets you draw a ridge and flip the card to write a message. Try replacing the flip with the sunset interaction described above.
