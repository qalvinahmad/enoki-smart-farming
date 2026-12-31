<p align="center"><img src="assets/icon.png" width="140" alt="Enoki Smart Farming"></p>

<h1 align="center">Enoki Smart Farming</h1>

<p align="center">A mushroom farm dashboard for enoki, button and wood ear cultivation.<br>
<a href="https://enoki-smart-farming.vercel.app">Live web app</a> (use "Coba demo")</p>

<p align="center"><img src="promo.gif" width="300" alt="Walkthrough of the mobile web layout"></p>

## What it does

- Batches: growth stage, baglog count, substrate and harvest weight
- Rooms: status and latest temperature, humidity and CO₂
- Sensor history as a candlestick chart built from recorded readings
- Stock with minimum levels and total value
- Consumption log with food safety notes
- Reference profile per mushroom species

## Screenshots

Taken from the web demo. All values are sample data.

| | |
|---|---|
| ![Dashboard](assets/previews/preview-1.png) | ![Sensor](assets/previews/preview-2.png) |
| ![Batches](assets/previews/preview-3.png) | ![Rooms](assets/previews/preview-4.png) |
| ![Stock](assets/previews/preview-5.png) | ![Species profile](assets/previews/preview-6.png) |

[Promo video](assets/promo.mp4)

## Status

- Web: deployed. Accounts and records use Supabase with per-user row level security.
- Mobile (Expo): prototype with static data.
- No hardware integration yet: there is no live IoT stream.
- Interface language: Indonesian.

## Stack

React, Vite, Supabase, Expo / React Native, Turborepo, Vercel.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source

The source code is private.

![Private repository](assets/source/private-repo.png)
