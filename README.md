# SLOC iPhone demo

Driver-facing demo for the emergency vehicle tracker. Open it in iPhone Safari.

## What it shows

1. Turn-by-turn directions on a shorter sample drive through Placentia.
2. Your location stays on the blue dot, with a red 500-yard circle around it.
3. When **Medic 3** comes within **500 yards**, the app identifies the ambulance and shows it in red.

Vehicle locations in this demo are simulated so the 500-yard alert always happens.

## Run locally

```bash
python3 -m http.server 8765
```

Then open `http://127.0.0.1:8765`.

On iPhone, open the published link in Safari. Use Share → Add to Home Screen for a full-screen view.

## Map

Official Apple MapKit JS needs an Apple Developer Maps token, which is not in this demo. The screen uses an Apple Maps-style navigation layout on Esri street tiles.
