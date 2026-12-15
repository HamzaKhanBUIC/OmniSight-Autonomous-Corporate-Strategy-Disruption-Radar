# OmniSight

> A competitor-research dashboard: enter a company name (and optionally an audio clip) and it combines Bright Data search results, a Speechmatics transcript and an LLM summary into one battlecard, to replace hours of manual competitor research.

**Status:** Hackathon prototype — lablab.ai "Web Data UNLOCKED" hackathon (2,310 participants) · 2nd place, Speechmatics track. Security hardening and automated tests merged via [PR #1](https://github.com/HamzaKhanBUIC/OmniSight-Autonomous-Corporate-Strategy-Disruption-Radar/pull/1) (Oct 28, 2026); CI is green on `main`.
**Demo:** [▶ Demo video](https://youtu.be/03Q0IVpRBAA)

---

## Architecture & Workflow

The server is a Python standard-library `http.server` (not FastAPI). Each scan starts `agent_runtime.py` as a subprocess; the page polls for its output.

```mermaid
sequenceDiagram
    autonumber
    participant UI as web/index.html
    participant S as server.py (http.server)
    participant A as agent_runtime.py (subprocess)
    participant BD as Bright Data (SERP + Web Unlocker)
    participant SM as Speechmatics (batch)
    participant LLM as Groq Llama 3.3 70B / Gemini 2.5 Flash Lite
    participant C as Cognee

    UI->>S: POST /api/run {target, optional audio}
    S->>A: start subprocess
    A->>BD: 3 SERP queries run concurrently
    A->>BD: Web Unlocker scrape
    A->>SM: audio transcription, after scraping (optional)
    A->>LLM: build JSON battlecard
    A->>C: store entities
    A-->>S: web/data/latest_battlecard.json, status.txt
    UI->>S: poll data files, render radar + battlecard
```

## Key Features

- **Search signals:** pricing, hiring and sentiment queries through Bright Data's SERP API, plus one Web Unlocker scrape (`agent_runtime.py`).
- **Audio transcript:** Speechmatics batch transcription with speaker diarization, in live mode only. YouTube links are downloaded with `yt-dlp`.
- **LLM battlecard:** Groq (Llama 3.3 70B) first, Gemini 2.5 Flash Lite as fallback, both through the OpenAI SDK, returning JSON.
- **Graph memory:** entities are stored with Cognee (local).
- **Dashboard:** vanilla JS, Tailwind (CDN) and Chart.js; the radar axes are Pricing, Performance, Features, Mobile and Support.

## Quickstart & Installation

### Prerequisites
- Python 3.12 (the version pinned in `render.yaml`)
- API keys: Groq or Gemini; Bright Data; Speechmatics (audio only)

### Setup
```bash
git clone https://github.com/HamzaKhanBUIC/OmniSight-Autonomous-Corporate-Strategy-Disruption-Radar.git
cd OmniSight-Autonomous-Corporate-Strategy-Disruption-Radar
pip install -r requirements.txt
```
Create a `.env` in the repo root (see Configuration), then:
```bash
python server.py
```
Open http://localhost:8000.

Note: `pip install` was not completed in the audit environment (disk full while fetching a `cognee` dependency), and all requirements are unpinned.

## Configuration & Environment

Copy [`.env.example`](.env.example) to `.env` and fill in your keys (loaded by `agent_runtime.py`). TLS verification is always enabled; set `SSL_CERT_FILE` if behind a TLS-intercepting proxy.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `GROQ_API_KEY` | none | Groq API key (`GROK_API_KEY` is still accepted as a fallback alias) |
| `GEMINI_API_KEY` | none | Gemini key; fallback LLM and Cognee embeddings |
| `BRIGHT_DATA_API_KEY` | none | Bright Data. If missing, the agent runs in simulation mode |
| `BRIGHT_DATA_SERP_ZONE` | `serp_api1` | Bright Data SERP zone |
| `BRIGHT_DATA_UNLOCKER_ZONE` | `web_unlocker1` | Bright Data Web Unlocker zone |
| `SPEECHMATICS_API_KEY` | none | Audio transcription; skipped if unset |
| `SSL_CERT_FILE` | none | Optional PEM CA bundle path for corporate/antivirus TLS proxies |
| `HOST` | `127.0.0.1` | Bind address for `server.py` (set `0.0.0.0` only in managed deployments) |
| `PORT` | `8000` | HTTP port |
| `AUDIO_MAX_MB` | `50` | Maximum audio upload/download size in MB |
| `AUDIO_DIR` | `./temp_audio` | Directory where uploaded/downloaded audio is confined (outside `web/`) |

## Testing & Verification

```bash
pip install pytest httpx bandit
pytest -q
bandit -q -r . -x ./tests
```

- **Automated test suite (`tests/`):** **72 tests** across 3 files (green in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) on `main`):
  - [`tests/test_security_utils.py`](tests/test_security_utils.py) (56 tests): SSRF URL validation, internal/metadata/IPv6 DNS blocking, IP-pinned `httpx` downloads (`MockTransport`), redirect revalidation, size limits, safe upload names, and `confined_path` containment.
  - [`tests/test_server.py`](tests/test_server.py) (11 tests): `/api/run` JSON validation, unsafe `audio_url` rejection, confined upload path checks, `--` CLI argument guard, `413` oversized body rejection, and default `127.0.0.1` binding (with `subprocess.Popen` mocked).
  - [`tests/test_frontend_escaping.py`](tests/test_frontend_escaping.py) (5 tests): `escapeHtml()` behavior (`node`-assisted when `node` is installed) and escaping checks across `web/index.html` templates.
- **Static security check:** `bandit -q -r . -x ./tests` passes in CI.
- **Manual scripts:** `scratch/test_cognee.py` and `scratch/test_gemini.py` are manual scripts requiring real API keys.

## Architectural Decisions & Trade-offs

- **Standard-library server plus subprocess:** no web framework to install; one scan at a time, with no job isolation (all scans share the same output files).
- **Groq first, Gemini fallback:** a second provider is used when the Groq call fails or is not configured.
- **Static frontend:** one HTML file, no build step.

## Limitations & Roadmap

- **Phase 1 security hardening merged ([PR #1](https://github.com/HamzaKhanBUIC/OmniSight-Autonomous-Corporate-Strategy-Disruption-Radar/pull/1), Oct 28, 2026):** Restored `system_instructions.txt`, added DNS/IP-pinned SSRF checks for `audio_url`, sanitized and confined audio uploads to `AUDIO_DIR` (`./temp_audio` outside `web/`), escaped scan fields before `innerHTML` rendering, re-enabled TLS verification, defaulted `server.py` to `127.0.0.1`, and added `pytest` + `bandit` CI.
- **Simulation mode invents indicators when API keys are omitted.** Without `BRIGHT_DATA_API_KEY` (or with placeholder values), `agent_runtime.py` enables Simulation Mode (`"SIMULATION MODE ACTIVE"`) and prompts the LLM to synthesize plausible indicators rather than live web findings.
- **Only the three SERP queries run concurrently.** Web Unlocker scraping runs before optional Speechmatics audio transcription.
- **No authentication or rate limit** on `/api/run`, and one shared job slot (`web/data/latest_battlecard.json`, `web/data/status.txt`). `SimpleHTTPRequestHandler` serves `web/` static files and directory listings (and tracked sample artifacts remain in `web/temp_audio/` and `web/data/`).
- **Memory & unpinned dependencies:** `requirements.txt` pins minimum/unbounded versions; audio processing plus local Cognee embeddings need ~1 GB of RAM and crashed on Render's 512 MB free tier ([`lablab_submission.md`](lablab_submission.md)).
- **Not verified end-to-end with live keys:** CI verifies the 72 unit/handler tests (with `subprocess.Popen` and `httpx.MockTransport` mocked) and `bandit`; a full live run with Bright Data, Speechmatics, and Cognee credentials is not covered by CI.

## License

MIT. See [LICENSE](LICENSE).
