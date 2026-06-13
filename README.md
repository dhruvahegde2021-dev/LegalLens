# AI Courtroom Simulator (LegalLens)

An interactive courtroom simulation where AI plays the role of a **Prosecutor** or **Defense Lawyer**, generating concise legal arguments based on case context and uploaded evidence. Built to explore how generative AI + retrieval-based context can simulate legal reasoning in real time.

## Features

- AI-generated prosecution and defense arguments via Groq's LLaMA 3 models
- Evidence upload support (file + description)
- Lightweight RAG (Retrieval-Augmented Generation) layer providing relevant legal principles as context
- Firebase / Supabase integration for auth and data
- Built with React 19 + Vite + TypeScript (frontend) and Express (backend)

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Express.js, Node.js |
| AI | Groq SDK (LLaMA 3 models) |
| Database/Auth | Firebase, Supabase |
| File Uploads | Multer |

## Project Structure

```
├── ai.js              # Handles AI prompt logic & Groq API calls
├── rag.js             # Returns relevant legal context (RAG)
├── server.js          # Express server: chat & evidence upload routes
├── src/               # React frontend (Vite)
├── test-groq.ts       # Script to test Groq API connectivity
├── vite.config.ts     # Vite config with backend proxy
└── .env.example       # Sample environment variables
```

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/dhruvahegde2021-dev/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Install dependencies
```bash
npm install
```

### 3. Set up environment variables
Copy `.env.example` to `.env` and fill in your own keys:
```bash
cp .env.example .env
```

You'll need:
- A free [Groq API key](https://console.groq.com/keys)
- A [Supabase](https://supabase.com/) project URL and anon key (if using auth/storage features)

### 4. Run the app
```bash
npm run dev
```
This runs the Vite frontend and Express backend concurrently.

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000` (or as set in `.env`)

## How It Works

1. User submits a message or piece of evidence.
2. `rag.js` retrieves relevant legal principles (burden of proof, reasonable doubt, etc.) as context.
3. `ai.js` sends this context + conversation to Groq's LLaMA 3 model with a role-specific system prompt (prosecution or defense).
4. The AI responds with a short, courtroom-style argument (3–4 sentences).

## Notes

- This is a prototype/educational project and not intended for real legal use.
- API keys are required for AI responses to work — see `.env.example`.

## License

MIT License — feel free to fork and build on this project.