# CyberSafe: Teen Edition

[![CI](https://github.com/Suryansh7174/CyberSafe-Teen-Edition/actions/workflows/ci.yml/badge.svg)](https://github.com/Suryansh7174/CyberSafe-Teen-Edition/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React_19-161b22?style=flat-square&logo=react&logoColor=c9a66b)
![TypeScript](https://img.shields.io/badge/TypeScript_5.7-161b22?style=flat-square&logo=typescript&logoColor=c9a66b)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_3.4-161b22?style=flat-square&logo=tailwindcss&logoColor=c9a66b)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-161b22?style=flat-square&logo=googlegemini&logoColor=c9a66b)

A gamified cybersecurity hub built for teenagers to master online safety through AI-powered scam detection, password strength auditing, interactive challenges, and mini-games.

**Live App:** [cyber-safe-teen-edition.vercel.app](https://cyber-safe-teen-edition.vercel.app)

## Features

- **AI Scam Detector (`components/ScamDetector.tsx`)** - Analyzes suspicious messages and phishing patterns using Google Gemini (`@google/genai`).
- **AI Safety Coach (`components/AICoach.tsx`)** - Conversational cybersecurity guidance tailored for teens.
- **Password Vault & Audit (`components/PasswordVault.tsx`)** - Evaluates password strength and encourages strong hygiene habits.
- **HackBlitz Mini-Game & Challenges (`components/Game.tsx`, `components/Challenges.tsx`)** - Interactive missions, daily check-ins, XP rank-ups, and unlockable achievements.
- **Security Dashboard (`components/Dashboard.tsx`)** - Progress tracking and visual analytics powered by Recharts.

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

## Scope & Limitations

- This is an **educational** web application designed to teach teens safer online habits.
- The **Password Vault & Audit** module is for learning password-strength hygiene only; it is **not** a production password manager. Do not enter real passwords.
- Live AI features (`ScamDetector`, `AICoach`) require a user-supplied `GEMINI_API_KEY` and fall back gracefully when unset. For public multi-user deployments, route Gemini requests through a server-side proxy rather than embedding a secret key in client bundles.
- Automated unit/E2E test coverage is not yet configured; CI currently validates TypeScript type-checking (`tsc --noEmit`) and production bundling (`vite build`).
