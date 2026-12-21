# Night & Long Exposure Shoot Planner · ARA 3535

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans a night frames session: total time with buffer, frames per setup and shooting pace.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans a night frames session: total time with buffer, frames per setup and shooting pace. The demo is offline and deterministic: same input, same output, every time.

- Plan setups, not just frames: changing light and place eats the clock.
- The buffer is for the shot you did not expect; protect it.
- Frames per hour tells you if the plan is calm or frantic.
- End the session list with one frame made only for you.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:35350> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Frames planned** = `40.0`
- **Setups / scenes** = `6.0`
- **Minutes per setup** = `20.0`
- **Buffer (%)** = `30.0`

Outputs:

- **Session minutes (with buffer)**: `156.0`
- **Frames per setup**: `6.67`
- **Buffer minutes**: `36.0`
- **Frames per hour**: `15.38`

```console
$ ./bin/ara3535 demo
Night & Long Exposure Shoot Planner
{"agent": "ara3535", "name": "Night & Long Exposure Shoot Planner", "inputs": [40.0, 6.0, 20.0, 30.0], "result": [156.0, 6.67, 36.0, 15.38]}
$ ./bin/ara3535 calculate 40.0 6.0 20.0 30.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3535","port":35350}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a light meter: exposure math is exact for the model (EV, stops, equivalent pairs), but real scenes, metering and taste decide the frame. Storage and print figures are estimates - verify backups and test prints. Your photos never leave this machine.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
