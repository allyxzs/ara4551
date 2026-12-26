# Kids' Analog Games Organizer · ARA 4551

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4551/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4551/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Kids' Analog Games Organizer logo">

**kids' analog games organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

kids' analog games organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything in its box: label shelves and bags once, and setup stops eating the first half hour of game night.
- Kids learn rules by touching pieces: short rounds, big pieces, and let them teach the game back to you.
- Progress is information, not pressure: a slower week is data for the plan, and the table is for people first.
- Everything stays on this device: export a local JSON backup you control; nothing about your games or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:45510> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (kids' game sessions)** = `16.0`
- **Already organized** = `4.0`
- **Organized per week** = `2.0`
- **Weeks available** = `6.0`

Outputs:

- **Still to organize**: `12.0`
- **Needed per week**: `2.0`
- **Projected organized**: `16.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4551 demo
Kids' Analog Games Organizer
{"agent": "ara4551", "name": "Kids' Analog Games Organizer", "inputs": [16.0, 4.0, 2.0, 6.0], "result": [12.0, 2.0, 16.0, 25.0]}
$ ./bin/ara4551 calculate 16.0 4.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4551","port":45510}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your game data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no betting and no real money, no accounts and no tracking. Dice and luck content teaches probability only and never recommends a wager. Kids learn rules by touching pieces: short rounds, big pieces, and let them teach the game back to you.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (45xx · Board Games, RPG & Analog Games).
