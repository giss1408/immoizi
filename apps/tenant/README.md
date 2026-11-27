# Immoizi User Tenant App

Flutter mobile frontend for real-estate seekers and tenants.

## Features

- Public property browsing through `publicDescriptions`
- Tenant dashboard through `myTenantProperties`
- Tenant payments, tenant-visible documents, and maintenance requests
- French-first mobile interface
- Configurable GraphQL endpoint and bearer token from the app screen

## Run

Shared code lives in [`packages/immoizi_core`](../../packages/immoizi_core) (path dependency `../../packages/immoizi_core`).

From the repository root:

```bash
cd apps/tenant
flutter pub get
flutter run
```

### Configuration

Set at build time with `--dart-define`:

| Key | Default | Purpose |
| --- | --- | --- |
| `IMMOIZI_ENDPOINT` | `https://immoizi-be.onrender.com/graphql` | GraphQL endpoint |
| `IMMOIZI_DEMO_USERNAME` | empty | Pre-fills the login form (development only) |
| `IMMOIZI_DEMO_PASSWORD` | empty | Pre-fills the login form (development only) |

```bash
flutter run \
  --dart-define=IMMOIZI_DEMO_USERNAME=tenant_demo \
  --dart-define=IMMOIZI_DEMO_PASSWORD=...
```

To use a backend running on your computer instead, pass `--dart-define=IMMOIZI_ENDPOINT=http://127.0.0.1:8000/graphql`; on a USB-connected Android phone, `adb reverse tcp:8000 tcp:8000` makes `127.0.0.1` reach it.

### Session

After signing in, the bearer token is kept in the platform keystore (`flutter_secure_storage`), so the app stays signed in across restarts until the token expires (7 days on the backend). Logging out deletes the token and the cached dashboard.

## Test

```bash
flutter test
```
