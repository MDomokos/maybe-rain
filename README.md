# Maybe Rain?
![maybe rain? logo a squre grid of colored pixels in the shape of a rain cloud](https://github.com/MDomokos/maybe-rain/blob/main/icons/icon-192.d5c01ea6.png "Maybe Rain? Logo")

A weather PWA that answers one question at a glance: will it rain, and when?

<img src="screenshots/demo.gif" width="300" alt="Maybe Rain on a phone: a week of hourly blocks for New Orleans with sun, overcast, fog and rain falling in several spells, then switching to the temperature and wind views">

## the idea

Maybe Rain shows a full week of hour-by-hour conditions on a single screen, no interaction needed. Open it, glance, done.
More data is avaible on tap or scroll, so you can get details about any hour or city if you want to go deeper.

![One week in New Orleans in the three views. Rain: gold sunny hours, grey overcast, a misty morning, several rain spells and a storm. Temp: cold blue mornings warming to orange afternoons. Wind: teal to green by speed, with an arrow for direction](screenshots/views.png)

Days run across, hours 06:00–21:00 down. Swipe or tap the words under the grid to switch between **rain**, **temp** and **wind**.

The colour steps through each day, so you can see which hours suit a run or a ride.

| Denver, mid-June | Denver, early January | Wellington, mid-April |
|---|---|---|
| <img src="screenshots/denver-summer.png" alt="Temp view of a June week in Denver: comfortable pale mornings warming to orange and red afternoons, with UV and heat glyphs at midday"> | <img src="screenshots/denver-winter.png" alt="Temp view of a January week in Denver: freezing blue mornings with solid icy edges below 0° and dashed frost edges at 0–2°, easing to cool and comfortable afternoons"> | <img src="screenshots/wellington-wind.png" alt="Wind view of an April week in Wellington: calm grey hours, teal breezes, green fresh wind and gold strong wind, with arrows showing which way it blows"> |
| cool mornings, hot afternoons | frost and freezing hours outlined | calm to strong wind in one week |

The seasonal shots are past weeks, drawn by the app from Open-Meteo's archived forecasts.

Swipe up on the city name to switch cities. The grid previews each city as your finger passes over it, and letting go where you started changes nothing.

<img src="screenshots/switcher.gif" width="300" alt="Swiping up on the city name opens the city list. The grid previews Stornoway, Seoul, Denver and Wellington in turn, each row showing its chance of rain, then the finger returns to New Orleans and the list closes">

<details>
<summary>what the colours mean</summary>

The same key is in the app: on first launch tap **what the colours mean** under the grid, and after that it is **How to read this** under ⚙ in the city list.

**rain**: the colour is the sky. Grey is set by how much sunlight gets through the cloud, gold by the sunshine, navy by the rain, and a warm dark after sunset. Marks on a block show what is falling:
- **length** is how much: short grains under 0.3 mm, broken dashes up to 1 mm, solid streaks above that
- **width** is how likely: marks reach further across the block as the chance goes up
- **kind** is what falls: blue streaks are rain, white dots are snow, white stubs are hail
- **lean** is which way the wind carries it
- a corner glyph is a hazard: storm, fog, freezing rain, or over 20 mm

**temp**: how it feels outside, wind chill and humidity included, in eight fixed bands that mean the same in every city and season: bitter (under −8°), freezing, cold, cool, comfort (13–22°), warm, hot, very hot (32°+). An icy edge marks hours below 0°, a dashed one 0–2° where frost is possible, and a glyph warns of frostbite (−20° or below) or heat stress (38° or above).

**wind**: the colour is the speed: grey is calm, teal a breeze, green fresh, gold strong, red a gale (75 km/h). The arrow points the way the wind blows, not where it comes from.

</details>

## principles

1. Glanceable first. The core answer: when it will rain this week
2. One screen. The whole forecast fits one phone viewport.
3. Honest data. Never show fabricated or interpolated data as if it were real.
4. Simple tech. One HTML file, no framework, no build step, no backend, free APIs.
5. Instant. Renders the cached shell immediately while fresh data loads. First paint under a second.
6. No ads, no analytics, no tracking. Served as a static site, once PWA is installed the only internet connection is to Open Meteo API.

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
