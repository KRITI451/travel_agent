<h1 align="center">TravelBrain</h1>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20progress-f59e0b.svg" alt="Status">
  <a href="https://github.com/KalyanM45/TravelBrain-Multi-Agent-AI-Travel-Planner/issues"><img src="https://img.shields.io/github/issues/KalyanM45/TravelBrain-Multi-Agent-AI-Travel-Planner.svg" alt="GitHub Issues"></a>
  <a href="https://github.com/KalyanM45/TravelBrain-Multi-Agent-AI-Travel-Planner/pulls"><img src="https://img.shields.io/github/issues-pr/KalyanM45/TravelBrain-Multi-Agent-AI-Travel-Planner.svg" alt="GitHub Pull Requests"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue.svg" alt="License"></a>
</p>

---

<p align="center"> A multi-agent AI travel planner. Describe the trip you want in
    plain English and get back flights, hotels, weather and a day-by-day
    itinerary — researched for you in about a minute.
    <br>
</p>


## 🧐 About <a name = "about"></a>

Planning a trip usually means juggling half a dozen browser tabs — one for flights, another for hotels, a third for the weather, and a notes app where you try to fit it all into a sensible order. TravelBrain collapses that into a single conversation. You describe the trip you want in your own words, the way you'd describe it to a friend — *"Plan a 10 day Europe trip from India in April, mid-range budget"* — and a team of AI specialists goes and researches it. One looks into flights, another finds places to stay, another checks what the weather will be doing while you're there. Their findings are then pulled together into a single plan you can actually act on, complete with a day-by-day schedule and a cost estimate. The result is a trip plan in about a minute, rather than an afternoon of research. Each part of the trip gets its own attention:

| | |
|---|---|
| ✈️ **Flights** | Likely airports, airlines on the route, typical duration and fare range |
| 🏨 **Hotels** | Accommodation options matched to your destination and budget |
| 🌤️ **Weather** | Current conditions and the forecast, with travel advice |
| 🗺️ **Itinerary** | A realistic day-by-day plan you can actually follow |
| 💰 **Budget** | An estimated breakdown of what the trip will cost |

Plans are saved as you go, so you can reopen a trip later and ask follow-up
questions without starting over.

## 🏁 Getting Started <a name = "getting_started"></a>


Here's what each one is for:

| Variable | Required | What it's for |
|---|:---:|---|
| `GROQ_API_KEY` | ✅ | Powers the AI planning |
| `DATABASE_URL` | ✅ | Saves your trips so you can return to them |
| `TAVILY_API_KEY` | ✅ | Hotel search |
| `AVIATIONSTACK_API_KEY` | ✅ | Airport and airline information |
| `OPENWEATHER_API_KEY` | ✅ | Weather and forecasts |
| `GROQ_MODEL` | ❌ | Switch the AI model without editing any code |

Your `.env` file is ignored by Git. Never commit real keys.

Now start the app:

```bash
uv run python app.py
```

Open **<http://127.0.0.1:8000>** in your browser. If you see the planner with a
green *API connected* dot at the bottom of the sidebar, you're ready to go.

## 🎈 Usage <a name="usage"></a>

### Planning a trip

Type your request into the box at the bottom of the screen and press **Enter**.
Anything conversational works:

> Plan a 10 day Europe trip from India in April, mid-range budget

> I want a relaxed 5 day trip to Rome and Florence in September for two people

Not sure where to start? Click one of the suggestion cards on the home screen.

A plan takes **30–90 seconds** to build, and you'll see each stage as it
progresses.

### Using the trip builder

If you'd rather fill in fields than write a sentence, click the **sliders icon**
to the left of the message box. Enter your origin, destination, dates, duration,
number of travellers and budget, pick the things you're interested in, then hit
**Write my prompt**. Your request is composed for you, ready to send or edit.

### Reading your plan

Your results are split into tabs so you can jump straight to what you need:

**Plan** · **Itinerary** · **Flights** · **Hotels** · **Weather**

### Saving, exporting and revisiting

- Every trip is saved to the sidebar automatically — click any one to reopen it
- Ask follow-up questions on an open trip and it remembers the context
- Use the icons at the top of a result to **copy**, **download as Markdown** or **print**
- Click **New trip** to start fresh
- Switch between **light and dark mode** with the sun/moon icon at the bottom of the sidebar

### Making your changes

- Keep each pull request focused on one thing
- Match the style of the code around you
- Check the app still runs end to end before you open a pull request
- Never commit your `.env` file or any API keys

