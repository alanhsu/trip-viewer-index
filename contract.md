# Trip pack API contract (v1)

This is the contract between whatever produces a trip (e.g. Muse AI) and the Trip Viewer
Android app. The producer outputs **one `.zip` file containing JSON and images only — no HTML,
CSS or JavaScript**. The app imports the zip and renders the trip natively.

The machine-readable version of this contract is [`trip-pack.schema.json`](trip-pack.schema.json)
(JSON Schema, draft 2020-12). If the two ever disagree, the schema wins.

---

## 1. Zip layout

```
<anything>.zip
├── trip.json          REQUIRED. Exactly this name, at the root of the zip.
└── images/            OPTIONAL. Thumbnails referenced from trip.json.
    ├── acacia.jpg
    └── …
```

Rules:

1. `trip.json` must be at the zip root. (The app also accepts it inside one top-level folder,
   e.g. `japan/trip.json`, but producers should put it at the root.)
2. No other file types are needed or used. HTML, CSS and JS files are ignored.
3. Images: JPEG (preferred), PNG or WebP. Recommended ~800 px on the long edge, 4:3 landscape
   (cards crop to 4:3), under ~300 KB each.
4. Image file names: lowercase `a-z`, `0-9`, `-`, `_`, `.` only. Name each after its place id,
   e.g. `images/acacia.jpg`.
5. Limits: at most 10,000 files and 1 GiB uncompressed.

## 2. `trip.json`

UTF-8 JSON, a single object.

### 2.1 Top-level object

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `format` | string | **yes** | Always `"trip-pack"`. |
| `version` | integer | **yes** | Always `1` for this contract. |
| `id` | string | recommended | Stable slug for the trip, `^[a-z0-9]+(-[a-z0-9]+)*$`, max 64 chars, e.g. `"japan-2026"`. Re-importing a zip with the same `id` **replaces** that trip in the app. If missing, the app derives one from `title`. |
| `title` | string | **yes** | Trip name. Shown in the app's trip list and as the page heading. |
| `kicker` | string | no | Short line above the title, e.g. the title in the local language (`"保存した日本の場所"`). |
| `description` | string | no | Intro paragraph, plain text. |
| `compiledAt` | string | recommended | Date the list was compiled, `YYYY-MM-DD`. Shown in the trip list. |
| `regions` | array of [Region](#22-region) | recommended | Region sections and filter chips, **in display order**. |
| `categories` | array of [Category](#23-category) | recommended | Type filter chips, **in display order**. |
| `places` | array of [Place](#24-place) | **yes** | The saved places. May be empty. |
| `footer` | array of strings | no | Paragraphs shown at the bottom (how the list was compiled, caveats). |

### 2.2 Region

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `id` | string | **yes** | Referenced by `place.region`. Unique within `regions`. |
| `name` | string | **yes** | Display name, e.g. `"Tokyo"`. |
| `localName` | string | no | Name in the local script, shown beside it, e.g. `"東京"`. |

### 2.3 Category

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `id` | string | **yes** | Referenced by `place.category`, lowercase slug, e.g. `"restaurant"`. |
| `name` | string | **yes** | Display label, e.g. `"Restaurant"`. |

Suggested category ids: `restaurant`, `ramen`, `cafe`, `dessert`, `bar`, `shop`, `hotel`,
`attraction`, `other`. Any slug is allowed.

### 2.4 Place

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `id` | string | recommended | Slug, unique within the trip. Use it for the image file name. |
| `name` | string | **yes** | Place name. Places without a name are skipped. |
| `region` | string | recommended | A `regions[].id`. |
| `category` | string | recommended | A `categories[].id`. |
| `area` | string | no | Neighbourhood or city, e.g. `"Shinjuku"`. |
| `description` | string | no | One or two sentences on why it was saved. |
| `address` | string | no | Only if the source stated one. Do not invent addresses. |
| `note` | string | no | Caveat, e.g. `"Branch not stated."`. Shown with a "Note:" prefix — don't include the prefix. |
| `mapsUrl` | string (URL) | recommended | Google Maps link, e.g. `https://www.google.com/maps/search/?api=1&query=Acacia%20Shinjuku`. If missing, the app builds a search from `name` + `area`. |
| `image` | string | recommended | Path of the thumbnail **inside the zip**, relative to `trip.json`, e.g. `"images/acacia.jpg"`. Never a web URL. |
| `sources` | array of [Source](#25-source) | recommended | The saved posts this place came from. |
| `hours` | [Hours](#26-hours) | recommended | Weekly opening hours. Drives the **Open** filter and the **Late night** type. Leave out if unknown. |
| `lat` | number | no | Latitude in decimal degrees (WGS84), e.g. `35.690763`. The place's pin location, for map display. Only together with `lng`; leave both out rather than guessing (e.g. branch not stated). |
| `lng` | number | no | Longitude in decimal degrees (WGS84), e.g. `139.700404`. See `lat`. |

### 2.5 Source

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `url` | string (URL) | **yes** | `http`/`https` link to the saved post. |
| `label` | string | no | Button text. Default `"Saved post"`; use `"Also saved here"` for extra posts. |

### 2.6 Hours

An object keyed by day. Each value is a list of opening periods for that day.

| Key | Meaning |
| --- | --- |
| `mon` `tue` `wed` `thu` `fri` `sat` `sun` | Periods for that day. |
| `daily` | Periods for every day that isn't listed by name. Combine with day keys for exceptions. |

Each period is a string `"HH:MM-HH:MM"` in **24-hour local time** at the place, e.g. `"11:30-14:30"`.

- A day with a lunch break has two periods: `["11:30-14:30", "17:00-22:00"]`.
- **Past midnight:** if the closing time is at or before the opening time, the period runs into
  the next morning: `"18:00-02:00"` is open Friday 6 pm to Saturday 2 am when listed under `fri`.
- **Open 24 hours:** `"00:00-24:00"`.
- **Closed** that day: `[]` or `"closed"`.
- **Unknown** day: leave the key out (and don't use `daily`).
- A single period may be given as a plain string instead of a list: `"daily": "11:00-23:00"`.

```json
"hours": {
  "daily": ["11:30-14:30", "17:00-23:00"],
  "sat": ["17:00-02:00"],
  "tue": "closed"
}
```

Only include hours the source states or that you are confident of (e.g. from the place's
official listing). Note how current they are in `note` if that matters, e.g. `"Hours as of Oct 2026."`.

## 3. How the app behaves

- **Unknown fields** are ignored, so producers can add extra data safely.
- **Missing optional fields** are simply not shown. Leave a field out rather than guessing or
  using placeholders like `"N/A"`.
- **Regions/categories** used by a place but not listed get added at the end (the category
  label becomes the capitalised id). Listed ones with no places are hidden.
- **Ordering:** sections follow `regions` order; within a region, places are grouped by
  `categories` order, then keep their order in `places`. Pre-sort `places` the way you want
  them to appear (e.g. alphabetically).
- **Links:** only `http`/`https` URLs are opened (in Google Maps, Instagram or the browser);
  anything else is dropped.
- **Images** outside the zip's folder, or that fail to decode, show a blank placeholder.
- **Text** is plain text everywhere — no HTML or Markdown.
- **Hours** are shown on each card as a weekly summary (e.g. `Mon–Fri 11:30–14:30, 17:00–23:00 ·
  Sat 18:00–02:00 · Sun closed`). Unreadable periods are dropped; a place with no readable day has no hours.
- **Open filter** (always shown): *Open now* (by the phone's
  clock and day), or a time of day — *Morning 9 am*, *Lunch 12 pm*, *Afternoon 3 pm*, *Dinner 7 pm*,
  *Late 10 pm*, *After midnight 1 am* — matching places open at that time on at least one day.
  Places without `hours` never match, so a pack without any `hours` shows 0 for every option.
- **Late night:** a place is late night if any period ends **after 21:00** (9 pm), including
  periods that run past midnight. The Type filter lists **Late night** under the categories,
  whatever the place's own `category` — don't add a `late-night` category yourself. It is always
  listed (with 0 places if no place qualifies).

## 4. Example

```json
{
  "format": "trip-pack",
  "version": 1,
  "id": "japan",
  "title": "Japan Saved Places",
  "kicker": "保存した日本の場所",
  "description": "Every place named in your Instagram saves — the “Japan” collection.",
  "compiledAt": "2026-10-30",
  "regions": [
    { "id": "Tokyo", "name": "Tokyo", "localName": "東京" },
    { "id": "Osaka", "name": "Osaka", "localName": "大阪" }
  ],
  "categories": [
    { "id": "restaurant", "name": "Restaurant" },
    { "id": "cafe", "name": "Cafe" }
  ],
  "places": [
    {
      "id": "acacia",
      "name": "Acacia",
      "region": "Tokyo",
      "category": "restaurant",
      "area": "Shinjuku",
      "description": "Six-decade-old Shinjuku classic, beloved for its roll-cabbage stew.",
      "address": "3-22-10 Shinjuku, Shinjuku-ku, Tokyo, Japan",
      "mapsUrl": "https://www.google.com/maps/search/?api=1&query=Acacia%20Shinjuku",
      "image": "images/acacia.jpg",
      "sources": [
        { "label": "Saved post", "url": "https://www.instagram.com/reel/DbF7ruOOrl-/" }
      ],
      "hours": {
        "daily": ["11:00-22:30"]
      }
    }
  ],
  "footer": [
    "How this was compiled: every place named in the captions of your saved posts in the “Japan” collection."
  ]
}
```

## 5. Prompt to give Muse AI

Paste this (together with this file, or the schema) when asking for a trip:

> Output a single `.zip` file — not a website. It must contain only `trip.json` at the root and
> an `images/` folder; no HTML, CSS or JavaScript. Follow the Trip pack API contract v1 exactly:
>
> - `trip.json` is one UTF-8 JSON object with `"format": "trip-pack"`, `"version": 1`, `id`
>   (lowercase slug), `title`, optional `kicker`, `description`, `compiledAt` (YYYY-MM-DD),
>   `regions` (`[{id, name, localName}]` in display order), `categories` (`[{id, name}]` in display
>   order), `places`, and `footer` (array of plain-text paragraphs).
> - Each place: `id` (slug, unique), `name`, `region` (a regions id), `category` (a categories id),
>   `area`, `description`, `address`, `note`, `mapsUrl` (Google Maps search link), `image`
>   (path inside the zip, e.g. `images/<id>.jpg`), `sources` (`[{label, url}]` linking each saved
>   post; first label "Saved post", extras "Also saved here"), `hours`, and `lat`/`lng` (the
>   place's pin coordinates in decimal degrees, looked up from its Google Maps listing; leave both
>   out if you can't pin down the exact place, e.g. the branch isn't stated).
> - `hours` is the place's weekly opening hours: an object with keys `mon` `tue` `wed` `thu` `fri`
>   `sat` `sun` (and optionally `daily` for every day not listed), each a list of `"HH:MM-HH:MM"`
>   periods in 24-hour local time, e.g. `{"daily": ["11:30-14:30", "17:00-23:00"], "tue": "closed"}`.
>   A closing time at or before the opening time runs past midnight (`"18:00-02:00"`); open 24 hours
>   is `"00:00-24:00"`; closed is `"closed"` or `[]`. Look up the hours for every place you can
>   (the post, or the place's official or Google Maps listing); leave out `hours`, or a day,
>   if you can't find it. Don't add a "late night" category — the app works that out from `hours`.
> - One JPEG thumbnail per place in `images/`, about 800 px wide, 4:3, named `<place id>.jpg`.
> - Plain text only. Leave out any field you don't know instead of guessing; only include an
>   address if the post states one.
> - Use the same `id` each time you regenerate this trip so the app replaces the old version.

## 6. Converting an older HTML page

Pages Muse AI produced before this contract (one HTML file with embedded photos) can be
converted into a trip pack:

```sh
python3 tools/html_to_trip_pack.py Japan_Saved_Places.html japan.zip
```
