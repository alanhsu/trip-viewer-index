# trip-viewer-index

The trips that the Trip Viewer apps ([Android](https://github.com/alanhsu/trip-viewer-android),
[iOS](https://github.com/alanhsu/trip-viewer-ios)) download. Muse exports each trip from
Instagram saves as a JSON file; it goes in `Trips/`, and the apps pick it up on their next sync.

## Layout

```
Trips/
├── japan.json           one trip per .json file (any name; the trip's `id` inside is what counts)
├── korea.json
└── images/              OPTIONAL thumbnails; `image` paths are relative to Trips/
    └── acacia.jpg
```

Each `.json` file is a `trip.json` that follows the
trip pack contract in [`contract.md`](contract.md) (the same rules as a JSON Schema are in
[`trip-pack.schema.json`](trip-pack.schema.json)).
Other files in `Trips/` are ignored.

## How the apps sync

- The apps read `Trips/` on the `main` branch of this repo. It must stay **public**: the apps
  don't sign in.
- They sync when they start, and when you tap **Sync** in the trip list.
- A trip is downloaded only when its `.json` file changed since the last sync (changing just an
  image doesn't count). To update a trip, replace its file and push; keep the same `id` so it
  replaces the old copy.
- Removing a file here doesn't remove the trip from phones; delete it in the app.
- A trip deleted in the app stays deleted until its file changes here or you tap **Sync**.
