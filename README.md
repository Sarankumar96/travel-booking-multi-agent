# ✈️ AI Travel Booking System

Plan a trip with a little help from a team of AI agents. This Streamlit app gathers flight information and hotel search results, turns them into a day-by-day itinerary, and presents a consolidated travel plan you can download as Markdown.

> **Note:** This project generates travel research and suggestions. It does not book flights or hotels. Verify prices, availability, schedules, and travel requirements with the relevant providers before making plans.

## What it does

- Accepts a natural-language travel request, such as “Plan a 7-day Japan trip under ₹2 lakh”.
- Runs four LangGraph agents in sequence: flight search, hotel search, itinerary creation, and final response.
- Uses AviationStack for flight data and Tavily for web search results about hotels.
- Uses a Groq-hosted language model to create the itinerary and combine the research.
- Saves conversation checkpoints in PostgreSQL using the supplied thread or user ID.
- Displays agent results in a Streamlit interface and saves each generated plan under `app/travel_plans/`; the plan can also be downloaded.

## How the workflow fits together

```mermaid
flowchart LR
    U[Your trip request] --> F[Flight agent<br/>AviationStack]
    F --> H[Hotel agent<br/>Tavily]
    H --> I[Itinerary agent<br/>Groq LLM]
    I --> R[Final agent<br/>Groq LLM]
    R --> O[Streamlit result<br/>Downloadable Markdown]
    F -. checkpoints .-> P[(PostgreSQL)]
    H -. checkpoints .-> P
    I -. checkpoints .-> P
    R -. checkpoints .-> P
```

## Requirements

- Python 3.10 or later
- PostgreSQL database that is reachable from the machine running the app
- API credentials for Groq, Tavily, and AviationStack

## Setup

### 1. Get the code and create a virtual environment

```bash
git clone <your-repository-url>
cd Travel-Booking-Multi-Agent-App
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root (next to `requirements.txt`) and add your own credentials:

```dotenv
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=postgresql://username:password@localhost:5432/travel_planner
```

The PostgreSQL database must already exist, and the configured user must be able to create/use the tables required by LangGraph's PostgreSQL checkpointer. Keep `.env` private; never commit real API keys or database passwords.

## Run the app

From the project root, start Streamlit with:

```bash
python -m streamlit run app/frontend.py
```

Streamlit prints a local URL in the terminal (usually `http://localhost:8501`). Open it in a browser, describe a trip, and select **Generate My Travel Plan**. You can use the sidebar user ID to keep requests associated with the same checkpoint thread.

## Example requests

- `Plan a 5-day trip to Paris with a mid-range hotel and museums`
- `Suggest a 7-day Japan trip under ₹2 lakh including flights`
- `Plan a relaxing 4-day Bali getaway for two`

More specific requests (origin, dates, budget, traveler count, and interests) help the agents produce more relevant suggestions.

## Project structure

```text
.
├── app/
│   ├── frontend.py              # Streamlit UI and plan export
│   ├── main.py                  # Agent definitions and LangGraph setup
│   ├── graph/
│   │   ├── nodes.py             # (Reserved for graph node logic)
│   │   ├── state.py             # (Reserved for graph state definitions)
│   │   └── workflow.py          # (Reserved for workflow construction)
│   ├── tools/
│   │   ├── flight_tool.py       # AviationStack flight lookup
│   │   └── tavily_tool.py       # Tavily web search
│   └── travel_plans/            # Generated Markdown travel plans
├── requirements.txt
└── README.md
```

The current workflow and its agent functions are implemented in `app/main.py`; the `app/graph/` modules are present but are not currently used by that entry point.

## Current data and usage notes

- The flight tool currently requests up to five flight records from AviationStack. It does not yet translate the trip request into specific route/date filters, so the returned records may not match the requested trip.
- The hotel agent searches the web for hotels based on the trip request. Search snippets and generated suggestions may be incomplete or out of date.
- Model and third-party API calls require valid credentials and internet access, and may be subject to provider quotas or charges.
- PostgreSQL stores LangGraph checkpoints keyed by the Streamlit user ID (`thread_id`). Use a distinct ID for separate conversations.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Missing API key or authentication error | Confirm all four variables are set in the root `.env` file and that the keys are valid. |
| PostgreSQL connection failure | Check that PostgreSQL is running, the database exists, and `DATABASE_URL` is correct and reachable. |
| Dependency import error | Activate the intended virtual environment and run `pip install -r requirements.txt`. |
| No useful flight matches | Flight search currently returns a limited unfiltered AviationStack response; verify results independently. |

## License

No license file is currently included. Add a `LICENSE` file if you intend to distribute or reuse this project publicly.
