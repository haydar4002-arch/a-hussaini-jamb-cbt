# A. Hussaini Technology JAMB CBT

A Next.js starter website connected to Supabase.

## Included now
- Public landing page
- Student registration and login using Supabase Auth
- Session-aware dashboard
- Student/admin role display
- Starter database schema with row-level security
- Mobile-friendly navy and gold styling

## Not finished yet
The question upload interface, live timed CBT, secure server-side scoring, and student result history still need to be built and tested. Do not advertise this starter as a completed live examination system yet.

## Setup
1. Install Node.js LTS on your computer.
2. Extract this ZIP.
3. Open a terminal in this folder and run `npm install`.
4. Copy `.env.example` to `.env.local`.
5. Fill in your Supabase Project URL and publishable key in `.env.local`.
6. Run `npm run dev` and open http://localhost:3000.

## Supabase
Run `supabase/schema.sql` in the Supabase SQL Editor. If you already created earlier tables with different policies, do not blindly rerun this script; review and reconcile the existing schema first.

After registering the owner account, promote the owner to admin in Supabase SQL Editor:
```sql
update public.user_roles
set role = 'admin'
where user_id = (
  select id from auth.users where email = 'haydar4002@gmail.com'
);
```
Only run this as the project owner in the Supabase SQL Editor.

## Deployment
Deploy the GitHub repository to Vercel and add these environment variables in Vercel Project Settings:
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY

Never upload `.env.local`, database passwords, service-role keys, or secret API keys to GitHub.
