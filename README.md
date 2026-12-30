# velora-logos

Brand logo pack used by **Velora RideKit** to draw a logo above matching POIs on the map.

```
index.json        list of { key, file, aliases[] }
logos/<key>.png   transparent PNG, 160x160
```

## How the app uses it

1. A few logos are bundled inside the APK (`assets/logos/`, `assets/brands.json`).
2. On map load the app fetches this `index.json` (cached for 24 h):
   - every brand in the index gets an image added to the map style
   - if the PNG is not bundled and not cached, it is downloaded from
     `https://raw.githubusercontent.com/12rafayet34/velora-logos/main/logos/<key>.png`
     and cached on the device
3. A `symbol` layer (`velora-brand-logos`) on the map's own `poi_label` source
   layer uses a `match` expression on the POI `name` → the brand logo is drawn
   above the restaurant. No name match → nothing is drawn.

## Adding a brand

1. add `logos/<key>.png` (transparent, 160x160)
2. add an entry to `index.json` with the name variants (`aliases`) — include
   local/Arabic spellings so the map names match
3. commit & push — the app picks it up on the next map load
