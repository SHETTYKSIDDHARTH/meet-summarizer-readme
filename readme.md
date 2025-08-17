🔹 1. Project Overview

The project is named meet-summarizer, and it has two main parts:

Frontend (summarizer/frontend/) → Built using React + Vite + Tailwind CSS

Backend (summarizer/backend/) → Likely built using Node.js + Express, handling API requests and summarization logic.

There’s also a readme.md in the root, which probably explains the purpose of the project (meeting summarization).

🔹 2. Frontend Structure

Located in summarizer/frontend/

index.html → Entry point for the React app

vite.config.js → Vite build configuration

tailwind.config.js + postcss.config.js → Tailwind CSS setup

config.js → Stores backend URL or constants (likely something like export const BackendURL = "http://localhost:5555";)

src/ → Main React app code

App.jsx → Root component

main.jsx → Renders React into the DOM

App.css, index.css → Styling

components/ → Custom React components

Navbar.jsx → Navigation bar

Maincontent.jsx → Core UI (probably text input, upload form, etc.)

This side interacts with the backend APIs (likely sending transcripts, receiving summaries, etc.).

🔹 3. Backend Structure

Located in summarizer/backend/

From your earlier messages, I saw you had:

Express server (index.js)

dotenv for environment variables (.env)

body-parser + cors for handling requests

Google Generative AI (@google/generative-ai) → Used for summarization

Routes:

/api/start-session → Starts a summarization session with a transcript

Possibly more routes (like summarizing ongoing meetings, storing chats, etc.)

The backend handles:

Accepting raw meeting transcripts (from frontend)

Calling Gemini API (Google Generative AI) to generate summaries

Sending back refined meeting notes to frontend

🔹 4. Utilities & Functions

From what I can see in your extracted files + past conversation history:

Frontend Utility: config.js

Stores API base URL (BackendURL) so you don’t have to repeat it everywhere.

Backend Utilities:

chats = {} → An in-memory store for chat sessions.

Functions for:

Starting a session (/api/start-session)

Probably continuing a session or summarizing chunks of text

Dependencies Used:

Frontend: React, Vite, Tailwind

Backend: Express, dotenv, body-parser, cors, nodemailer (for email alerts), @google/generative-ai