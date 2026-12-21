# WNI Simulator Web

The web version of the satirical board game **WNI Simulator**, built as a freelance project for **Hecticholic**, the maker of the original board game. Two to six people play on one screen: buy land, build houses on payday, draw Fate and Disaster cards, and hold out as long as you can. The state always comes first; players fight for second place.

**Demo:** https://wni-game.vercel.app

![Promo](assets/promo.gif)

> This repository is a showcase only. The source code lives in a private repository owned by the developer and the client.

## Features

- 2–6 players taking turns on one device (hotseat), on a laptop or a phone, with an optional webcam photo for each player.
- A 40-square pentagon board: cities to buy, bribes, traffic fines, tolls, prison and payday squares.
- 35 Fate cards and 20 Disaster cards, including a stopwatch card that only enters after every player has gone round twice.
- 3D dice, pawns that hop square by square, a camera that follows the pawn, flipping cards, screen shake on disasters, turn banners and confetti on payday.
- Original sound effects and background music (switching to a tenser track in the endgame), which can be muted at any time.
- Salary every lap, house building, rent, tolls, and a bankruptcy flow that moves straight on to the next turn.
- An "End and count points" button to finish early and decide the winner on points.
- A leaderboard (points, wealth, win rate) stored in Supabase, or in the browser when offline.
- The game engine is tested by simulating thousands of random games: no stuck turns, negative balances or positions off the board.

## Preview

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshots

The interface is in Indonesian.

| Home | Board | Buying land |
|---|---|---|
| ![](assets/screenshots/d-1-home.png) | ![](assets/screenshots/d-2-board.png) | ![](assets/screenshots/d-3-buy.png) |
| **Disaster** | **Payday** | **Mid-game** |
| ![](assets/screenshots/d-4-musibah.png) | ![](assets/screenshots/d-5-payday.png) | ![](assets/screenshots/d-6-mid.png) |
| **Game over** | **Leaderboard** | |
| ![](assets/screenshots/d-7-gameover.png) | ![](assets/screenshots/d-8-leaderboard.png) | |

| **3D dice** | **Camera following the pawn** | |
| ![](assets/screenshots/d-9-dadu.png) | ![](assets/screenshots/d-10-kamera.png) | |
| **Fate card** | **Disaster card** | **Disaster tiers (phone)** |
| ![](assets/screenshots/d-11-takdir.png) | ![](assets/screenshots/d-12-musibah.png) | ![](assets/screenshots/m-4-musibah.png) |

| Phone: home | Phone: board | Phone: controls |
|---|---|---|
| ![](assets/screenshots/m-1-home.png) | ![](assets/screenshots/m-2-board.png) | ![](assets/screenshots/m-3-controls.png) |

Player names and scores in the screenshots come from test games, not user data.

## Built with

React 19, TypeScript, TanStack Start (Vite + Nitro), Tailwind CSS 4, Supabase (leaderboard and player photos), Vercel.

## Status

Version 1.1, deployed and still being developed with the client. Online multiplayer across devices is planned.

## Credits

The concept, rules and name of WNI Simulator belong to Hecticholic. The web version was built by Alvin Ahmad. Keyboard click sound: "Banana Split Stock" by Akira (GPL-3.0).
