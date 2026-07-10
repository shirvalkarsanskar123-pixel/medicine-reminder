# AI Health Companion

An intelligent medication management assistant that helps users take medicines on time and improves medication adherence through agentic AI workflows.

## Features

- **User Registration** — Profile with medical conditions and emergency contacts
- **Medicine Management** — Add/edit/delete medicines with dosage, timing, food relation, duration, and repeat schedules
- **Agentic Workflow** — Continuous monitoring, reminders, 10-minute follow-ups, confirmation tracking, adherence coaching, and emergency contact simulation
- **AI Chat Assistant** — Health-related Q&A powered by OpenAI/Gemini (with intelligent fallback)
- **Dashboard** — Today's schedule, completed/missed/upcoming medicines, adherence percentage
- **Reports** — Weekly and monthly adherence reports with charts
- **Responsive UI** — Clean healthcare-themed interface

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + Vite |
| Backend | FastAPI (Python) |
| Database | SQLite + SQLAlchemy |
| AI | OpenAI GPT / Google Gemini (configurable) |
| Scheduler | APScheduler |

## Quick Start

### Prerequisites

- Python 3.10+
- Node.js 18+

### Backend Setup

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
python seed_data.py
uvicorn app.main:app --reload --port 8000
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

### Demo Credentials

- **Email:** demo@health.com
- **Password:** demo123

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/me` | Update profile |
| GET | `/api/medicines/` | List medicines |
| POST | `/api/medicines/` | Add medicine |
| PUT | `/api/medicines/{id}` | Update medicine |
| DELETE | `/api/medicines/{id}` | Delete medicine |
| GET | `/api/dashboard/` | Dashboard data |
| GET | `/api/dashboard/reports/weekly` | Weekly report |
| GET | `/api/dashboard/reports/monthly` | Monthly report |
| GET | `/api/agent/notifications` | Active reminders |
| POST | `/api/agent/respond/{id}` | Confirm taken/skipped |
| GET | `/api/agent/insight` | Health insight |
| POST | `/api/chat/` | Send chat message |
| GET | `/api/chat/history` | Chat history |

## AI Configuration

Edit `backend/.env`:

```env
AI_PROVIDER=openai        # openai | gemini | fallback
OPENAI_API_KEY=sk-...     # Your OpenAI key
GEMINI_API_KEY=...        # Your Gemini key
```

Without API keys, the app uses built-in fallback responses for common health topics.

## Agent Workflow

See [docs/AGENT_REASONING.md](docs/AGENT_REASONING.md) for detailed agent decision-making documentation.

```
Monitor Schedule (every 1 min)
  → Due dose detected → Send personalized reminder
  → No response in 10 min → Send follow-up
  → No response in 20 min → Mark as missed
  → 3+ missed doses in 3 days → Notify emergency contact (simulation)
  → User confirms → Record as taken + store memory
  → User skips → Explain adherence importance + suggest next action
```

## Database Schema

See [docs/DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md)

## Project Structure

```
medicine/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI entry point
│   │   ├── models.py            # SQLAlchemy models
│   │   ├── schemas.py           # Pydantic schemas
│   │   ├── auth.py              # JWT authentication
│   │   ├── routers/             # API route handlers
│   │   └── services/            # Agent, AI, Reminder services
│   ├── seed_data.py             # Sample data seeder
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── pages/               # Dashboard, Medicines, Chat, Reports, Settings
│       ├── components/          # Sidebar, NotificationBanner
│       └── api/                 # API client
├── docs/
│   ├── AGENT_REASONING.md
│   └── DATABASE_SCHEMA.md
└── sample_data.json
```

## License

MIT
