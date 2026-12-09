# trip-viewer-index

The trips that the Trip Viewer apps ([Android](https://github.com/alanhsu/trip-viewer-android),
[iOS](https://github.com/alanhsu/trip-viewer-ios)) download. Muse exports each trip from
Instagram saves; it goes here, and the apps pick it up on their next sync.

## Layout

```
trips/
├── japan/               one folder per trip (any name; the trip's `id` in trip.json is what counts)
│   ├── trip.json        REQUIRED, follows the trip pack contract v1
│   └── images/          OPTIONAL thumbnails named in trip.json, e.g. images/acacia.jpg
└── korea/
    └── trip.json
```

Each folder is a trip pack, unzipped. `trip.json` follows the
[trip pack contract](https://github.com/alanhsu/trip-viewer-android/blob/main/docs/trip-pack-contract.md):
`image` paths are relative to `trip.json`, never web URLs.

## How the apps sync

- The apps read the `main` branch of this repo. It must stay **public**: the apps don't sign in.
- They sync when they start, and when you tap **Sync** in the trip list.
- A trip is downloaded only when its folder changed since the last sync. To update a trip,
  replace its `trip.json` (and images) and push; keep the same `id` so it replaces the old copy.
- Removing a folder here doesn't remove the trip from phones; delete it in the app.
- A trip deleted in the app stays deleted until its folder changes here or you tap **Sync**.
