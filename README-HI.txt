IPCHAT DARK + OWNER ADMIN UPGRADE
================================

Files:
- index.html : Existing room chat with premium dark styling and Owner Admin link.
- admin.html : Owner login page; verifies Supabase Auth session and the ipchat_admins role.

Owner account configured:
zoya52earth@gmail.com

Supabase setup already completed by the project owner:
- public.ipchat_admins table
- RLS enabled
- SELECT policy allows each authenticated user to read only their own admin row
- Owner row has role = super_admin

HOW TO USE
1. Upload the contents of this folder to the same GitHub Pages repository/branch that currently hosts IPChat.
2. Keep index.html at the repository root.
3. Open https://YOUR-SITE/admin.html
4. Sign in with the owner Gmail and the password created in Supabase Authentication > Users.
5. Never put a Supabase service_role/secret key in these files. The publishable key is intended for browser use.

IMPORTANT LIMITATIONS
- The existing chat uses Supabase Realtime broadcast channels only. It does not persist a room registry or message history in Postgres.
- Therefore this first admin integration verifies the single Super Admin login, but it cannot yet list all active rooms, inspect old messages, kick/ban members, or moderate messages.
- Those features require a deliberate backend redesign: persistent room records, server-side authorization/RPC or Edge Functions, and appropriate RLS. Do not create a frontend-only admin switch for moderation.
- Messages currently disappear when clients leave/close the chat; this upgrade does not change that behavior.
