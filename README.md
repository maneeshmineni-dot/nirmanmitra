# Nirmanmitra

A portfolio, interactive estimator, and AI-powered project consultation workspace for Nirmanmitra Construction, showcasing high-value projects in Telangana.

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS v4, Motion, Lucide Icons
- **Backend:** Express, TypeScript (`tsx`), Nodemailer
- **AI:** Google Gemini API (`@google/genai`)

## Run Locally

**Prerequisites:** Node.js

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env.local` and set your environment variables (including `GEMINI_API_KEY`).
3. Start the development server:
   ```bash
   npm run dev
   ```

## Scripts

- `npm run dev` — start dev server (`tsx server.ts`)
- `npm run build` — build frontend and bundle server into `dist/`
- `npm run start` — run production server (`dist/server.cjs`)
- `npm run lint` — TypeScript typecheck (`tsc --noEmit`)
