# Local development setup

This page is a quick orientation. The full step-by-step lives in the
[repo README](https://github.com/Clayton-TV/claytontv/blob/dev/README.md), which
is the active integration branch's source of truth — follow it start to finish.

## What you'll install

- **uv** — manages Python and the Python dependencies. It installs the right
  Python (3.14, pinned in `.python-version`) for you, so there's no separate
  Python to set up.
- **Node 22 and npm** — for the Vue/Vite frontend. Use Node 22; newer versions
  are not currently supported by the project toolchain.

That's it locally. The database is **SQLite** — a file on disk, no server to
install and no `DATABASES` to configure.

## The short version

Clone the repo, then, following the README:

```bash
uv sync          # Python deps
npm install      # frontend deps
uv run poe dev   # Django + Vite together
```

`uv run poe dev` runs two servers: Django on **localhost:8000** and the Vite dev
server on port 5173. You open the app at **localhost:8000** — Vite only serves
assets to it, so you never visit 5173 directly.

## Seeding the catalogue

A fresh database is empty. To fill it with the real catalogue, run:

```bash
uv run poe manage link_and_import_all
```

This imports the CSVs under `CSV/` and takes a few minutes. It wipes and reloads,
so only point it at a local database. Without it the site runs but has no videos.

## Optional extras

- **Search** — the site falls back to plain database search when Typesense isn't
  configured, so you can skip it. Working on search? Run one locally with
  `docker compose up typesense`.
- **HTTPS on macOS** — [Laravel Herd](https://herd.laravel.com) can proxy the dev
  server behind trusted local HTTPS. Optional, macOS only; command's in the README.

## Windows

The commands above work the same on Windows. For Windows-specific PowerShell
commands, see the
[Setup For Windows](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows)
page.
