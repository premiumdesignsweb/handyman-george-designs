# Handyman George — website designs

Three design concepts for Handyman George (Slough, Windsor & Maidenhead), sharing the same content:

- `index.html` (was `warm/`) — **A. Friendly** (chosen): cream and orange, rounded, approachable
- `bold/` — **B. Bold**: dark, big type, phone number as the headline
- `editorial/` — **C. Word of mouth**: magazine-style, a customer review as the headline

`index.html` is the live home page (design A). `designs/` is the picker page comparing all three; `warm/` redirects home. Shared content (reviews, services, prices, areas) lives in `assets/content.js`.

Photos are currently loaded from handymangeorge.uk.

## Adding photos

The home page has a "My work" gallery. To add a photo, put the file in `assets/photos/` and add a line to the `gallery` list in `assets/content.js`:

```js
{ src: "assets/photos/new-kitchen.jpg", caption: "Kitchen cupboards rehung", tag: "Carpentry" },
```

Add `wide: true` for landscape photos. Photos at least 1200px wide look best.
