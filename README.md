# NRE Device Status Dashboard (Django)

A small Django web app that renders a single dashboard page listing network devices and their operational status.
The dashboard fetches device data from a **mock API endpoint** exposed by the same app at `GET /devices`.

## Project layout

- `devices/views.py` – dashboard page + mock API endpoint
- `devices/api_client.py` – HTTP client wrapper (easy to mock in tests)
- `devices/services.py` – orchestration (API call + optional fallback)
- `devices/repository.py` – in-memory device data source (matches the assignment spec)
- `devices/tests/` – pytest test suite (positive + negative cases)

## Prerequisites

- Python 3.10+ recommended (3.11/3.12 also fine)

## Setup

```bash
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
# .venv\Scripts\activate  # Windows (PowerShell)

pip install -r requirements.txt
```

(Optional) Create the SQLite DB (not required for this app, but keeps Django happy):

```bash
python manage.py migrate
```

## Run the application

```bash
python manage.py runserver
```

- Dashboard: `http://127.0.0.1:8000/`
- Mock API: `http://127.0.0.1:8000/devices`

## Run tests

```bash
pytest
```

The tests **do not** make real network calls. The HTTP call to the API is mocked with `unittest.mock.patch()`.

## Configuration

Environment variables (all optional):

- `DEVICES_API_URL` – override the API URL the dashboard calls (defaults to the local `/devices` route)
- `DEVICES_API_TIMEOUT_SECONDS` – request timeout (default: `2.0`)
- `DEVICES_FALLBACK_ENABLED` – `1`/`0` to enable/disable static fallback behavior (default: `1`)
- `DJANGO_SECRET_KEY` – secret key (default is dev-only)
- `DJANGO_DEBUG` – `1`/`0` (default: `1`)

## Notes on design choices

- I keep the API client (`DeviceAPIClient`) small and explicit, with a single responsibility: call the endpoint and validate the payload.
- I keep orchestration (`DeviceService`) outside views so it’s unit-testable.
- I use an in-memory repository so the mock API has a single source of truth and the dashboard can optionally fall back when the API call fails.
