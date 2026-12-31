# Mini Taiwan

**Watch Taiwan's trains run on a 3D map, minute by minute, from the timetable.**

Metro, light rail, high-speed rail and Taiwan Railway trains all move on one map. Speed up time, jump to rush hour, or follow a single train.
It runs in your browser. It is free, and you don't need to sign up.

### [▶ Open the map](https://mini-taiwan-learning-project.itsmigu.com/)

The first load takes about 30 seconds. The interface is in Chinese.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/mini-taiwan-learning-project/issues)

[![Trains moving along Taipei's metro and rail lines](screenshots/taipei-trains.gif)](https://mini-taiwan-learning-project.itsmigu.com/)

## It started with one metro line

In December 2025, inspired by [Mini Tokyo 3D](https://github.com/nagix/mini-tokyo-3d), Migu put one Taipei metro line on a map to learn how it works. More lines followed, until the map covered Taiwan's main rail systems.

That idea later grew into [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse), which adds planes, ships, weather and much more. This project stays focused on trains.

## What runs on the map

| Area | Systems |
|---|---|
| Greater Taipei and Taoyuan | Taipei Metro, New Taipei Circular Line, Sanying Line, Taoyuan Airport MRT, Ankeng and Danhai light rail, Maokong Gondola |
| Taichung | Taichung Metro Green Line |
| Kaohsiung | Kaohsiung Metro Red and Orange Lines, Circular Light Rail |
| Across Taiwan | Taiwan High Speed Rail, Taiwan Railway main and branch lines |

## What you can do

- **Control time**: run the day at 1x to 300x speed, or drag the timeline to any time.
- **Pick a date**: high-speed rail and Taiwan Railway can show the timetable for a chosen day.
- **Follow a train**: pause, then select a train, and the map moves with it.
- **Switch between 2D and 3D**: in 3D, trains appear as blocks on the track.
- **Jump between cities**: Taipei, Taichung, Kaohsiung, Hualien and Taitung.
- **Choose lines**: show only the ones you want to see.
- **Change the look**: eight map styles, including satellite images and one that follows the time of day.

## Before you use it

- **Train positions are estimates.** We work them out from timetables, so they don't show delays or cancelled trains.
- **Some timetables are approximate.** For example, the Sanying Line uses trial-run intervals.
- Don't use this map to plan a trip. Check with the train operator.

## How it works

Each track is a line on the map, and each station has a position along that line. For every moment, the site looks up which two stations a train is between and places it on the track in proportion to the time passed.

- **Each rail system has its own engine.** Metro, high-speed rail, Taiwan Railway and light rail use different timetables, so each one has its own rules for finding a train. See the [`engines`](src/engines/) folder.
- **A loop has no last stop.** Kaohsiung's light rail starts and ends at the same station. We store that station twice, at the start and at the end of the line, so trains don't jump back.
- **Trains can meet on one track.** When two services on the Tamsui–Xinyi line are at the same place, the map moves them slightly apart so that you can see both.

To read more, see the [technical guide](docs/TECHNICAL.md) (in Chinese). It covers data formats, train animation and each rail system.

## Run it on your computer

You need [Node.js](https://nodejs.org) 22 or later and a [Mapbox access token](https://account.mapbox.com/access-tokens/).

1. Download the code and install packages.

   ```bash
   git clone --depth 1 https://github.com/ianlkl11234s/mini-taiwan-learning-project.git
   cd mini-taiwan-learning-project
   npm ci
   cp .env.example .env
   ```

2. Open `.env` and put your Mapbox token in `VITE_MAPBOX_TOKEN`.
3. Start the site, then open <http://localhost:5173>.

   ```bash
   npm run dev
   ```

Tracks and metro timetables are in this repository. Timetables for a chosen day come from a database that we don't share.

Built with React, TypeScript, Vite, Mapbox GL JS and Three.js.

## Thanks

- [Mini Tokyo 3D](https://github.com/nagix/mini-tokyo-3d) by nagix, for the inspiration.
- [TaipeiMetroTimeTable](https://github.com/ericyu/TaipeiMetroTimeTable) and TaipeiMetroRouteInfo by ericyu, for Taipei Metro timetables and routes.
- [TDX](https://tdx.transportdata.tw/), Taiwan's transport data service, for tracks, stations and timetables.

## License

The code uses the [MIT License](LICENSE). You are free to use and change it.

**The MIT License does not cover the data.** Each source sets its own terms.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
