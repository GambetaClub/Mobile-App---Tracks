<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Mobile-App---Tracks icon"></p>

<div align="center">

# Tracks

A React Native (Expo) app that records the path you walk and draws it on a map.

[How it works](#how-it-works) · [Features](#features) · [Run it](#run-it)

</div>

## How it works

1. Sign up or sign in.
2. Name a track, start recording and move around.
3. Stop, save, and open the track later to see its line on the map.

## Features

- Email and password sign-up and sign-in, remembered between launches.
- Live location recording.
- A list of saved tracks and a map view for each.

## Run it

The app needs a backend that is **not in this repository**, serving `POST /signup`, `POST /signin`, `GET /tracks` and `POST /tracks`. Set its address in `src/api/tracker.js` (the address committed there is an old temporary tunnel).

Built with Expo SDK 40, so it needs a toolchain of that era.

```bash
npm install
npm start
```

To test without moving, enable the `_mockLocation` import in `src/screens/TrackCreateScreen.js`.
