# fanfic-studio-admin

Moderation console for the Fanfic Studio iOS app. Source lives in the main
project repo at `admin/index.html`; this repo only publishes it.

The page is public on purpose. It holds no secret: the only key in it is the
Supabase **anon** key, which already ships inside the iOS binary. Everything
the console can read or change is decided by row-level security against the
signed-in administrator's token, in the database. Loading the page without an
account flagged `is_admin` shows nothing at all.
