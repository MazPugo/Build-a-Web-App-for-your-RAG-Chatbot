RAG Chatbot — Frontend (single-file React component)


What this file is:
- A single-file React app component (default export) you can drop into a Vite/React project
- Uses Tailwind classes for styling (you can remove or replace with your own CSS)
- Talks to a backend endpoint POST /api/chat (expects JSON: { message: string, history?: [{role, content}] })
  and returns JSON { reply: string }


How to use (quick):
1) Create a Vite React app: `npm create vite@latest my-app --template react`
2) Install Tailwind (optional) or replace classes with your CSS.
3) Put this file at `src/App.jsx` (replace existing) and run `npm install && npm run dev`.
4) Implement a backend endpoint at POST /api/chat that performs retrieval + LLM call.


Notes for the backend:
- Expect request: { message: string, history?: [{role, content}] }
- Return: { reply: string }
- For streaming responses, adapt fetch + UI logic to use ReadableStream


This file focuses on a clean, accessible, and responsive chat UI with these features:
- Conversation history with message roles (user / assistant)
- Input with support for Enter to send and Shift+Enter for newline
- Attach file button (uploads to backend at /api/upload) and quick hint rendering
- Typing indicator and error handling
- Simple localStorage persistence for the conversation
