---
name: photo-cutout
description: Cuts out an object photographed against a starry or dark sky, in the browser and without any AI service, and turns it into a floating or holographic object. Use when the user wants real photos (spaceships, products on black, planets) placed on a custom scene instead of a rectangular picture.
license: MIT
---

# Photo cut-out in the browser

`references/ship-cutout.js` gives `cutShip(image, width)` and returns `{c, box, ok}`: a canvas with soft alpha, the object's bounding box from 0 to 1, and whether something was found. It takes 40 to 90 ms per photo.

## Steps

1. Load the photo with `crossOrigin='anonymous'` set before `src`. The host must send `Access-Control-Allow-Origin`; otherwise reading pixels throws. Check that first.
2. Call `cutShip(img, 1920)` for a hero view, 1280 for a side-by-side.
3. Use `box` to centre the object, or crop to it and set its width from real measurements to compare objects at true scale.
4. For a hologram layer: draw with `grayscale contrast brightness`, multiply by one colour, restore the alpha with `destination-in`, remove thin rows with `destination-out`.
5. Cache results and keep about a dozen canvases at most.

## Limits

- Made for dark backgrounds with small stars. It fails on busy or bright scenes: show the plain photo there.
- Very dark, flat parts at the edge can be trimmed; bright nebula next to the object can leave specks. Look at a contact sheet of every image before shipping.
- Always handle failure: next view, then the uncut photo, then a clear message.
- Keep the photo credit and check that the licence allows the use. Load photos from their host instead of bundling them when redistribution isn't allowed.
