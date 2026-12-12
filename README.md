# Fasal Doctor

Fasal Doctor is a crop-health prototype for Indian farmers. It lets you upload a crop photo, add notes about what you see, and get possible causes and next steps in your chosen language.

## What it does

- Checks crop photos and symptoms and displays suggested diagnoses, treatment, and prevention steps.
- Offers a follow-up chat for questions about crop care.
- Includes separate views for weather and market information.

Results are suggestions, not confirmed diagnoses. Check with a local agricultural expert before acting on treatment advice.

## Run locally

Use Node.js 20 or newer.

```sh
git clone https://github.com/sumanroul47/Fasal-doctor.git
cd Fasal-doctor
npm ci
npm run dev
```

Open http://localhost:3000. Without a `GEMINI_API_KEY`, the diagnosis and chat endpoints return demo responses. To enable live responses, copy `.env.example` to `.env` and set `GEMINI_API_KEY` there. Do not commit your `.env` file.

## How it works

- `src/`: React and TypeScript interface, built with Vite.
- `server.ts`: Express server for crop-photo analysis and crop-care chat. It uses Gemini when configured and demo responses when no key is set.
- `npm run lint`: Type-check the project.
- `npm run build`: Build the frontend and server.

Maintainer: Suman Roul.
