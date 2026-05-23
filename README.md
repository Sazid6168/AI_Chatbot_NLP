# Aura AI Chatbot Platform

A production-style upgrade of the original Flask, PyTorch, NLTK intent chatbot into a modern AI SaaS application with a Vite React frontend, JWT authentication, MongoDB chat history, API integrations, and deployment assets.

## Folder Structure

```text
AI-Chatbot-DL-NLP/
├── app.py
├── backend/app
│   ├── routes
│   ├── services
│   ├── auth.py
│   ├── db.py
│   └── models.py
├── chatbotui
│   ├── src/components
│   ├── src/pages
│   ├── src/state
│   └── src/api
├── intents.json
├── data.pth
├── Dockerfile
└── docker-compose.yml
```

## Backend Architecture

- Flask app factory with Flask-CORS, Flask-Limiter, and Flask-SocketIO.
- JWT auth in `backend/app/auth.py`.
- Modular route files for auth, chat, and admin APIs.
- MongoDB persistence with an in-memory fallback for beginner setup.
- `ChatEngine` keeps the existing PyTorch feedforward intent classifier and adds command routing plus optional OpenAI/Gemini fallback.

## Frontend Architecture

- React + Vite.
- Tailwind CSS glassmorphism design system.
- Framer Motion page transitions.
- Dark/light mode provider.
- Auth provider with JWT persistence.
- Pages: Landing, Login/Register, Dashboard, Chat, Settings, Admin Panel, Profile.
- Chat UI supports session sidebar, typing state, markdown rendering, and highlighted code blocks.

## Database Schema

- `users`: name, email, password_hash, role, avatar, created_at, updated_at
- `chat_sessions`: user_id, title, saved, created_at, updated_at
- `chat_messages`: session_id, user_id, role, content, metadata, created_at
- `faq`: question, answer, tags, created_at
- `analytics`: event, user_id, metadata, created_at

## API Routes

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `GET /api/sessions`
- `POST /api/sessions`
- `GET /api/sessions/:id/messages`
- `PATCH /api/sessions/:id`
- `POST /api/chat`
- `GET /api/admin/analytics`
- `GET /api/admin/faq`
- `POST /api/admin/faq`
- WebSocket event: `chat:send` emits `chat:message`

## Authentication Flow

1. React posts login/register credentials.
2. Flask verifies the user and signs a JWT.
3. React stores the JWT in `localStorage`.
4. Protected API requests include `Authorization: Bearer <token>`.
5. Admin routes require a JWT payload with `role=admin`.

## AI Flow

1. Commands route directly to integrations: `!weather`, `!movie`, `!wiki`.
2. Normal messages run through the existing PyTorch/NLTK intent classifier.
3. Low-confidence answers can fall back to OpenAI or Gemini when configured.
4. Conversation history is passed to the LLM fallback and stored in MongoDB.

## Setup

### Backend

```bash
cd ~/chat_bot/AI-Chatbot-DL-NLP
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python app.py
```

Backend: `http://localhost:8000`

### Frontend

```bash
cd ~/chat_bot/AI-Chatbot-DL-NLP/chatbotui
npm install
npm run dev
```

Frontend: `http://localhost:5173`

## Environment Variables

Copy `.env.example` to `.env`.

- `MONGO_URI`
- `JWT_SECRET`
- `OPENWEATHER_API_KEY`
- `TMDB_API_KEY`
- `DEFAULT_LLM_PROVIDER` as `local`, `openai`, or `gemini`
- `OPENAI_API_KEY`
- `GEMINI_API_KEY`
- `VITE_API_URL`
- `VITE_SOCKET_URL`

## Docker

```bash
docker compose up --build
```

Services:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8000`
- MongoDB: `localhost:27017`

## Deployment Steps

1. Create a production MongoDB database, for example MongoDB Atlas.
2. Set strong `SECRET_KEY` and `JWT_SECRET` values.
3. Set `CORS_ORIGINS` to your production frontend URL.
4. Build React with `npm run build`.
5. Serve `chatbotui/dist` with Nginx, Vercel, Netlify, or the included Docker setup.
6. Run Flask behind Gunicorn/Eventlet or a platform process manager.
7. Store all API keys in platform secrets.

## Next Improvements

- Add more examples to `intents.json` and rerun `python train.py`.
- Connect FAQ entries to a vector index for semantic retrieval.
- Wire the microphone and speaker buttons to browser SpeechRecognition and SpeechSynthesis APIs.
- Add image upload storage with S3, Cloudinary, or local object storage.
# AI_Chatbot_NLP
