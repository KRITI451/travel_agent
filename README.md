<h1 align="center">TravelBrain</h1>

<p align="center">
  A multi-agent AI travel planner built with LangGraph, FastAPI and MCP.<br>
  Describe a trip in plain English and get flights, hotels, weather and a day-by-day itinerary.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11-blue.svg" alt="Python 3.11">
  <img src="https://img.shields.io/badge/FastAPI-009688.svg" alt="FastAPI">
  <img src="https://img.shields.io/badge/LangGraph-multi--agent-8b5cf6.svg" alt="LangGraph">
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue.svg" alt="License">
</p>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running with Docker](#running-with-docker)
- [Deployment](#deployment)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## About

Planning a trip usually means juggling separate tabs for flights, hotels and weather, then stitching it all into a schedule. TravelBrain collapses that into one conversation.

You type something like:

> Plan a 10 day Europe trip from India in April, mid-range budget

and a pipeline of specialised AI agents researches each part of the trip, then combines the results into a single plan.

## Features

| | |
|---|---|
| ✈️ **Flights** | Likely airports, airlines on the route, typical duration and fare range |
| 🏨 **Hotels** | Accommodation options found through live web search |
| 🌤️ **Weather** | Current conditions and short-term forecast for the destination |
| 🗺️ **Itinerary** | A day-by-day plan that uses the results above |
| 💰 **Budget** | An estimated cost breakdown |
| 💾 **Saved trips** | Conversations are checkpointed in PostgreSQL |
| ⚡ **Caching** | Optional Redis cache with a separate TTL per data source |
| 🔑 **Bring your own keys** | API keys can be entered in the UI and are held in server memory only |
| 🌗 **UI extras** | Tabbed results, copy / Markdown download / print, light and dark mode |

## How It Works

Five agents run in sequence over a shared LangGraph state:

```mermaid
flowchart LR
    A[User query] --> B[Flight agent]
    B --> C[Hotel agent]
    C --> D[Weather agent]
    D --> E[Itinerary agent]
    E --> F[Final agent]
    F --> G[Formatted plan]
```

| Agent | Data source | What it does |
|---|---|---|
| Flight | AviationStack MCP server (stdio) | Reads airport and airline reference data, then asks the LLM for route guidance |
| Hotel | Tavily MCP server (HTTP) | Searches the web for hotels matching the query |
| Weather | Custom OpenWeather MCP server (stdio) | Extracts the destination with the LLM, then fetches current weather and forecast |
| Itinerary | LLM | Builds a practical, budget-aware day-by-day plan from the three results |
| Final | LLM | Formats everything into the answer shown to the user |

State is checkpointed to PostgreSQL per `thread_id`, and reference lookups (airports, airlines, weather, hotels, destination extraction) are cached in Redis when it is configured.

## Tech Stack

- **Orchestration:** LangGraph, LangChain
- **LLM:** Groq (default model `openai/gpt-oss-20b`)
- **Tools:** Model Context Protocol via `langchain-mcp-adapters`, with Tavily, AviationStack and a custom OpenWeather server
- **Backend:** FastAPI, Uvicorn
- **Persistence:** PostgreSQL (LangGraph checkpointer), Redis (optional cache)
- **Frontend:** Vanilla JavaScript, HTML and CSS served by FastAPI
- **Packaging and deployment:** uv, Docker, Docker Compose, Render, Vercel

## Project Structure

```
.
├── app.py                    # FastAPI app and routes
├── src/
│   ├── agents/               # flight, hotel, weather, itinerary, final agents + prompts
│   ├── graph/                # LangGraph wiring, state, runner
│   ├── mcp_servers/          # MCP client config, local/remote tools, weather server
│   ├── clients/              # LLM, Postgres checkpointer, Redis cache
│   ├── config/               # settings and per-session credentials
│   ├── api/                  # session store and credential validation
│   └── utils/                # async helpers
├── frontend/
│   ├── templates/index.html
│   └── static/               # css and js
├── Dockerfile
├── docker-compose.yml
├── vercel.json
├── pyproject.toml
└── .env.example
```

## Getting Started

### Prerequisites

- **Python 3.11**
- **[uv](https://docs.astral.sh/uv/)** for dependency management
- **A PostgreSQL database** (a free Render or Neon instance works)
- **API keys** (all have free tiers):
  - [Groq](https://console.groq.com/)
  - [Tavily](https://tavily.com/)
  - [AviationStack](https://aviationstack.com/)
  - [OpenWeather](https://openweathermap.org/api)
- **Redis** (optional, only needed for caching)

### Installation

```bash
git clone https://github.com/KRITI451/travel_agent.git
cd travel_agent
uv sync
```

Copy the example environment file and fill in your keys:

```bash
cp .env.example .env
```

```dotenv
# Required
GROQ_API_KEY=your_groq_key
DATABASE_URL=postgresql://user:password@host:5432/dbname

# Service keys
TAVILY_API_KEY=your_tavily_key
AVIATIONSTACK_API_KEY=your_aviationstack_key
OPENWEATHER_API_KEY=your_openweather_key

# Optional
GROQ_MODEL=openai/gpt-oss-20b
REDIS_URL=redis://localhost:6379/0
```

`.env` is git-ignored. Never commit real keys.

### Run

```bash
uv run python app.py
```

Open <http://127.0.0.1:8000>. A green **API connected** dot in the sidebar means the server has its required keys.

## Running with Docker

```bash
cp .env.example .env      # fill in your keys
docker compose up --build
```

This starts the app and a Redis cache. The app is available at <http://localhost:8000>.

To also run a local PostgreSQL instead of a hosted one:

```bash
docker compose --profile local-db up --build
```

and set:

```dotenv
DATABASE_URL=postgresql://travelbrain:travelbrain@postgres:5432/travelbrain?sslmode=disable
```

## Deployment

### Option A: everything on Render (simplest)

1. Push the repo to GitHub.
2. Create a **PostgreSQL** database on Render and copy its external URL.
3. (Optional) Create a **Key Value** (Redis) instance and copy its internal URL.
4. Create a **Web Service**, choose **Docker**, and select the repo.
5. Add the environment variables: `GROQ_API_KEY`, `TAVILY_API_KEY`, `AVIATIONSTACK_API_KEY`, `OPENWEATHER_API_KEY`, `DATABASE_URL`, optionally `REDIS_URL`, and `RELOAD=false`.
6. Set the health check path to `/health` and deploy.

### Option B: Render backend + Vercel frontend

1. Deploy the backend as in Option A.
2. In `vercel.json`, replace the Render URL in both rewrites with your own service URL.
3. Import the repo into Vercel. The build command (`bash scripts/build-frontend.sh`) and output directory (`dist`) are already configured.

Vercel proxies `/api/*` and `/health` to Render, so the browser sees a single origin and no CORS setup is needed.

> **Note:** on free tiers, Render services sleep when idle and the first request can take up to a minute. Open the app before a demo.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Serves the web UI |
| `POST` | `/api/travel` | Plans a trip. Body: `{ "message": "...", "thread_id": "optional" }` |
| `GET` | `/api/config` | Which credentials are configured (never returns secrets) |
| `POST` | `/api/config` | Stores a Groq key and/or database URL for this browser session |
| `DELETE` | `/api/config` | Clears session credentials and falls back to `.env` |
| `GET` / `HEAD` | `/health` | Liveness, credential readiness and cache status |

Example:

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message": "5 day trip to Rome in September for two people"}'
```

The response includes `thread_id`, `answer`, `flight_results`, `hotel_results`, `weather_results`, `itinerary` and `llm_calls`.

## Configuration

| Variable | Required | Purpose |
|---|:---:|---|
| `GROQ_API_KEY` | ✅ | LLM access |
| `DATABASE_URL` | ✅ | PostgreSQL for LangGraph checkpoints |
| `TAVILY_API_KEY` | ✅ | Hotel search |
| `AVIATIONSTACK_API_KEY` | ✅ | Airport and airline data |
| `OPENWEATHER_API_KEY` | ✅ | Weather and forecast |
| `GROQ_MODEL` | ❌ | Override the default model |
| `REDIS_URL` | ❌ | Enables caching when set |
| `CACHE_ENABLED` | ❌ | Set to `false` to turn caching off |
| `CACHE_TTL_*` | ❌ | Per-source cache lifetimes in seconds (airports, airlines, hotels, weather, forecast, destination) |
| `AIRPORT_DATA_CHAR_LIMIT`, `AIRLINE_DATA_CHAR_LIMIT`, `HOTEL_DATA_CHAR_LIMIT` | ❌ | Caps on how much tool output goes into a prompt |
| `CORS_ORIGINS` | ❌ | Only needed if the frontend is on a different origin |
| `HOST`, `PORT`, `RELOAD` | ❌ | Server settings |

## Troubleshooting

<details>
<summary><b>Error 413 / "Request too large ... tokens per minute"</b></summary>

Groq's free tier limits tokens per minute. Lower the `*_DATA_CHAR_LIMIT` values in `.env`, wait a minute between runs, switch `GROQ_MODEL`, or upgrade your Groq tier.
</details>

<details>
<summary><b>"model does not exist"</b></summary>

Providers retire models. List the ones your key can use and set one as `GROQ_MODEL`:

```bash
curl -s https://api.groq.com/openai/v1/models -H "Authorization: Bearer $GROQ_API_KEY"
```
</details>

<details>
<summary><b>"DATABASE_URL is missing"</b></summary>

The app needs PostgreSQL to save trips. Add a connection string to `.env`.
</details>

<details>
<summary><b>"Flight information unavailable"</b></summary>

The AviationStack MCP server runs through `uvx`. Check that `uv` is installed, `AVIATIONSTACK_API_KEY` is set, and the machine has internet access. The first run downloads the server and is slower.
</details>

<details>
<summary><b>Plans take a long time</b></summary>

30 to 90 seconds is normal: several agents make live data and LLM calls in sequence.
</details>

## Known Limitations

- Flight output is LLM guidance based on airport and airline reference data, **not live fares or schedules**.
- Weather covers current conditions and the next few hours, not the forecast for your travel dates.
- Agents run one after another, so planning is slower than it needs to be.
- Free-tier API limits (especially Groq tokens per minute) can interrupt long requests.

## Roadmap

- [ ] Run the flight, hotel and weather agents in parallel
- [ ] Use saved conversation history for follow-up questions
- [ ] Forecast for the actual travel dates
- [ ] Live flight pricing
- [ ] Automated tests
- [ ] Friendly handling of rate-limit errors

## Contributing

1. Fork the repository and create a branch: `git checkout -b feature/your-feature`
2. Make a focused change and check the app still runs end to end
3. Commit with a clear message and open a pull request describing what changed and why

Never commit `.env` or any API keys.

## License

Distributed under the **GPL-3.0** license. See [LICENSE](LICENSE) for details.

## Acknowledgements

- [Groq](https://groq.com/) for fast LLM inference
- [Tavily](https://tavily.com/), [AviationStack](https://aviationstack.com/) and [OpenWeather](https://openweathermap.org/) for live travel data
- [LangGraph](https://langchain-ai.github.io/langgraph/) and the [Model Context Protocol](https://modelcontextprotocol.io/)
<!-- If this project is based on another repository, credit it here, e.g.:
- Originally based on [TravelBrain](https://github.com/KalyanM45/TravelBrain-Multi-Agent-AI-Travel-Planner) by KalyanM45
-->
