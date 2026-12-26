# Run BriefReady locally

Use Node.js 22, Python 3.12, and a JDK compatible with the Firebase CLI. Run the commands from the repository root.

```sh
python3.12 -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements-dev.txt
npm ci --prefix frontend
npm install -g firebase-tools@15.39.0
```

Start the emulators in one terminal:

```sh
firebase emulators:start --project demo-briefready --only auth,firestore
```

Start FastAPI in a second terminal:

```sh
cd backend
set -a
. ./.env.example
if [ -f .env ]; then . ./.env; fi
set +a
.venv/bin/uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8000 --no-access-log
```

To enable live inference locally, create a git-ignored `backend/.env` and set `AI_PROVIDER` and the corresponding provider key. For Groq with NVIDIA fallback, set `AI_PROVIDER=groq`, `GROQ_FALLBACK=nvidia`, and both provider keys. Load only synthetic client requests when testing a hosted provider.

Start the frontend in a third terminal:

```sh
cd frontend
test -f .env.local || cp .env.example .env.local
npm run dev
```

Open [the local Vite app](http://127.0.0.1:5173/) or [the API documentation](http://127.0.0.1:8000/docs). The example environment points to the local Firebase emulators. See the [local runbook](phase-2-local.md#run-all-three-services) for emulator behavior and troubleshooting.

## Run the integration tests

Run the integration suite from the repository root:

```sh
(cd frontend && npx playwright install chromium)
bash scripts/check-integration.sh
```

The script starts Firebase Auth and Firestore emulators, runs backend tests, and exercises the browser workflow in Chromium with scripted analysis results. The integration suite requires no hosted inference keys. GitHub Actions runs it on pushes to `main` and on pull requests.
