# Oral History Chronicler · ARA 5722

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5722/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5722/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Oral History Chronicler logo">

**oral history chronicler with timeline, milestones, notes and retrospective.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

oral history chronicler with timeline, milestones, notes and retrospective. The demo is offline and deterministic: same input, same output, every time.

- Write the archive log while it is warm: what was identified, what stayed doubtful, and the note you will thank yourself for next year.
- Oral history begins with consent and a quiet room: ask open questions, let silence work, and archive the recording with its transcript.
- Progress is information, not pressure: a slower archive week is data for the plan, and care with fragile originals comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your archive, names, dates or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:57220> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Memories to record (oral history interviews)** = `32.0`
- **Already recorded** = `8.0`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `10.0`

Outputs:

- **Still to record**: `24.0`
- **Needed per week**: `2.4`
- **Projected recorded**: `32.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5722 demo
Oral History Chronicler
{"agent": "ara5722", "name": "Oral History Chronicler", "inputs": [32.0, 8.0, 3.0, 10.0], "result": [24.0, 2.4, 32.0, 25.0]}
$ ./bin/ara5722 calculate 32.0 8.0 3.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5722","port":57220}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your archive, names and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Personal and family archives stay only on this device: names, dates, scans and notes are never uploaded. Share only what is yours to share, with consent from living people named. Oral history begins with consent and a quiet room: ask open questions, let silence work, and archive the recording with its transcript.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (57xx · Memory, Archives & Digital Preservation).
