# Palmview open viewport data

How much room real phone and tablet browsers give a web page, in CSS pixels: the page width, the height with the browser bars showing, and the height after they shrink on scroll.

Every mobile simulator gets real phones slightly wrong, including ours. So we measure real ones, and label every number with where it came from. Browse it at **[palmview.app/viewports](https://palmview.app/viewports)**.

## Files

| File | What's in it |
|---|---|
| [`data/viewports.json`](data/viewports.json) | Every device, with each browser's page sizes upright and sideways, and the source of each number |
| [`data/viewports.csv`](data/viewports.csv) | The same data, one row per device, browser and orientation |

Fetch the latest straight from GitHub:

```js
const data = await (await fetch('https://raw.githubusercontent.com/Palmview-app/palmview-viewports/main/data/viewports.json')).json();
```

## What the numbers mean

| Field | Meaning |
|---|---|
| `screen.width`, `screen.height` | Full screen in CSS pixels, upright (`screen.width`, `screen.height`) |
| `screen.confirmed` | `true` when two or more independent sources agree on the screen size |
| `width` | Page width (`window.innerWidth`) |
| `height` | Page height with the browser bars showing, before scrolling (`100svh`) |
| `heightScrolled` | Page height once the bars shrink or hide on scroll (`100lvh`). Same as `height` if the bars never shrink |
| `source` | Where the number came from, see below |
| `contributors` | Community results received for this combination |

Sizes are at the phone's default text size and display zoom.

## Where each number comes from

- **measured**: this exact device, browser and orientation was measured on real hardware, by Palmview or by two or more contributors whose results agree.
- **published**: from an official source, such as WebKit's own figures for iPhone Duo. The `note` field names the source.
- **modelled**: the browser's bars were measured on a similar phone and applied to this screen size. Usually right, but not yet checked on this phone.

## Help measure

Open **[palmview.app/measure](https://palmview.app/measure)** on your phone. It takes about a minute: you scroll, tap a box and turn the phone, and the page does the measuring. Once two results for the same phone and browser agree, its numbers become **measured**.

Only combined figures per device are published. Individual results and the device name you type stay private. No names, emails, locations or IP addresses are collected. [Privacy](https://palmview.app/privacy#measure)

Spotted a number that's wrong on your phone? [Open an issue](../../issues) with your phone, browser and what you see.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it for anything, including commercial tools, as long as you credit **"Palmview viewport data"** with a link to [palmview.app/viewports](https://palmview.app/viewports).

Made by [Palmview](https://palmview.app), a Chrome extension that previews websites inside real phone browsers.
