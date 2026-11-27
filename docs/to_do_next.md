# to_do_next.md: immoizi (backend + apps)

State analysed on 2026-11-23. Repos: `immoIzi-BE` (Django 4.2.24 + GraphQL, Render free, branch `deploy/render` is what Render deploys), `immoizi-core` (shared Flutter package), `immoizi-AppManager` (landlords and agencies), `immoizi-App-user-tenant` (tenants). Nothing has changed since 25-27 September 2026.

How to read this: tasks are ordered. Each has what to do, where, and how to know it is done. Do P0 before anything else; P1 before real users; P2 and P3 when convenient. Work on a branch (`platform/<topic>`), never directly on `deploy/render` (a push there redeploys production on Render).

## Where things stand

- Backend: **62 tests pass** with `python manage.py test` (about 3.6 min); migrations match the models. `pytest` finds **0 tests** (see P2-1).
- Good already: authorization is per user and organization with ownership checks on mutations and uploads; the apps keep the token in secure storage; `render.yaml` sets HTTPS and secure cookies, `DEBUG=False`, a generated `SECRET_KEY`; the Docker image is non-root.
- Not on the platform: its own Django `User`, its own token; no SSO. In the migration order it comes after mainsUtiles (`docs/platform/MIGRATION_PLAN.md`).
- No CI in any of the four repos. No sign-up flow (accounts come from the admin or the demo seeder).

## P0: known vulnerabilities and public documents

- [ ] **P0-1. Update the vulnerable dependencies** (`pip-audit -r requirements.txt`: django 47, pillow 76, sqlparse 10, graphql-core 2, pygments 2, pytest 2).
  - Pillow 11.3.0 -> 13.0.0 (decodes uploaded images: highest risk), sqlparse -> 0.6.0, Pygments -> 2.20.0, pytest -> 9.0.3 (move pytest and Pygments to a dev requirements file: they are not needed in production).
  - graphql-core: the fix is only in a 3.3 release candidate; check what graphene-django 3.2.3 allows, decide, and note it.
  - **Django 4.2 -> 5.2 LTS** (4.2 has been out of security support since April 2026). Step by step (4.2 -> 5.0 -> 5.1 -> 5.2), running `python manage.py test` and `check --deploy` at each step; mind `USE_L10N` (removed in 5.0), `STATICFILES_STORAGE` and `DEFAULT_FILE_STORAGE` (replaced by `STORAGES`), django-cloudinary-storage and graphene-django compatibility.
  - Done when: `pip-audit` reports nothing fixable, 62 tests pass, a deploy to a staging Render service works.
- [ ] **P0-2. Lease documents are effectively public.** `products/views.py::upload_property_document` accepts any file type and size; `visibility='tenant'` is only a database field while the file URL is public (Cloudinary) or served by Django `serve` under `/media/` (no Cloudinary).
  - Validate extension, content type and size (allow list: pdf, jpg, png; size cap, e.g. 10 MB); reject everything else.
  - Store documents privately (Cloudinary `type=authenticated` / `private`, or a private bucket) and hand out a short-lived signed link only to the landlord, the organization's members and the tenant of that lease, through an authenticated endpoint or GraphQL field.
  - Stop serving `/media/` for documents in `immoizi/urls.py` (keep it only for public listing photos).
  - Tests: a stranger and an unrelated tenant get 403; the lease's tenant gets a link that expires; a `.html`/`.svg`/`.exe` upload is refused.
- [ ] **P0-3. Remove the demo seeding from the deployed service.** `render.yaml` sets `SEED_DEMO_DATA=True` (accounts `landlord_demo`, `tenant_demo`, `seeker_demo` with one shared `DEMO_PASSWORD`). Use it on a separate test service only; set it to `False` (or remove it) on the real one and delete the existing demo accounts and listings from the production database after checking nothing real depends on them.

## P1: before real users

- [ ] **P1-1. Throttle login.** `TokenAuth` (`products/schema.py`) has no lockout or rate limit. Add per-username and per-IP limits (for example 5 failures per 15 minutes per username, 60 per 15 minutes per IP) with a cache backend that is shared across workers (Redis, or the database cache if no Redis), and the same on any password reset. Test: the 6th wrong password in the window is refused even with the right one.
- [ ] **P1-2. Revocable tokens.** `products/middleware.py` signs `{user_id}` for 7 days: logout, password change and a stolen token change nothing. Options: (a) a `session` table with a random id in the token, checked on every request, revoked on logout and on password change; (b) short access tokens (15 minutes) plus a refresh token stored hashed with rotation (what `platform/auth` does); (c) go straight to the platform auth service (see P3-1). Whichever: add a `logout` mutation and a "sign out everywhere", and reduce the lifetime.
- [ ] **P1-3. Close the CSRF gap.** `/graphql`, `upload_property_media` and `upload_property_document` are `csrf_exempt` but still honour cookie sessions (admin, browser). Make API requests Bearer-only: in the middleware, ignore the session user unless a valid Bearer token is present, or enforce CSRF when a session cookie is used. Test: a cross-site POST with only a session cookie is refused.
- [ ] **P1-4. Restrict the shared data.** `CreateCategory` and `UpdateCategory` let any logged-in user change the global categories: staff or admin only. The legacy `CreateDescription` creates listings with no owner or organization: remove it, or require a landlord and set the owner.
- [ ] **P1-5. Limit GraphQL.** Depth and cost limit (for example a validation rule with a depth of 8), cap `first` (for example 50) and apply it everywhere, disable introspection in production. Check the N+1 queries on the nested listing types (`select_related`/`prefetch_related`).
- [ ] **P1-6. Android apps: HTTPS only and a real identity.** Remove `android:usesCleartextTraffic="true"` from both `AndroidManifest.xml` (keep it only in a debug manifest for a local backend); replace `com.example.immoizi_app_manager` and the tenant equivalent by real application ids; remove the default endpoint `https://immoizi-be.onrender.com/graphql` baked into `immoizi-core/lib/src/config/app_config.dart` in favour of required `--dart-define` values, and make sure no demo credentials are ever built into a release.
- [ ] **P1-7. HSTS and the deploy check.** Set `SECURE_HSTS_SECONDS` (start at 3600, then 31536000 once HTTPS is verified) in `render.yaml`; run `python manage.py check --deploy --fail-level WARNING` in CI.
- [ ] **P1-8. Dashboard cache.** `immoizi-core/lib/src/cache/dashboard_cache.dart` stores dashboard data (lease, payment and tenant details) unencrypted in `SharedPreferences`: move it to `flutter_secure_storage` or an encrypted database, clear it on logout, and keep only what is needed to show something offline.

## P2: engineering hygiene

- [ ] **P2-1. Make the tests discoverable.** `pytest` finds no test because the file is `products/tests.py`. Either add `pytest.ini` (`python_files = tests.py test_*.py`, `DJANGO_SETTINGS_MODULE = immoizi.settings`, with `pytest-django`) or document `python manage.py test` as the way. Then speed the suite up (it takes 3.6 minutes: use a fast password hasher in test settings).
- [ ] **P2-2. CI for all four repos** (GitHub Actions): backend: install, `check --deploy`, `makemigrations --check`, tests, `pip-audit`, and a build of the Docker image with a Trivy scan. Flutter: `dart format --set-exit-if-changed`, `flutter analyze`, `flutter test`, and a debug APK build (see the supermarket app's workflow for a working example, including the Gradle cache and retries for Maven 429 errors). The apps need `immoizi-core` as a sibling path: check out both repos in the job or publish the package.
- [ ] **P2-3. Clean the data model.** Remove the tutorial leftovers in `products/models.py` (`Tenant # grocery`, `Description # book`, `MyModel`, `Hotel`) with a migration, after checking nothing reads them; move `Description` towards a proper name (`Property`) only if the apps can follow.
- [ ] **P2-4. Production settings.** `settings.py` still carries the Django 3.2 docstring and `USE_L10N`; add a fail-closed check (refuse to start on Render without `SECRET_KEY` of 50+ characters, `ALLOWED_HOSTS`, `DATABASE_URL`, and with `CORS_ALLOW_ALL_ORIGINS` on); structured logs that never contain tokens or phone numbers (same as the platform kit's `RedactingFilter`); a `/readyz` that checks the database.
- [ ] **P2-5. Backups and the free plan.** Render's free service sleeps and its disk is wiped at each deploy: confirm the Postgres provider's backups (Neon/Render), do one restore test, and write down the plan for a paid instance before real users.
- [ ] **P2-6. Sign-up and account recovery.** There is no sign-up flow: decide how landlords and tenants get accounts (invitation by the landlord, phone number plus code like the other products) before the apps go to a store.

## P3: later

- [ ] **P3-1. Move onto the platform** (`docs/platform/MIGRATION_PLAN.md`, after the Django upgrade): product `immoizi` in the auth service (roles: landlord, tenant, agent, manager, platform admin), SSO with `regisse_kit.sso` and `regisse_kit.django_observability`, own database and role on the shared Postgres (`new-product.sh immoizi --postgis` only if maps are needed), Cloudinary stays at first. Do not cut over infrastructure and SSO at the same time; keep `deploy/render` as the fallback for 7 days.
- [ ] **P3-2. Apps for the stores:** icons and names, privacy policy, data-protection declaration (leases and tenants' personal data), Play closed test.
- [ ] **P3-3. Offline mode and push notifications** for maintenance requests and rent due dates.

## Decisions needed from the owner

1. Documents: Cloudinary private delivery, or move documents to R2/S3 with signed links?
2. Tokens: patch the current scheme (P1-2 a or b) or go straight to the platform auth service (P3-1) and skip the interim work?
3. Is the Render free service the real production, or only a test deployment? (It decides how urgent P0-3 and P2-5 are.)
4. Staging: a second Render service for testing Django upgrades?
