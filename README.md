# poc-ai-monitor
A simulated drone posts events to an in-memory bus, and an AI module watches them. The **situation monitor** reads the events, estimates the state of the drone (GPS, command link, wind, battery, route…) with decision tables learned from simulated data, and opens, renames and closes **incidents** (a hijack, a GPS spoofing, wind beyond the limit, a silent source…) with the evidence that decided each one. The web shows the drone moving, the events and the incidents, and lets the user look at the rules behind every piece of evidence.

The decision tables are frozen (their hash is checked at start-up); what each state *means* as an incident, when it opens and closes, and how severe it is, is a written policy (`ai-module-py/src/ai_module/situation/policy.yaml`). An **LLM assistant** (a local vLLM server) writes the text around the incidents: an interpretation of each update, a hypothesis when the cause is undetermined, the chats, the mission report and, for the instructor, a translator of wind orders and a debriefing. It decides nothing about an incident: its text is marked as its own and every output is checked before it is published.

## Installation and quick start

### Requirements
- Linux or WSL 2 (tested on Ubuntu 24.04), Python 3.12 and [`uv`](https://docs.astral.sh/uv/) 0.13.x.
- Node 24 and `pnpm` 12 (only for the web).
- Only for the LLM assistant: tested on an NVIDIA GPU with 24 GB (the default profile serves `Qwen/Qwen3-14B-AWQ` with `--max-model-len 32768`), a vLLM install at `~/vllm/bin/vllm` (or `VLLM_BIN`) and the model already in the Hugging Face cache (nothing is downloaded: `HF_HUB_OFFLINE=1`). Without them everything else works, with `--no-llm`.

Everything listens on `127.0.0.1`. There is nothing to install by hand: the first `uv run --project <folder>` creates the environment of that project (`platform/` and `ai-module-py/`; `contracts/python` is a local dependency of both) and `pnpm install` does the same for the web. `runs/` already holds the output of the generator for every scenario in `scenarios/`.

### Platform
The simulator: it plays a scenario and serves the REST API (`/api/v1`), the WebSocket (`/ws`) and the bus the other processes connect to. It listens on port 8100 (`POC_PLATFORM_PORT` or `--port` to change it).
```
uv run --project platform python -m platform_app.app
```

### AI module
**Situation monitor** (no LLM): reads the events from the platform and opens, renames and closes incidents. Start it before pressing Start in the web (or press Reset): it takes the plan of the mission from the bus.
```
uv run --project ai-module-py python -m ai_module.situation --platform http://127.0.0.1:8100
```

**LLM assistant** (needs a GPU): the student's assistant (interpretations, hypotheses, chats, report) and the instructor's (wind-order translator, chat, debriefing). They need a local vLLM server on port 8000 and check at start-up that it serves the model of `agent-assets/assistant.yaml`.
```
tools/vllm/serve.sh start        # vLLM with the `actual` profile; `stop` shuts it down
uv run --project ai-module-py python -m ai_module.assistant  --platform http://127.0.0.1:8100
uv run --project ai-module-py python -m ai_module.instructor --platform http://127.0.0.1:8100
```

### Web
The interface: the drone moving, the events, the incidents and the chats. It listens on port 3000 (`WEB_PORT` to change it) and expects the platform on port 8100; if it is elsewhere, set `NEXT_PUBLIC_PLATFORM_URL` (it is fixed when the web starts or is built).
```
cd web && pnpm install && pnpm dev
```

### Whole demo with one command
Starts the platform, the situation monitor and, unless `--no-llm` is given, the assistant processes, plays a scenario and prints every incident revision (about 36 s for `demo` at 16×). `--speed` accepts 0.5, 1, 2, 4, 8 or 16. If vLLM does not answer, it says so and goes on with the monitor only.
```
uv run --project platform python -m platform_app.run --scenario demo --speed 16 --no-llm
uv run --project platform python -m platform_app.run --scenario demo --tables handwritten --no-llm   # the hand-written tables
```

### Changing the ports
| What | How |
|---|---|
| Platform (8100) | `POC_PLATFORM_PORT` (and `POC_PLATFORM_HOST`) or `--port`/`--host`; the AI processes take `--platform http://127.0.0.1:<port>` |
| Web (3000) | `WEB_PORT`, plus `NEXT_PUBLIC_PLATFORM_URL=http://127.0.0.1:<platform port>` if the platform moved |

### Simulator API
Besides the WebSocket, the platform serves a versioned REST API (`/api/v1`) that exposes the simulator as an external exercise platform: data per asset (`d1`, `radar-1`, `meteo-1`, `gcs-1`) in its own JSON format, a live stream (Server-Sent Events) that can be resumed, exercise control and instructor injects. The web and the AI processes keep using the WebSocket. Guide, examples and OpenAPI: `contracts/api/`.

With the platform running, open `http://127.0.0.1:8100/api/v1/docs` (interactive documentation; `/api/v1/openapi.json` is the raw OpenAPI). The inventory is empty until a scenario is loaded:

```
API=http://127.0.0.1:8100/api/v1
curl -X POST $API/exercise/load -H 'Content-Type: application/json' -d '{"scenario":"demo"}'
curl -X POST $API/exercise/play
curl $API/assets                                 # the four assets with their configuration
curl "$API/assets/d1/messages?since=-1&limit=5"  # history of an asset, paged by seq
curl -N $API/assets/meteo-1/stream               # live stream of an asset (Ctrl-C to stop)
curl -N -H 'Last-Event-ID: 2' $API/assets/meteo-1/stream   # resume: repeats seq > 2, then goes live
```

A reference consumer prints the streams as JSON Lines (it waits for a scenario and reconnects by itself): `python tools/sim_api/consume.py --all` (add `--as-bus` to rebuild the bus events). Host and port: `--host`/`--port` or `POC_PLATFORM_HOST`/`POC_PLATFORM_PORT`; the web reads `NEXT_PUBLIC_PLATFORM_URL` when it is built.

### Options of the monitor
- `--tables learned|handwritten`: the frozen learned tables (default) or the hand-written ones, only to compare them.
- `--no-llm` (`platform_app.run`): do not start the assistant. Its prompts are frozen (`agent-assets/prompts_freeze.json`) and its model is `agent-assets/assistant.yaml` (or `POC_LLM_MODEL`).

### Calibration and training
`tools/situation/calibrate.py` chooses the tracker parameters (k and m) and measures the incidents per type on the simulated variants; `tools/training/` generates the variants, trains the tables and freezes them.

### Model profiles
`model-profiles/<name>.yaml` describe a local vLLM server (`tools/vllm/serve.sh start <profile>`; only its `server` section is read: model, tool-call parser, reasoning parser, length, extra arguments, environment). `actual` serves the default model (`Qwen/Qwen3-14B-AWQ`); a profile for another model is copied there and started the same way.
