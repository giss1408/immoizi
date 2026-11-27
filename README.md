# immoizi

Rental property management for Côte d'Ivoire: landlords and agencies manage listings, leases, rent and maintenance; tenants and seekers browse, apply and follow their lease.

## Layout

| Path | What | Was |
|---|---|---|
| `backend/` | Django + GraphQL API | `immoIzi-BE` (branch `deploy/render`) |
| `apps/manager/` | Flutter app for landlords and property managers | `immoizi-AppManager` |
| `apps/tenant/` | Flutter app for seekers and tenants | `immoizi-App-user-tenant` |
| `packages/immoizi_core/` | Shared Flutter package: models, API client, theme, widgets | `immoizi-core` |
| `render.yaml` | Render Blueprint for the backend | `immoIzi-BE/render.yaml` |
| `docs/to_do_next.md` | Open tasks (written before the merge: repo names there are the old ones) | |

## Run

```bash
# backend (Python 3.12, SECRET_KEY set in backend/immoizi/.env, see backend/.env.example)
cd backend && pip install -r requirements.txt
cd immoizi && python manage.py migrate && python manage.py runserver

# an app
cd apps/tenant && flutter pub get && flutter run
```

## Test

```bash
cd backend/immoizi && python manage.py test
for d in packages/immoizi_core apps/manager apps/tenant; do (cd $d && flutter pub get && flutter analyze && flutter test); done
```

## History

The four former repositories were merged with their history, each moved under its folder, so commit hashes differ from the originals. The old SQLite database and compiled Python files were removed from the history.

`branding/manager` and `branding/tenant` hold the former `integration` branches (app icons and animated splash screen, 2026-10-01). They are not merged into `main`: `lib/main.dart` conflicts in both apps.
