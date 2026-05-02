Map Trip Backend

Backend for map-based trip planning app.
Features

    User registration & login (JWT)
    Location management (add/search/edit/delete)
    History editing
    GPS tracking (Socket.io)
    Analytics & report generation
    Route optimization
    Chat-based trip planner (LLM integration)

Setup

    Install dependencies:

    npm install

    Set up PostgreSQL and update .env with your credentials.
    Run SQL in src/models/init.sql to create tables.
    Start server:

    npm run dev

API Endpoints

    /api/auth/register & /api/auth/login
    /api/location (add, get, update, delete, search)
    /api/history (add, get, update, delete)
    /api/analytics/report & /api/analytics/optimize-route
    /api/chat/plan

Real-time

    GPS tracking & chat via Socket.io

LLM Integration

    Uses OpenAI API (set OPENAI_API_KEY in .env)
