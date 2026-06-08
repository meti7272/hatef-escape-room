# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Dev server at http://localhost:3000
npm run build        # Production build
npm start            # Serve production build
npm run lint         # Next.js ESLint
```

No test runner is configured.

## Architecture

**Stack**: Next.js 15 (App Router) · TypeScript · Tailwind CSS · Zustand · Framer Motion · Tone.js

**What it is**: A Persian-language (RTL) browser-based escape room game that teaches how LLMs work through five interactive puzzles. Designed for classroom use (up to 60 simultaneous players).

### Key directories

- `app/` — Next.js App Router; `page.tsx` is the intro screen, `game/page.tsx` is the main game (client-side), `api/oracle/route.ts` handles Layer 5 AI evaluation
- `components/puzzles/` — One component per layer (`Layer1.tsx` … `Layer5.tsx`)
- `components/screens/` — `Intro`, `Win`, `Lose` full-screen states
- `lib/store.ts` — Zustand store (10-min timer, solved layers, hints used, phase); persisted to localStorage under key `hatef-escape-room`
- `lib/puzzles.ts` — All static puzzle data: narration text, hints, expected answers, scoring weights
- `lib/audio.ts` — Procedural ambient music + SFX via Tone.js (no asset required)
- `lib/scoring.ts` — Score = base + time bonus (2 pts/sec remaining) − hint penalty (90 sec each)
- `lib/acrostic.ts` — Validates the Persian acrostic constraint for Layer 5

### Five-layer game flow

| Layer | Concept taught | Mechanic |
|-------|---------------|----------|
| 1 | Tokenization | Split a fused string into tokens; token IDs form a 4-digit code |
| 2 | Embedding | Find intruder words in semantic clusters; hidden letters spell **نگار** |
| 3 | Attention | Draw attention lines between pronouns and referents |
| 4 | Generation | Pick the next word while avoiding hallucinations |
| 5 | Prompt engineering | Write a Persian acrostic poem spelling **رها** (freedom) |

### API route (`/api/oracle`)

Layer 5 sends the user's poem here. The handler tries, in order:
1. OpenRouter (free models) — `OPENROUTER_API_KEY`
2. Claude API — `ANTHROPIC_API_KEY`
3. Offline local evaluation via `lib/acrostic.ts`

Copy `.env.example` to `.env.local` and supply at least one key to enable live AI feedback. The game works fully offline without any keys.

### Styling conventions

Tailwind config defines custom tokens used throughout:
- Colors: `ink-*` (dark background scale), `cyanGlow`, `amberGlow`, `dangerGlow`
- Animations: `pulseGlow`, `flicker`, `scan`, `float`
- Font: Vazirmatn (Persian); RTL is set globally in `app/layout.tsx`

All components are client components (`"use client"`). The `@/*` path alias maps to the project root.
