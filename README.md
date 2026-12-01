<p align="center"><img src="icons/icon-192.d5c01ea6.png" width="96" alt="Maybe Rain? logo: a square grid of coloured pixels in the shape of a rain cloud"></p>

<h1 align="center">Maybe Rain?</h1>

<p align="center">A weather PWA that answers one question at a glance: will it rain, and when?</p>

<p align="center"><img src="screenshots/demo.gif" width="300" alt="Maybe Rain on a phone: a week of hourly blocks for New Orleans with sun, overcast, fog and rain falling in several spells, then switching to the temperature and wind views"></p>

## why

Maybe Rain was inspired by surveying and drone work, where you need to plan your week around the weather and know which hours are clear enough to schedule flights.

## the idea

Maybe Rain shows a full week of hour-by-hour conditions on a single screen, no interaction needed. Open it, glance, done.
More data is avaible on tap or scroll, so you can get details about any hour or city if you want to go deeper.

## principles

1. Glanceable first. The core answer: when it will rain this week
2. One screen. The whole forecast fits one phone viewport.
3. Honest data. Never show fabricated or interpolated data as if it were real.
4. Simple tech. One HTML file, no framework, no build step, no backend, free APIs.
5. Instant. Renders the cached shell immediately while fresh data loads. First paint under a second.
6. No ads, no analytics, no tracking. Served as a static site, once PWA is installed the only internet connection is to Open Meteo API.

## how it looks

Days run across, hours 06:00–21:00 down. The colour changes hour by hour, so you can pick a time for a run or a ride.

| Denver, mid-June | Denver, early January | Wellington, mid-April |
|---|---|---|
| <img src="screenshots/denver-summer.png" width="250" alt="Temp view of a June week in Denver: comfortable pale mornings warming to orange and red afternoons, with UV and heat glyphs at midday"> | <img src="screenshots/denver-winter.png" width="250" alt="Temp view of a January week in Denver: freezing blue mornings with solid icy edges below 0° and dashed frost edges at 0–2°, easing to cool and comfortable afternoons"> | <img src="screenshots/wellington-wind.png" width="250" alt="Wind view of an April week in Wellington: calm grey hours, teal breezes, green fresh wind and gold strong wind, with arrows showing which way it blows"> |
| summer heat | winter frost | calm to strong wind |

Past weeks, drawn from Open-Meteo's archived forecasts.

Swipe up on the city name to peek at other cities; let go where you started to stay.

<img src="screenshots/switcher.gif" width="300" alt="Swiping up on the city name opens the city list. The grid previews Stornoway, Seoul, Denver and Wellington in turn, each row showing its chance of rain, then the finger returns to New Orleans and the list closes">

<details>
<summary>what the colours mean</summary>

- **rain**: the sky. <img src="screenshots/swatches/rain-sun.svg" width="20" height="12" alt=""> gold is sun, <img src="screenshots/swatches/rain-cloud.svg" width="20" height="12" alt=""> grey is cloud, <img src="screenshots/swatches/rain-rain.svg" width="20" height="12" alt=""> navy is rain, <img src="screenshots/swatches/rain-night.svg" width="20" height="12" alt=""> dark is night. Longer marks mean more rain, wider marks a higher chance, dots are snow. A corner glyph is a hazard.
- **temp**: how it feels, in eight fixed bands from bitter (under −8°) to very hot (32°+): <img src="screenshots/swatches/temp-bitter.svg" width="20" height="12" alt="bitter swatch"><img src="screenshots/swatches/temp-freezing.svg" width="20" height="12" alt="freezing swatch"><img src="screenshots/swatches/temp-cold.svg" width="20" height="12" alt="cold swatch"><img src="screenshots/swatches/temp-cool.svg" width="20" height="12" alt="cool swatch"><img src="screenshots/swatches/temp-comfort.svg" width="20" height="12" alt="comfortable swatch"><img src="screenshots/swatches/temp-warm.svg" width="20" height="12" alt="warm swatch"><img src="screenshots/swatches/temp-hot.svg" width="20" height="12" alt="hot swatch"><img src="screenshots/swatches/temp-veryhot.svg" width="20" height="12" alt="very hot swatch">. An icy edge marks frost.
- **wind**: <img src="screenshots/swatches/wind-calm.svg" width="20" height="12" alt=""> grey is calm, <img src="screenshots/swatches/wind-breeze.svg" width="20" height="12" alt=""> teal a breeze, <img src="screenshots/swatches/wind-fresh.svg" width="20" height="12" alt=""> green fresh, <img src="screenshots/swatches/wind-strong.svg" width="20" height="12" alt=""> gold strong, <img src="screenshots/swatches/wind-gale.svg" width="20" height="12" alt=""> red a gale. The arrow points where it blows.

The full key is in the app under ⚙ → How to read this.

</details>

## running it

Static site and PWA. Open `primary/index.html`, or install the PWA from GitHub Pages. Live at [mdomokos.github.io/maybe-rain/](https://mdomokos.github.io/maybe-rain/)
There is a minification step if you want to further reduce file size, that is what is deployed on GitHub Pages. It is available on the `gh-pages` branch.

An e-ink build for colour e-readers lives at [mdomokos.github.io/maybe-rain/eink/](https://mdomokos.github.io/maybe-rain/eink/): the same app with no animation, lifted greys and a brighter, more saturated grid. `npm run build` makes it from `primary/` plus the two files in `eink/`, so it follows every primary change and adds nothing to the main page.

<!-- sizes: generated by npm run build -->
> [!TIP]
> **The whole app is one HTML file: 60.7kb over the wire.**
>
> 185.2kb minified, gzipped to 60.7kb, plus a 2.2kb service worker (0.9kb gzipped).
<!-- /sizes -->

<details>
<summary>debug switches (URL flags for testing on a device)</summary>

Appended to the URL, alone or beside a place link. Nothing is on unless the URL says so, and none of them changes what the app does.

- `?dev` — load past every cache and store nothing, for checking a deploy without shipping a new cache version
- `?perf` — on-device timings for the city switcher and its grid previews
- `?holddebug` — the reading card's hold-gesture tally
- `?nosw` — unregister the service worker, drop its caches, reload clean
- `?debug=perf,hold` turns several on at once; `?debug` turns on all of them

A new switch is a name in `DEBUG_ON` in app.js. `?dev` and `?nosw` live in sw.js and shared/sw-update.js, since they are the worker's rather than the app's.

</details>
