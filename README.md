# trip-viewer-index

The trips that the Trip Viewer apps ([Android](https://github.com/alanhsu/trip-viewer-android),
[iOS](https://github.com/alanhsu/trip-viewer-ios)) download. Muse exports each trip from
Instagram saves as a trip pack; it goes in `Trips/`, and the apps pick it up on their next sync.

## Layout

```
Trips/
├── japan.zip            a trip pack: trip.json plus its images/ (preferred)
├── korea.json           or a bare trip.json, for a trip without images
└── images/              OPTIONAL, only for bare .json trips: `image` paths are relative to Trips/
    └── acacia.jpg
```

One trip per file; the name doesn't matter, the trip's `id` inside is what counts. Each `.zip`,
and each `.json` file, follows the
trip pack contract in [`contract.md`](contract.md) (the same rules as a JSON Schema are in
[`trip-pack.schema.json`](trip-pack.schema.json)).
Other files in `Trips/` are ignored.

## How the apps sync

- The apps read `Trips/` on the `main` branch of this repo. It must stay **public**: the apps
  don't sign in.
- They check `Trips/` when they start and when you tap **Sync** in the trip list, but don't
  download anything on their own. New trips are listed under "In trip-viewer-index": touch and
  hold one and choose **Download**.
- When a file changes here, the trip on the phone shows "Update available"; touch and hold it and
  choose **Download update** (for a bare `.json` trip, changing just an image in `Trips/images/`
  doesn't count). Keep the same `id` so the update replaces the old copy.
- Removing a file here doesn't remove the trip from phones; delete it in the app.
- A trip deleted in the app is listed again under "In trip-viewer-index", ready to download.
