# Architecture Overview

## Frontend
- SPA built with React (Vite)
- Tailwind + Shadcn for UI
- Uses Supabase client SDKs

## Backend
- Supabase for:
  - Auth
  - RLS policies
  - PostgreSQL data
  - Edge Functions for logic

## Data Flow
User → Frontend → Supabase (auth+db) → Edge Functions → Response