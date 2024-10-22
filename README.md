# Prepwise

Prepwise is a personal tool for practicing job interviews with AI‑powered voice agents.

## Features

- AI voice interviews with real‑time transcripts and feedback
- Generate role‑specific question sets
- Score breakdown (communication, technical knowledge, problem‑solving, etc.)
- Email/password authentication via Firebase
- Responsive UI built with Tailwind CSS & shadcn/ui

## Tech Stack

- _Next.js_ for full‑stack React framework
- _Firebase_ (Auth, Firestore, Storage)
- _Tailwind CSS_ for styling
- _Vapi AI_ voice agents
- _Google Gemini_ LLM
- _Zod_ for schema validation

## Quick Start

bash
git clone https://github.com/your‑username/prepwise.git
cd prepwise
npm install
cp .env.example .env.local # add your keys
npm run dev

Visit http://localhost:3000.

### Environment Variables

env
NEXT_PUBLIC_VAPI_WEB_TOKEN=
NEXT_PUBLIC_VAPI_WORKFLOW_ID=
GOOGLE_GENERATIVE_AI_API_KEY=
NEXT_PUBLIC_BASE_URL=

NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

## License

MIT
