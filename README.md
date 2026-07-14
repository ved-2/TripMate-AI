# ✈️ TripMate AI

> **Plan less. Travel more.**

TripMate AI is an intelligent **multi-agent travel planning platform** built using **LangGraph, FastAPI, Groq, Tavily, Aviationstack, and PostgreSQL**.

Instead of searching separately for flights, hotels, attractions, budgets, and itineraries, users can describe their complete trip in natural language. TripMate AI coordinates specialized AI agents to collect relevant travel information and generate a practical, personalized, day-by-day travel plan.

---

## 🌍 What Can TripMate AI Do?

Enter a request such as:

> Plan a 7-day trip from Pune to Japan for two people under ₹2 lakh. Include flights, affordable hotels, local transportation, sightseeing, food recommendations, and a day-wise itinerary.

TripMate AI processes the request through multiple specialized agents and generates:

- ✈️ Relevant flight schedule and status information
- 🏨 Budget, mid-range, and premium hotel suggestions
- 🗓️ Personalized day-by-day itineraries
- 🍜 Local food and experience recommendations
- 🚇 Local transportation guidance
- 💰 Estimated travel budget in Indian Rupees
- 📍 Sightseeing and destination recommendations
- 📄 Downloadable travel plans in PDF format
- 💾 Persistent travel sessions using PostgreSQL

---

## ✨ Key Features

### 🤖 Multi-Agent Travel Planning

TripMate AI uses a LangGraph workflow containing specialized agents for different travel-planning tasks.

Each agent focuses on a specific responsibility before passing its output to the next stage.

```text
                    ┌──────────────────┐
                    │   User Request   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │   Flight Agent   │
                    │ Aviationstack API│
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │    Hotel Agent   │
                    │  Tavily Search   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Itinerary Agent  │
                    │    Groq LLM      │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │  Final Response  │
                    │      Agent       │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Complete Travel  │
                    │      Plan        │
                    └──────────────────┘
```

---

### ✈️ Live Flight Information

TripMate AI integrates with the Aviationstack API to retrieve available flight information, including:

- Flight numbers
- Airlines
- Departure airports
- Arrival airports
- Scheduled departure times
- Scheduled arrival times
- Flight status

> **Note:** Aviationstack primarily provides flight schedules and operational information. Live airfare may not always be available. TripMate AI does not invent flight prices and recommends verifying current fares through airlines or trusted travel-booking platforms.

---

### 🏨 Intelligent Hotel Discovery

The Hotel Agent uses Tavily Search to discover relevant accommodation information based on:

- Destination
- Travel duration
- User budget
- Group size
- Budget preferences

The system can recommend:

- Budget stays
- Hostels
- Mid-range hotels
- Premium hotels
- Luxury accommodation

---

### 🗓️ AI-Generated Itineraries

The Itinerary Agent generates practical travel plans containing:

- Day-wise schedules
- Major attractions
- Local experiences
- Food recommendations
- Transportation suggestions
- Estimated travel times
- Budget considerations
- Practical travel advice

---

### 💾 Persistent Travel Sessions

TripMate AI uses LangGraph checkpointing with PostgreSQL to maintain travel sessions.

Each conversation receives a unique thread ID:

```text
user_a83d21f49e7b4d7a92c35d4c71e628fa
```

The thread ID is stored in the browser using `localStorage`, allowing travel sessions to maintain state across requests.

---

### 📄 Download Travel Plans

Generated travel plans can be:

- Copied directly to the clipboard
- Rendered from Markdown
- Downloaded as formatted PDF documents

---

### 🎨 Neo-Brutalist User Interface

TripMate AI features a responsive neo-brutalist interface with:

- Bold typography
- Thick black borders
- Hard offset shadows
- High-contrast colors
- Interactive buttons
- Responsive mobile design
- Markdown-rendered travel plans

---

## 🛠️ Technology Stack

| Category               | Technology                        |
| ---------------------- | --------------------------------- |
| AI Orchestration       | LangGraph                         |
| LLM Framework          | LangChain                         |
| Large Language Model   | Llama 3.3 70B through Groq        |
| Backend                | FastAPI                           |
| API Server             | Uvicorn                           |
| Flight Information     | Aviationstack API                 |
| Hotel and Web Search   | Tavily Search API                 |
| Database               | PostgreSQL                        |
| AI Memory              | LangGraph PostgreSQL Checkpointer |
| Database Driver        | Psycopg                           |
| Frontend               | HTML5, CSS3, JavaScript           |
| UI Design              | Neo-Brutalism                     |
| Template Engine        | Jinja2                            |
| Markdown Rendering     | Marked.js                         |
| PDF Generation         | html2pdf.js                       |
| Environment Management | python-dotenv                     |

---

## 📁 Project Structure

```text
TripMate-AI/
│
├── app.py
│
├── backend.py
├── requirements.txt
├── .env
├── .gitignore
├── README.md
│
├── tools/
│   ├── __init__.py
│   ├── flight_tool.py
│   └── tavily_tool.py
│
├── templates/
│   └── index.html
│
└── static/
    ├── style.css
    └── script.js
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ved-2/TripMate-AI.git
```

Move into the project directory:

```bash
cd TripMate-AI
```

---

### 2. Create a Virtual Environment

#### Windows

```powershell
python -m venv venv
```

Activate the environment:

```powershell
venv\Scripts\activate
```

#### macOS or Linux

```bash
python3 -m venv venv
```

Activate the environment:

```bash
source venv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key

TAVILY_API_KEY=your_tavily_api_key

AVIATIONSTACK_API_KEY=your_aviationstack_api_key

DATABASE_URL=your_postgresql_database_url
```

---

### 5. Configure PostgreSQL

TripMate AI uses PostgreSQL for LangGraph checkpoint persistence.

Your database connection should follow this format:

```env
DATABASE_URL=postgresql://username:password@hostname:5432/database_name
```

For hosted PostgreSQL services requiring SSL:

```env
DATABASE_URL=postgresql://username:password@hostname:5432/database_name?sslmode=require
```

The application automatically initializes the LangGraph checkpoint tables when it starts.

---

### 6. Run the Application

Start the FastAPI development server:

```bash
uvicorn app:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

---

## 🔌 API Endpoints

### Home Page

```http
GET /
```

Loads the TripMate AI web interface.

---

### Generate a Travel Plan

```http
POST /api/travel
```

Example request:

```json
{
  "message": "Plan a 5-day Goa trip from Pune for four friends under ₹60,000.",
  "thread_id": null
}
```

Example response:

```json
{
  "success": true,
  "thread_id": "user_a83d21f49e7b4d7a92c35d4c71e628fa",
  "answer": "Generated travel plan...",
  "flight_results": "Available flight information...",
  "hotel_results": "Recommended hotels...",
  "itinerary": "Generated day-wise itinerary...",
  "llm_calls": 2
}
```

---

### Health Check

```http
GET /health
```

Example response:

```json
{
  "status": "ok",
  "message": "AI Travel Planner API is running"
}
```

---

## 🧠 LangGraph Workflow

The application uses the following execution flow:

```text
START
  │
  ▼
Flight Agent
  │
  ▼
Hotel Agent
  │
  ▼
Itinerary Agent
  │
  ▼
Final Response Agent
  │
  ▼
END
```

### Flight Agent

- Receives the user's travel request
- Calls the Aviationstack flight tool
- Retrieves relevant flight information
- Passes the results to the next agent

### Hotel Agent

- Generates a destination-aware hotel search
- Calls Tavily Search
- Retrieves budget, mid-range, and premium accommodation information

### Itinerary Agent

- Combines the user request, flight information, and hotel results
- Uses the Groq-hosted Llama model
- Generates a practical day-wise itinerary

### Final Response Agent

- Combines all agent outputs
- Generates a structured Markdown response
- Produces the final travel plan and budget estimate
- Avoids inventing unavailable flight prices

---

## 🔐 Security Practices

TripMate AI follows these basic security practices:

- API keys are stored in environment variables
- `.env` is excluded from Git
- PostgreSQL connections use SSL when required
- User inputs are validated using Pydantic
- Empty travel requests are rejected
- Backend errors return structured JSON responses
- Flight prices are not fabricated when live pricing is unavailable

---

## 🚀 Future Improvements

- [ ] Real-time airfare and booking integrations
- [ ] Interactive flight comparison cards
- [ ] Hotel booking integrations
- [ ] Google Maps integration
- [ ] Interactive itinerary maps
- [ ] Weather forecasts for travel dates
- [ ] Visa requirement assistant
- [ ] Currency conversion
- [ ] Collaborative group-trip planning
- [ ] User authentication
- [ ] Saved trips dashboard
- [ ] New Trip and conversation-history controls
- [ ] Email itinerary sharing
- [ ] AI-powered itinerary editing
- [ ] Travel expense tracking
- [ ] Multilingual travel planning

---

## ⚠️ Disclaimer

TripMate AI provides AI-generated travel recommendations using external APIs and web-search information.

Flight schedules, hotel availability, prices, visa requirements, transportation details, and travel conditions may change. Users should verify important information through official airline, hotel, government, and travel-booking platforms before making reservations.

TripMate AI does not guarantee booking availability or real-time pricing.

---

<div align="center">

### ✈️ TRIPMATE AI

**PLAN LESS. TRAVEL MORE.**

Built in India 🇮🇳 using FastAPI, LangGraph, Groq, Tavily, Aviationstack, and PostgreSQL.

</div>
