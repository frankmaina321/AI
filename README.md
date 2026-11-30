# PERIS Personal Research Assistant

PERIS is a React + Vite research assistant with:
- grounded Gemini responses with source links
- per-topic memory
- export to Markdown and PDF
- voice input + voice replies
- image upload for multimodal prompts
- backend proxy so Gemini key stays on the server

## Setup

1. Install packages:
   - `npm install`
2. Create `.env` from `.env.example`:
   - Set `GEMINI_API_KEY` to your Google AI Studio key.
   - Keep `.env` local and never commit API keys. Rotate any key that has been committed or shared.
3. Start backend server:
   - `npm run dev:server`
4. Start frontend (new terminal):
   - `npm run dev`

The frontend calls `/api/chat` through Vite proxy (`localhost:5173` -> `localhost:8787`).
