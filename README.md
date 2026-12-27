# CyberSafe: Teen Edition

[![CI](https://github.com/Suryansh7174/CyberSafe-Teen-Edition/actions/workflows/ci.yml/badge.svg)](https://github.com/Suryansh7174/CyberSafe-Teen-Edition/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-GenAI_SDK-8E75B2?logo=googlegemini&logoColor=white)

A gamified cybersecurity hub built for teenagers to master online safety through AI-powered scam detection, password strength auditing, interactive challenges, and mini-games.

**Live App:** [cyber-safe-teen-edition.vercel.app](https://cyber-safe-teen-edition.vercel.app)

## Features

- **AI Scam Detector (`components/ScamDetector.tsx`)** — Analyzes suspicious messages and phishing patterns using Google Gemini (`@google/genai`).
- **AI Safety Coach (`components/AICoach.tsx`)** — Conversational cybersecurity guidance tailored for teens.
- **Password Vault & Audit (`components/PasswordVault.tsx`)** — Evaluates password strength and encourages strong hygiene habits.
- **HackBlitz Mini-Game & Challenges (`components/Game.tsx`, `components/Challenges.tsx`)** — Interactive missions, daily check-ins, XP rank-ups, and unlockable achievements.
- **Security Dashboard (`components/Dashboard.tsx`)** — Progress tracking and visual analytics powered by Recharts.

## Project Structure

```text
├── App.tsx                 # Main application shell, XP/rank state, and view routing
├── components/             # Feature modules (Dashboard, ScamDetector, AICoach, PasswordVault, Game, etc.)
├── services/               # Gemini GenAI client wrapper (geminiService.ts)
├── types.ts                # Shared TypeScript interfaces and view enums
└── vite.config.ts          # Vite configuration with .env.local API key support
```

## Local Development

**Prerequisites:** Node.js 20+

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create `.env.local` in the project root with your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
3. Verify types and start the dev server:
   ```bash
   npx tsc --noEmit
   npm run dev
   ```
4. Build for production:
   ```bash
   npm run build
   ```
