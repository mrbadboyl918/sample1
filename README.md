# Quantifix Technologies

Company website built with Vite, React, TypeScript, Tailwind CSS and Supabase.

## Setup
1. `npm install`
2. Copy `.env.example` to `.env` and fill in your Supabase values.
3. Apply the SQL files in `supabase/migrations` in order.
4. `npm run dev` to develop, `npm run build` to produce `dist/`.

## Deploy (Netlify)
Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Site settings > Environment variables. Build command and SPA redirects are already configured in `netlify.toml`.
