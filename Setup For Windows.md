# Windows setup

Use PowerShell for the commands below. The complete setup sequence and current
project commands are maintained in the [dev branch README](https://github.com/Clayton-TV/claytontv/blob/dev/README.md).

## Install

Install these tools:

- [Git for Windows](https://git-scm.com/download/win)
- [uv](https://docs.astral.sh/uv/getting-started/installation/#installation-methods)
- [Node.js 22](https://nodejs.org/en/download) (npm is included). Use Node 22;
  newer versions are not currently supported by the project toolchain.

Docker is optional. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/)
with its WSL2 backend only if you need local Typesense search. The application
uses SQLite locally; no database server is required.

Restart PowerShell after installing the tools so their PATH entries are loaded.
Check the installation:

```powershell
git --version
uv --version
node --version   # 22 or later
npm --version
```

## Clone and install

```powershell
git clone --branch dev https://github.com/Clayton-TV/claytontv.git
cd claytontv
uv sync
npm install
```

`uv run` uses the project virtual environment automatically. Activation is
optional. If you want an activated PowerShell session:

```powershell
.venv\Scripts\Activate.ps1
```

If PowerShell blocks the script, either skip activation and keep using `uv run`,
or allow it for the current session only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

## Configure and seed

```powershell
Copy-Item .env.example .env
uv run poe generate-key
uv run poe manage migrate
uv run poe manage link_and_import_all
```

The import loads the CSV catalogue and takes a few minutes. It wipes and reloads
the local database; do not run it against a database you need to preserve.

## Run the application

```powershell
uv run poe dev
```

Open [http://localhost:8000](http://localhost:8000). The command runs Django on
port 8000 and Vite on port 5173; open the Django URL.

Search works without Typesense. To run the optional local search container, set
`TYPESENSE_API_KEY` in `.env`, then use a second PowerShell window:

```powershell
docker compose up -d typesense
uv run poe manage reindex_search
```

Stop it with `docker compose down` when finished.

## Common issues

- `uv`, `node`, or `npm` is not recognized: restart PowerShell or check that the
  installer added the tool to PATH.
- `Activate.ps1` is blocked: skip activation, or use the session-only execution
  policy command above.
- The site has no videos: run the catalogue import in the configuration step.
- `docker` is not recognized: Docker is only needed for the optional Typesense
  setup; the application runs without it.
