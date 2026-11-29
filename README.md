# GATE RUSH — 3D Crowd Runner

A 3D arcade runner built with Three.js. Run forward automatically, steer between three lanes, choose bonus gates, collect coins and avoid obstacles.

## Run locally

The game is a single static page. Because it uses JavaScript modules, start a local web server instead of opening the file directly:

- In VS Code, install **Live Server**, right-click `index.html`, then choose **Open with Live Server**.
- Or run `python -m http.server 8000` in this folder and open `http://localhost:8000`.

Three.js is loaded from jsDelivr, so an internet connection is required.

## Controls

- **A / D** or **← / →** — switch lanes
- **Swipe left / right** — mobile controls
- **Pause** — pause button or Escape

## Gameplay

- Green gates add runners, blue gates multiply the crowd, red gates subtract runners.
- Collect floating coins and avoid red road blocks.
- Reach the 3D finish arch with as many runners as possible.
- Best crowd and coin balance are saved locally in the browser.

## Status

This is a playable browser prototype with procedural 3D characters and scenery. Yandex Games SDK, rewarded ads, cloud saves and a shared online leaderboard are not integrated yet.
