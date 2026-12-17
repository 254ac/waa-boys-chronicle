# Waa Boys Chronicle

React + Vite school magazine frontend for Waa High School. Uses the existing Supabase project through Vercel environment variables:
- VITE_SUPABASE_URL
- VITE_SUPABASE_PUBLISHABLE_KEY

Run `npm install` and `npm run dev`. Build with `npm run build`.

Media is displayed with `object-fit: contain` to avoid cropping. Keep the existing Supabase tables and storage bucket; this app does not run migrations.