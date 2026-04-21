# 🛒 Shopping List (Supabase-backed)

A single-file shopping list web app that stores data in [Supabase](https://supabase.com/).
Open `index.html` in a browser — items sync across tabs / devices via Supabase Realtime.

## Features

- Add items (button or Enter key)
- Check / uncheck items
- Delete individual items (× button)
- Clear all completed items at once
- **Cloud sync** via Supabase (replaces localStorage)
- **Realtime** updates — changes in one tab appear instantly in others
- Optimistic UI with automatic rollback on error
- Connection indicator (green / red dot) in the header

## How data is stored

Data lives in the `public.shopping_items` Postgres table:

| column      | type        | default              |
|-------------|-------------|----------------------|
| id          | uuid        | `gen_random_uuid()`  |
| text        | text        | —                    |
| done        | boolean     | `false`              |
| created_at  | timestamptz | `now()`              |

Row-Level Security is enabled, and the `anon` role is granted full CRUD for this
demo. **For production, restrict these policies to authenticated users** — the
current setup lets anyone with the publishable key read/write the list.

## Run

```
open index.html
```

Or just double-click the file. No server, no build step.

## Configuration

The project URL and publishable key are embedded in `index.html`. The
publishable key is safe to expose — it's rate-limited and gated by RLS.
Never commit the `sb_secret_...` or `service_role` keys.
