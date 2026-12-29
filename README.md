# Fantasy Assistant

A personal, non-commercial assistant for my own fantasy basketball team.

## What it does

- Reads my league's rosters, matchups, standings and player stats.
- Forecasts the weekly matchup with its own projection model.
- Suggests lineups, streaming pickups and waiver moves.
- Recommends only: every change in the league is made by me, by hand.

## Example screens

Mockup with sample data (fictional league and players). The interface is in German.

| Today | Roster | Matchup |
|---|---|---|
| ![Today: suggested move and matchup forecast](images/heute.png) | ![Roster: lineup with own forecast and ESPN value](images/kader.png) | ![Matchup: weekly score and forecast](images/matchup.png) |

## How it uses the Yahoo Fantasy Sports API

- **Read-only** access (scope `fspt-r`).
- Only my own leagues and my own team.
- Used by one person (me). No public users, no ads, no payments.
- Data is stored locally on my own computer, never shared or sold.
- Login data is stored encrypted and is never logged.

## Tech

Python (FastAPI) backend, PostgreSQL, Next.js web interface, running locally in Docker.

## Status

Private hobby project, in active development. The source code is kept private.
