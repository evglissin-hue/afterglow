# Afterglow: sunset forecast and neighborhood spots for London

*Working name · Spec v0.9 · 14 Dec 2026 · M1 and M2 built; installable; redesigned; score formula 3*

> **v0.9:** the second rated evening. On 14 Dec the app said 24 ("Blocked"); the owner, in a park in north-east London, saw broken cloud over the whole sky lit pink and orange and put it at "at least 60". Both rated evenings had a forecast cloud bank toward the sun and both beat the score by 25 to 40 points, so formula 3 (§5.4) counts broken low cloud as canvas and softens the light-path penalty (.85 → .70, glow .25 → .15), and low cloud overhead starts to cost from 50% cover, not 40%. On the rated evenings the mean error falls from 33 to 21 points (16 Nov: 30 → 41, target 55; 14 Dec: 24 → 38, target 65). A deliberate halfway step: two evenings are too few to close the gap. A rated evening can now carry the number the owner gave (`target`), which beats the middle of its rating's band (§5.7).
>
> **v0.8:** the first rated evening changed the score. The owner watched a sunset the app called 11 ("Blocked") and gave it 3 of 5: open sky above, a cloud bank far toward the sun. The score now counts the clear-sky glow apart from lit cloud, so a far bank only dents it (§5.4, formula 2: that evening scores 30). Logs keep what the forecast was scored from, ratings have one-line meanings, My sunsets exports the logs for tuning, and the server keeps each evening's forecast before and after sunset (§5.7). New: a sunset photo screen with four looks, saved at full size (§4, 5a).
>
> **v0.7:** a visual redesign and a batch of extras, picked by the owner from a numbered list: a live sky, a glowing score, a sunset timeline, a cloud picture, serif titles; a "your view tonight" postcard per spot; a map with the top 3 numbered, a sunset beam, filters and place search; favorites; street henge nights; live mode during the sunset; a share picture; a five-evening outlook; a compass with a camera view; logging sunsets with photos on the phone, with "how the forecast did" (§4). Sunset alerts are built and wait for the Supabase setup (§10 M4). Uploading logs and photos waits for accounts (M3).
>
> **v0.6:** the app installs to the home screen (manifest, icons, service worker), opens without a signal showing the last forecast, and is ready to show push alerts once a backend sends them. Map pins answer a tap anywhere within a fingertip's reach.
>
> **v0.5:** M2 is built: about 15,400 spots found across London, a map, "Best near you" and spot pages. The pipeline as built is described in §6.2.
>
> **v0.4:** an Android app is the long-term target, iPhone maybe later (§7.1).
>
> **v0.3:** M1 is built. Forecast details are updated from real data: the three weather models, a longer clear-sky color window, and a rule so a poor score never promises colors. The forecast now runs in the visitor's browser (§5.8).
>
> **v0.2:** the focus moved to neighborhood spots within a short walk, found automatically all over London, each with a computed view toward the sunset (§6).

## 1. What it is

A mobile-first web app that answers one question: **"Is tonight's sunset worth stepping out for, and where's the best place to watch it within a short walk?"**

It combines three things that other apps keep separate:

1. **Forecast:** a 0–100 score, the likely look ("pastel pink", "fiery orange") and the best time to watch.
2. **Neighborhood spots:** the top of the local park, a canal bridge, a playing field with open sky to the west. They're found automatically across London and ranked by how much of tonight's sunset you can see from each, and how far you have to walk.
3. **Community log:** public spots and photos, built so a social layer can be added later.

The model is SunSeekr, which uses building data to work out which terraces are in sun right now. This app uses the same kind of data to work out where you can see the sunset.

## 2. Decisions so far

| Topic | Decision |
|---|---|
| Builder | Claude, in this session |
| Platform | Web first: mobile-first, installable to the home screen (PWA). Android app later; iPhone maybe, if it takes off |
| Purpose | Hobby: free tiers only, no monetization |
| Area | London for spots; the forecast works for any location |
| Spots | Neighborhood spots within a short walk (default 15 min), not destination viewpoints |
| Social in v1 | Public spots and photos; no feed, follows, likes or comments |
| Forecast range | The next sunset in full (rolls over to tomorrow after dusk), plus a five-evening outlook (score, label, look) |
| Alerts | Yes, on the day |
| Sunrise | No |

## 3. User stories

**US1: Find a spot within a short walk**
- Spots within my walking radius (5, 10, 15 or 30 min; default 15), measured from where I am or from a saved home location.
- Ranked for tonight: how open the view is toward tonight's sunset first, then walking time.
- Each spot shows walking time, a "leave by" time, tonight's view (e.g. "open horizon" or "sun hides behind trees at 16:21"), access (e.g. "park closes at dusk") and photos if there are any.
- Walking time is estimated from straight-line distance (× 1.3 for the street network, at 5 km/h), so no routing service is needed. "Leave by" gets you there 10 minutes before sunset.

**US2: Know if tonight will be pretty**
- Score and label: Poor / Fair / Good / Great / Epic.
- The likely look, and a confidence level (high / medium / low).
- Times: golden hour starts, sunset, **best color window** (usually 5–20 min after sunset, when most people have left), last light.
- A short "why", e.g. "High cloud to catch the light · clear gap toward the sun · clean air".

**US3: See how the season changes things**
- Every spot has a view profile: how high buildings, trees and hills rise in each direction between west-southwest and northwest.
- The spot page marks where the sun sets on that profile tonight and across the year, e.g. "Open horizon Oct–Feb. In June the sun drops behind the flats about 25 min before sunset."
- Map: a line from the selected spot pointing at tonight's sunset.
- Photos of a spot can be filtered to "around this time of year" (±6 weeks).
- This is a hint, never a filter that hides spots.

**US4: Add a spot** (signed in)
- For local finds: the bench at the top of the park, a street end that faces the sunset, a footbridge.
- Drop a pin or use my location; add a name, short description, tags and access info.
- Optional: point the phone at the edges of the open view (compass), or drag a wedge on a compass rose. The weekly spot pipeline (§6.2) also computes its view profile.
- Size: exact spot, or a small area (~200 m) such as a field or a stretch of canal.
- Warn if a spot already exists within 50 m.

**US5: Log a sunset with photos** (signed in)
- Spot (suggested from GPS or the photo's location), rating 1–5, color tags, "was the view open?" (yes / partly / blocked), optional note, up to 5 photos.
- Photo time and location are read on the device to prefill the form. Location data is removed before upload.
- The forecast at that moment is saved with the log, so we can measure forecast accuracy later. The view answer checks the computed profile, and the first log turns an auto-found spot into a confirmed one.

**US6: Get an alert**
- Opt in, then choose a minimum score (Good / Great / Epic, default Great) and how early (1, 2 or 3 h before sunset, default 2 h).
- At most one alert a day, decided once at that time. Example: "Great sunset likely tonight (74): fiery orange. Best near you: Hilly Fields, 8 min walk, open horizon. Leave by 16:12."
- Optional, both on by default: an **upgrade** alert if the forecast clears the bar later that day (before sunset − 30 min, only after a "no"), and **"it's happening"** about 10 minutes before sunset if an alert went out or the score still clears the bar.
- The named spot is the best within my walk, preferring a favorite whose view is open or a low skyline. Alerts expire at sunset ("it's happening": after the best color), so a phone that was offline never gets a stale one.
- On iPhone, web push only works after "Add to Home Screen" (iOS 16.4+). The app explains this.

**US7: Keep it clean**
- Signed-in users can report a spot, log or photo. Three reports hide it until an admin reviews it.
- Admin page to restore or delete. Users can delete their own content and their account.

## 4. Screens

1. **Tonight** (home), on a sky tinted by tonight's likely look and the time of day (daytime, the run-up to sunset, the afterglow, night with stars): a glowing score ring, the look in serif type, confidence; "go live" (from 30 min before sunset) and "share tonight"; a timeline of the sun's height from golden hour to last light with the best color window; then **Best near you**: the top 3 spots within my walking radius, numbered as on the map, each with walking time, "leave by" and tonight's view, plus my favorites; **street henge nights** within a 30-min walk in the next month; the sunset direction, "why", and the cloud along the sunset line drawn as a side view (numbers one tap away).
2. **Map**: my walking radius as a circle, spot pins colored by tonight's view (open / partly / blocked), the top 3 numbered, favorites ringed, and a beam toward tonight's sunset from the selected spot (or me), with the sunset time at its end. A tap picks the nearest pin within about 28 px (a fingertip; 14 px for a mouse), rings it and opens a card with a small postcard of the view, a favorite star, Details and Directions; a tap on open map closes the card. Filter chips (sunset in view, open after dusk, kinds of spot) are remembered on the device. Place search (also on Tonight) plans for somewhere else.
3. **Spot**: a "your view tonight" postcard: the spot's real skyline toward the sunset from its view profile (heights exaggerated, and labeled so) against tonight's colors, with the sun where it slips behind the skyline or sets; a favorite star; tonight's view, access; the next henge nights for streets; the months with an open view; the true-to-scale angle chart in a fold-out; Directions (Google Maps or Citymapper). Later: photos (this time of year / all), logs, Log a sunset, Report.
3a. **Live** (`/live`): from 30 min before sunset to last light, a countdown through sunset, the best color window and last light, what to watch for tonight's look, a 1–5 rating, and share. Keeps the screen awake. Ratings stay on the phone until accounts exist.
3b. **Compass** (`/compass`): a dial that turns with the phone, with tonight's sunset, the sun now and its path; "Turn right 35°" until you face the sunset (±5°, with a glow and a vibration tick). A camera view puts the sunset point, the horizon and this evening's sun path over the rear camera. Without a compass: which way to face, relative to the sun. Phone compasses can be 10–20° off in a city, which the page says. The math (heading from the full phone rotation, smoothing, field of view after cropping) is in `lib/compass`.
4. **Add spot** (signed in)
5. **Log a sunset** (`/log`, on the phone until accounts exist): a 1–5 rating with its one-line meaning (1 nothing to see · 2 a little color · 3 nice, worth a look · 4 stopped to watch · 5 one to remember), colors, the spot and whether the view was open, a note, up to 5 photos. The forecast for that evening is saved with it, including what it was scored from, also when logging after dark (§5.7).
5a. **Sunset photo** (`/photo`, offered on Tonight and in live mode around sunset): "Take a photo" opens the phone's own camera app, so the photo has everything that camera can do (full resolution, HDR, night mode); "Choose from your photos" picks an existing one. Then the photo with five squares to choose from, each a small copy of the photo itself: Original, True (closer to what you saw), Golden (warm, deep and glowing; opens first), Ember (deeper orange and red: the warm colors turned toward red, blues left alone; added at the owner's request) and Dusk (cool blues, pink and violet). Hold the photo to compare with the original. Save, Share and "Add to tonight's log". No sliders, on purpose. Quality rules: the look is applied to every pixel of the photo at its real size, in strips, never to the on-screen preview (a browser that can't hold the whole photo saves a little smaller and says so); results are dithered so sky gradients don't band; brights are rolled off so the sun doesn't clip; a Display P3 photo is processed in P3 where the browser allows; the JPEG is written at quality 95; "Original" saves the camera's own file untouched. What a web page can't keep: Ultra HDR gain maps and the camera's metadata (dropping where it was taken is wanted, §9). The pixel math is in `lib/photo/looks.ts`, free of browser code so the Android app can reuse it.
6. **Me**: home location, walking radius, my spots and logs, alert settings, sign out, delete account
7. **Admin**: report queue (admin only)
8. **About**: how the forecast and spot finding work, terms, privacy

Look and feel: dark UI on a sky that follows tonight's forecast, Geist for text and Instrument Serif for the big titles, a little film grain, big tap targets (44 px), usable one-handed outdoors. Mockups of the redesign: [Afterglow look ideas](https://claude.ai/artifact/4FmHva6Xkgps9AC9jy8Eej).

## 5. Forecast model (v1)

### 5.1 Sun timing

Calculated on the device with SunCalc, no API needed: golden hour start (sun at +6°), sunset, last light (civil dusk, −6°), and the sunset direction as a compass bearing.

The **best color window** depends on which clouds will catch the light. High clouds stay lit longest.

| Main cloud layer | Best color while the sun is… |
|---|---|
| High (cirrus) | 1.5°–3.5° below the horizon |
| Mid (altocumulus) | 0.5°–2° below |
| Clear sky | from sunset to 3° below; the pink "Belt of Venus" shows in the east |

Computed for London:

| Date | Sunset | Direction | Best color (high cloud) | Last light |
|---|---|---|---|---|
| 21 Dec | 15:53 GMT | 232° (SW) | 15:59–16:14 | 16:34 |
| 20 Mar | 18:13 GMT | 271° (W) | 18:18–18:30 | 18:47 |
| 21 Jun | 21:21 BST | 311° (NW) | 21:27–21:45 | 22:09 |
| 3 Nov (today) | 16:30 GMT | 246° (WSW) | 16:34–16:48 | 17:05 |

The sunset point swings ~80° over the year. The color window is longer near the solstices than near the equinoxes.

### 5.2 Weather data

[Open-Meteo](https://open-meteo.com): free for non-commercial use, no key.

- Forecast API, hourly: `cloud_cover_low`, `cloud_cover_mid`, `cloud_cover_high`, `visibility`, `relative_humidity_2m`, `precipitation`.
- Air Quality API (CAMS), hourly: `aerosol_optical_depth` (haze, smoke, dust).
- Models: UK Met Office (`ukmo_seamless`), ECMWF (`ecmwf_ifs`) and DWD ICON (`icon_seamless`). All three give the three cloud layers for London (checked 3 Nov 2026). `best_match` is the Met Office model for the UK, so it isn't added separately.
- Values are read 10 minutes after sunset, interpolated between hours.

### 5.3 Where to look: along the sunset line

The clouds that light up are overhead and toward the sun. After sunset they're lit by light that skims in from up to ~300 km away in the sunset direction. If low or mid cloud sits on that path, the light never reaches them, even when the sky above you looks perfect.

So we sample 8 points along tonight's sunset bearing (one request per API, multiple coordinates):

```
 east           you                                   toward the sunset →
 -25 km ──────── 0 ──── 25 ──── 50 ──── 100 ──── 150 ──── 200 ──── 300 km
 ├─────────────── canvas ────────────────┤
                                         ├─────── light path ───────┤

 canvas      high + mid cloud here is what lights up, and broken low cloud (formula 3)
 light path  low + mid cloud here blocks the light on its way to the canvas
```

### 5.4 Score

```
union(a, b) = 1 − (1 − a)(1 − b)    // chance that at least one of two layers is there (0–1)

litLow(low) = .80 · low · (1 − smoothstep(.6, .95, low))   // broken low cloud lights up; a closed deck doesn't (formula 3)
canvas   = weighted mean of union(high, mid, litLow(low)) at −25, 0, 25, 50, 100 km  (weights .10 .35 .25 .20 .10)
openSky  = 1 − weighted mean of union(high, mid) at −25, 0, 25 km       (weights .15 .50 .35)
lowOver  = mean of low cloud at 0 and 25 km
gapBlock = weighted mean of union(low, mid) at 100, 150, 200, 300 km    (weights .15 .25 .30 .30)

potential = curve(canvas)     0 → .40 · .1 → .50 · .3 → .85 · .4–.7 → 1 · .9 → .85 · 1 → .70
blocked   = smoothstep(.2, .8, gapBlock)

// The sky's promise has two parts (formula 2):
glowShare = min(potential, .40 · openSky)      // the clear-sky gradient: needs open sky above you
glow      = glowShare · (1 − .15 · blocked)    // a cloud bank far toward the sun only dents it
lit       = (potential − glowShare) · gap      // color on lit cloud needs the light path:
gap       = 1 − .70 · blocked                  //   it takes the full penalty

lowCloud  = 1 − .80 · smoothstep(.5, .9, lowOver)
air       = lowest of:  AOD         ≤ .2 → 1 · .35 → .85 · .5 → .65 · ≥ .8 → .4
                        visibility  ≥ 20 km → 1 · 10 → .85 · 5 → .6 · ≤ 1 → .3
                        humidity    ≤ 80% → 1 · 90% → .85 · ≥ 97% → .7
rain      = rain now ≥ 0.5 mm/h → .4 · ≥ 0.1 → .75 · otherwise 1
clearing  = +8 if ≥ 1 mm fell in the last 6 h, it's dry now and gapBlock < .4

score = clamp(round(100 · (glow + lit) · lowCloud · air · rain) + clearing, 0, 100)
```

Curves are linear between the listed points. Labels: 0–24 Poor · 25–44 Fair · 45–64 Good · 65–84 Great · 85–100 Epic.

What this gives (formula 3): clear sky ≈ 40 (Fair, "clean gradient"); the same clear sky with a cloud bank far toward the sun ≈ 37; half the sky covered in mid or high cloud with a clear path ≈ 100; that sky with a cloud bank on the path ≈ 42; solid cloud overhead with a bank on the path ≈ 21; 60% low cloud overhead with a clear path ≈ 88; low overcast < 10.

**Why two parts (16 Nov 2026).** Formula 1 was one product, `potential · gap · …`, with clear sky at 30. On 16 Nov the models put a solid bank 100–300 km toward the sunset over a nearly clear east London, and the score was 11, "Blocked". The owner watched it from the river: a glowing orange horizon under the bank, 3 of 5. The gap penalty is right for cloud overhead that needs light from far away; a clear sky's horizon glow depends on that path much less. Formula 2 scores that evening 30. A 3 stands for about 55, so the score still runs low on it: one evening is not enough to move the weights further, and the rated evenings on file (§5.7) will decide.

**Formula 3 (14 Dec 2026).** The second rated evening: the server's 14:00 forecast said 24, "Blocked" (UK Met Office 24, ECMWF 27, ICON 5), with low cloud at 0.35–0.98 150–200 km toward the sun but nearly clear at 300 km in two models. The owner saw broken cloud over the whole sky lit pink and orange from below, with an orange horizon under it, and put it at "at least 60" (logged as 4 with a target of 65). Two changes, each sized against both rated evenings and checked on the 26 archived London evenings since 18 Nov (their mean goes from 11 to 16; the 16 grey ones stay at 9 or below): broken low cloud now counts as canvas, since stratocumulus with gaps lights up orange and red for a few minutes after sunset; and the light-path penalties are softer, since forecast cloud cover at 150–300 km is coarse and light finds gaps. The step is deliberately halfway (a light-path penalty of .60 fitted the two evenings better but put a "Blocked" sky at 50); the after-sunset archive for 14 Dec will show how much of the miss was the weather forecast rather than the formula.

All numbers are educated first guesses. They live in one config file (`config.formula` says which shape of formula gave a score) and get tuned from real logs (5.7).

### 5.5 Likely look

The first rule that matches wins:

1. Raining, or low cloud ≥ 85% overhead → **Grey**: "low cloud will hide it"
2. gapBlock ≥ .75 and openSky < .7 → **Blocked**: "cloud bank toward the sunset". With more open sky than that the bank only shortens the glow: the look is **Clean gradient** (rule 5), with the reason "Cloud bank far toward the sunset may cut the glow short"
3. air < .6 → **Hazy and muted**: "maybe a red sun disc"
4. Score is Poor anyway → whichever of Grey, Blocked or Hazy holds it back most, so a poor score never promises colors
5. canvas < .1, or a far bank under an open sky (rule 2) → **Clean gradient**: "orange horizon; turn around for the pink Belt of Venus"
6. canvas ≥ .75 and gapBlock ≤ .3 → **Whole sky glow**
7. Mostly high cloud and AOD < .2 → **Pastel pink and purple**
8. Mostly mid cloud → **Fiery orange and red**
9. Otherwise → **Golden to pink**

### 5.6 Confidence

Score each model separately and show the median. Spread between models ≤ 15 → High, ≤ 30 → Medium, more → Low. Drop one level if sunset is more than 12 h away, and another if it's more than 72 h away (only the outlook looks that far: days ahead, the models agree more than their forecasts deserve).

### 5.7 Getting better over time

**What a rating means.** Each rating has a one-line meaning shown wherever a sunset is rated (§4, 5), and stands for the middle of a label's band: 1 → 12 (Poor), 2 → 35 (Fair), 3 → 55 (Good), 4 → 75 (Great), 5 → 93 (Epic). That is how "it was pretty nice" becomes a number the score can be checked against.

**What a log keeps.** The forecast for that evening as a snapshot: score, label, look, confidence, formula version, when it was made, and for each weather model the cloud at the eight sample points and the air at the observer. About 3 kB. With those inputs any logged evening can be scored again under new settings (`rescore` in `lib/forecast/calibration.ts`). The phone remembers the last forecast for each of the past ten evenings, so a log made after dark still gets one.

**How the score is checked.**
- My sunsets shows how today's formula would have scored each logged evening, and by how much the score runs above or below the ratings.
- "Export for tuning" in My sunsets hands over the logs as one file (no photos), with the server's archived forecasts for those evenings attached when it has them.
- Rated evenings on file live in `lib/forecast/__fixtures__/rated-sunsets.json`; `calibration.test.ts` scores them with the current settings and fails if the error grows. To tune: add an export's logs to that file, change `config.ts`, and keep what lowers the error across all of them. With few evenings, change the formula's shape only for a reason that holds in general, and leave weights alone until about 20 are on file.

**The forecast archive** (built 16 Nov 2026; needs `schema.sql` run again for its table). For five London grid cells (central, and one cell north, south, east and west), the 15-minute job keeps two snapshots per evening in `forecast_archive`: the forecast made one to two hours **before** sunset, and the same sunset scored again one to four hours **after** it from the newest model runs. Comparing them separates the two ways a score goes wrong: the weather forecast changed (before and after differ), or the formula misjudged a sky it knew about (they agree and the rating doesn't). `GET /api/archive?lat=…&lon=…&days=60` serves the nearest cell's rows: weather for public grid cells, nothing personal. The "after" snapshot is still a model's view of the sky, not an observation.

- The app says plainly that cloud forecasts can be wrong.

### 5.8 Where the forecast runs, and the API

The browser computes the forecast itself, calling Open-Meteo directly, so each visitor uses their own free quota. A shared IP can run out: the build container's did on 3 Nov. If the direct call fails, the browser falls back to `GET /api/forecast?lat=…&lon=…`, which runs the same code on the server and will also serve the alert job (M4). Locations are rounded to a 0.1° grid, and results are cached for 30 minutes (browser storage, and the CDN for the API).

**Outlook:** `getOutlook` scores the next five sunsets with the same code, from one weather request and one air-quality request (about 120 hours ahead). Every evening is sampled along the first evening's sunset line; the bearing moves at most 0.64° a day in London, so four days on the 300 km point is at most about 13 km off. Air quality (CAMS) reaches 4–5 days; later evenings are scored without it. The strip on Tonight caches it for 3 hours per cell, falls back to `GET /api/outlook?lat=…&lon=…`, and takes tonight's evening from the main forecast so the two never disagree. The network calls live in `lib/weather/fetch.ts`; `lib/forecast/evening.ts` scores one evening for both.

```json
{
  "location": { "lat": 51.5, "lon": -0.1, "timezone": "Europe/London" },
  "sun": {
    "goldenStart": "…", "sunset": "2026-11-03T16:29:54Z", "lastLight": "…", "bearing": 246, "compass": "WSW",
    "bestColor": { "start": "…", "end": "…", "layer": "mid" }
  },
  "score": 7, "label": "Poor", "look": "grey", "lookTitle": "Grey", "lookText": "Low cloud is likely to hide it.",
  "confidence": "medium", "spread": 29,
  "why": [{ "text": "Cloud bank toward the sunset", "tone": "bad" }, { "text": "Clean air", "tone": "good" }],
  "factors": { "canvas": 0.41, "lowOver": 0.88, "gapBlock": 0.61, "aod": 0.07, "visibilityKm": 33, "humidity": 75, "…": "…" },
  "models": [{ "id": "ukmo_seamless", "name": "UK Met Office", "score": 5 }, { "id": "ecmwf_ifs", "name": "ECMWF", "score": 34 }],
  "path": [{ "km": 0, "lat": 51.5, "lon": -0.1, "low": 0.9, "mid": 0.24, "high": 0 }],
  "leadHours": 2.7, "generatedAt": "…"
}
```

## 6. Spots

### 6.1 Where spots come from

1. **Auto-found** (the main source): computed for all of Greater London by the spot pipeline below. They're labeled "auto-found" until someone logs a sunset there.
2. **Added by people**, from M3.
3. **Viewpoints and rooftops** already tagged in OpenStreetMap, for when you do want to go further. These are not the focus.

### 6.2 The spot pipeline

Python in `pipeline/`, documented in `pipeline/README.md`. A full London run takes about 13 minutes; running it weekly in GitHub Actions is a later option.

1. **Height map:** a 5 m grid covering London plus 3 km. Ground height comes from Ordnance Survey Terrain 50. Buildings come from OpenStreetMap (BBBike's London extract), using the height tag, else floors × 3 m, else a typical height for the building type. Woods and tree rows count as 15 m and 12 m, single trees as 12 m.
2. **Candidates:** public places likely to have open sky to the west:
   - a 40 m grid inside parks, commons, playing fields and heaths; the best points tend to be on the east side, looking across
   - paths beside the Thames, canals, reservoirs and lakes, every 30 m
   - bridges and footbridges over water or railways
   - long straight streets that point west
   - OpenStreetMap viewpoints, including rooftops

   Private land, school grounds and golf courses are skipped.
3. **View profile:** from eye height (1.6 m; bridges +1 m; rooftops on top of the building), a ray every 2° from 220° to 320°, out to 3 km, records the highest angle anything rises above the horizon.
4. **Score and thin out:** score how often through the year the sunset is in view, plus how much western sky is open. Keep the best: at most 2 per ~400 m square, and at most 6 per park, 350 m apart.
5. **Output:** JSON tiles of about 5.5 km plus an index, in `public/data/spots/`. The app loads only the tiles near you. M3 moves spots into the database.

### 6.3 Using the view profile

For any date, look up the obstacle angle in the sunset direction:

| Obstacle angle | Label | What you see |
|---|---|---|
| under 2° | Open horizon | The sun sets in view |
| 2°–5° | Low skyline | The sun disappears a few minutes early |
| 5°–12° | Sky view | The sun hides early, but you still see the colors |
| over 12° | Blocked | Not a good spot tonight |

- **Sun hides at:** the moment the sun's height drops below the obstacle angle in its direction.
- Ranking also counts how much sky is open within ±20° of the sunset direction. The best colors come after sunset and high in the sky, so "sky view" spots still work for color.
- **Street henge:** for a street that points west, the two dates a year when the sun sets straight down it, London's own Manhattanhenge. Street spots only show on evenings when the sun sets (nearly) down them.

Sunset direction in London on the 15th of each month:

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 236° | 251° | 268° | 287° | 303° | 311° | 307° | 294° | 276° | 257° | 240° | 232° |

So a spot whose view is open from 225° to 260° has an open horizon from mid-October to February. From Greenwich Park the City skyline sits at ~300°, so the sun sets behind it only from about May to early August.

### 6.4 Spot fields

- Name, description, location, size (exact spot / small area)
- Kind: park, water, bridge, street, hill, rooftop, other
- View type: **into the sunset** (you face the sun) or **skyline glow** (you face away and watch the city light up while the sky behind it turns pink)
- View profile (computed) and/or an open-view wedge (entered by a person)
- Access: open 24h / closes at dusk / opening hours / booking needed, from OpenStreetMap `opening_hours` where tagged, plus notes
- Tags: river, canal, skyline, hilltop, field, free, paid

### 6.5 How accurate the pipeline is

- OpenStreetMap has almost all London buildings, but heights for only some, and trees in parks are often missing. Parks may come out looking more open than they are.
- Check: compare 10–20 spots in one neighborhood with reality (yours would be ideal), and use the "was the view open?" answers from logs.
- Upgrade: the Environment Agency's free LIDAR survey (1–2 m) has real building and tree heights for London. It replaces step 1 without changing the rest.

**Capturing an open view by hand:** the DeviceOrientation API gives a compass heading (iPhone needs a permission tap). Compasses in the city can be 10–20° off, so the wedge can always be adjusted on the map afterwards.

## 7. Architecture

```
Phone browser: Next.js app (installable PWA)
  ├─ forecast: computed in the browser from Open-Meteo (falls back to /api/forecast)
  ├─ map: MapLibre GL + OpenFreeMap tiles (free, no key)
  ├─ sun times and directions: SunCalc, on the device
  ├─ data: Supabase (Postgres, Auth, Storage), protected by row-level security
  └─ Next.js API routes on Vercel
       ├─ /api/forecast  → the same forecast on the server: fallback, alert job, debugging
       ├─ /api/outlook   → the five-evening outlook on the server: fallback
       ├─ /api/logs      → saves a log together with the current forecast
       ├─ /api/push/{subscribe,unsubscribe,test}  → alert sign-ups from the /alerts page
       └─ /api/cron/alerts  ← Supabase Cron, every 15 min (bearer secret) → web push alerts

Spot pipeline: Python, weekly in GitHub Actions
  OpenStreetMap London extract + OS Terrain 50
    → height map → candidates → view profiles → spots data file (M2) / database (M3+)
```

- **Next.js** (App Router, TypeScript) with Tailwind CSS
- **MapLibre GL JS** with OpenFreeMap tiles (fallback: a free MapTiler key)
- **SunCalc** for sun positions
- **Open-Meteo** Forecast and Air Quality APIs
- **Supabase** free tier: Postgres, Auth (Google sign-in), Storage for photos, row-level security
- **Web Push** (VAPID, `web-push` package). Supabase Cron calls the alert endpoint every 15 minutes.
- **Vercel** Hobby plan (free, non-commercial, which fits a hobby project)
- **Spot pipeline:** Python with numpy, shapely and pyosmium. GitHub Actions' free minutes easily cover a weekly run.
- **Tests:** Vitest for the forecast engine and sun math, pytest for the pipeline, Playwright for the main flows

The forecast engine is a pure TypeScript module with no network or database code. It runs in the browser, on the server and in tests, and can run unchanged in an Android app.

### 7.1 Path to an Android app

Android is the long-term target; iPhone maybe later. To keep the move cheap:

- `lib/` (sun, forecast, weather, geo, spots) stays plain TypeScript with no Next.js, React or browser-only APIs, so a React Native (Expo) app can reuse it as is.
- Spot data is a plain JSON file, and Supabase has an Android SDK, so the data layer carries over.
- MapLibre has native Android and React Native versions.
- Until then, the PWA installs on Android from Chrome, and web push works there without extra steps (unlike iPhone).

**As built (v0.6):** `public/manifest.webmanifest` with icons from `scripts/make-icons.mjs`, and `public/sw.js`, registered in production builds only. The service worker keeps the main screens (`/`, `/map`, `/live`, `/log`, `/me`, `/alerts`, `/compass`, `/about`) and the spot data from the last visit for when there's no signal, keeps hashed build files, leaves weather, map tiles and `/api` to the network, and shows push notifications (payload `{ title, body, url, tag }`, tapping opens `url`). The Tonight screen shows the last saved forecast when a refresh fails, if it's still for the coming sunset. Its "Get the app" card uses Chrome's install offer, or explains Share → Add to Home Screen on iPhone. The manifest link carries cookies (`crossorigin="use-credentials"`), so it also loads if the site is ever put behind Vercel's login again.

When the time comes, there are two routes:

1. **Wrap the PWA for the Play Store** (a Trusted Web Activity): days of work, same app.
2. **Build a native Expo app on `lib/`**: weeks of work, for what the web does badly: a home-screen widget with tonight's score, reliable background alerts, compass and camera views.

Repo layout:

```
app/            Next.js pages and API routes
lib/forecast/   forecast engine (pure TypeScript)
lib/sun/        sun times, directions, "sun hides at"
pipeline/       spot pipeline (Python)
data/           generated spot data
SPEC.md         this document
```

## 8. Data model (Postgres on Supabase)

```
profiles        id (= auth user), display_name, avatar_url, is_admin, created_at
user_settings   user_id, home_lat, home_lon, walk_minutes, alerts_enabled, min_score,
                lead_minutes, last_alert_check_on
spots           id, slug, name, description, lat, lon, radius_m, kind, view_type,
                horizon (51 angles, 220°–320° every 2°), ground_elev_m, eye_height_m,
                view_from_deg, view_to_deg, access, access_notes, tags[],
                source (auto | user | curated), osm_id, created_by, confirmed_at,
                visibility, status (active | hidden), created_at, updated_at
logs            id, user_id, spot_id, lat, lon, observed_at, rating (1–5), color_tags[],
                view_open (yes | partly | blocked), note, forecast (jsonb snapshot),
                visibility, status, created_at
photos          id, log_id, spot_id, user_id, path, thumb_path, width, height, taken_at, status, created_at
reports         id, reporter_id, target_type (spot | log | photo), target_id, reason,
                created_at, resolved_at, resolved_by, action
push_subs       id, user_id, endpoint, p256dh, auth, created_at, last_ok_at
                (as built, before accounts: push_subscriptions in supabase/schema.sql, one row
                per phone with the rounded place, walk, alert settings, favorites, time zone,
                and per-day decided/sent dates; service role only)
app_settings    key, value: the server's own secrets (push keys, made on first use; the
                15-minute job's secret, made by schema.sql); service role only
forecast_archive  id, evening, cell ('51.5,-0.1'), kind (before | after), made_at, score, formula,
                snapshot (jsonb: the score with each model's cloud and air); unique per evening,
                cell and kind; service role only, served read-only by /api/archive (§5.7)
```

- `visibility` exists from day one (always `public` in v1), so private or friends-only can be added later without a migration.
- Nearby search uses a lat/lon bounding box plus a distance sort. At London scale this doesn't need PostGIS.
- Row-level security: anyone can read active public rows, signed-in users write their own, admins moderate.
- Photos: a public bucket, `photos/{user_id}/{photo_id}.webp`. Users can only write to their own folder.
- Signed-out visitors keep their home location and walking radius on the device only.

## 9. Photos and privacy

- Photos kept with a log are resized on the device to max 2048 px, plus a 400 px thumbnail. Re-encoding removes all metadata, including GPS.
- The sunset photo screen (§4, 5a) works on the phone only: the photo is never uploaded, and what it saves is full size. A look's result carries no metadata; "Original" is the camera's own file, metadata included.
- EXIF time and location are read on the device first, only to prefill the log.
- Limits: 5 photos per log, 30 a day per user. Supabase's free 1 GB holds roughly 2,500 photos.
- Location is used on the device. The only stored location is the optional home location, rounded to ~1 km.
- Favorites, map filters and live-mode ratings are kept on the device (localStorage) for now. Place search sends what you type to Photon (komoot's free geocoder, OpenStreetMap data).
- Deleting an account removes its logs and photos. Spots it created stay, with no name attached.
- Even a hobby site with public uploads can fall under UK GDPR and the Online Safety Act. The app includes report and takedown, account deletion, and short terms and privacy pages. Ofcom's guidance for small services is worth a skim before inviting strangers.

## 10. Milestones

**M1: Tonight** (no accounts needed) · **Built 3 Nov 2026**
Forecast engine with tests, `/api/forecast`, the forecast part of the Tonight screen, About page. Deployable as is.
*Done when:* score, look and times show for any location, and tests pass (sun times within 2 min of reference values, plus scoring scenarios for clear sky, low overcast, blocked horizon, mid-cloud canvas, haze and rain clearing).

**M2: Spots near you** · **Built 3 Nov 2026; waiting on the Hoxton check**
Spot pipeline, map with walking radius, "Best near you" on the Tonight screen, and spot pages with the view profile.
*Done when:* spots cover all of Greater London, and in the test neighborhood (Hoxton) at least 8 of 10 checked spots match reality (open / partly / blocked).

**M3: Contribute**
Supabase, Google sign-in, add a spot (compass + wedge), log a sunset with photos and the view answer, spot galleries ("this time of year"), reports and admin page, delete account.
*Done when:* on a phone, a signed-in user can add a spot and a log with photos, other people see them, and three reports hide an item.

**M4: Alerts** · **Built and live 3 Nov 2026**: Supabase's job calls the site every 15 minutes, and a test alert reached the owner's phone (`supabase/README.md`)
Installable PWA (manifest + service worker; built, §7.1), push opt-in and settings (`/alerts`, without accounts: the push subscription is the identity), and the 15-minute job (send due alerts; built). The daily pre-sunset forecast is saved too, with a second scoring after sunset (`forecast_archive`, §5.7; built 16 Nov 2026).
*Done when:* a test user gets exactly one alert on a day that clears their threshold, at their chosen time, naming the best spot within their walking radius, on Android Chrome and on an iPhone with the app on the home screen.

**Later**
- Keep tuning the score from logs: the tools are built (§5.7) and one rated evening is on file; the weights wait for about 20
- LIDAR heights for real trees and buildings
- Feed, follows, likes, comments; private spots (e.g. "my balcony")
- Android app (§7.1), then maybe iPhone; a home-screen widget with tonight's score
- Google Play listing of the installed app (a Trusted Web Activity; Google charges a one-time $25)
- More cities, sunrise

## 11. Risks

- **Forecast accuracy** is the main risk, since the first weights are guesses. Mitigation: show the factors and confidence, log outcomes from day one, tune.
- **Spot accuracy:** missing building heights and unmapped trees. Mitigation: check a test neighborhood, use the "was the view open?" answers, move to LIDAR if needed.
- **Open-Meteo limits:** the free tier is limited per IP, and shared IPs run out (the build container's did). Mitigation: the browser fetches with each visitor's own IP, the server is only a fallback, and results are cached. The alert job (M4) may need retries.
- **iPhone push** needs Add to Home Screen.
- **Compass accuracy** in the city: always allow manual adjustment.
- **Free tiers:** Supabase pauses projects after a week without activity (the 15-minute job should keep it awake). OpenFreeMap has no uptime guarantee (fallback: a free MapTiler key).

## 12. What I need from you

- **Done:** network access, the GitHub repo, and the test neighborhood (Hoxton).
- **Now:** check a handful of the spots the app finds near you, against what you know of them.
- **Online:** done, at https://afterglow-evglissin-hue.vercel.app (Vercel project `afterglow`; public since 3 Nov 2026).
- **To deploy on every push:** connect the GitHub repo in the Vercel project's Git settings.
- **Alerts:** done on 3 Nov 2026: Vercel Authentication off, Supabase added from Vercel's Storage tab, `schema.sql` run, alerts on and a test alert received (`supabase/README.md`). Still to see: the first real alert on an evening that clears the threshold.
- **Forecast archive:** run `supabase/schema.sql` once more in Supabase's SQL Editor (it only adds the new `forecast_archive` table). Until then the job says the table is missing and alerts carry on as before.
- **Sunsets:** rate each one you watch, the dull ones too, then send the export from My sunsets now and then.
- **Before M3 (accounts, uploading logs and photos):** the same Supabase project, plus a Google sign-in client. I'll write step-by-step instructions when we get there.
