# Immoizi Core

Shared Flutter package used by `apps/manager` and `apps/tenant`.

## Contents

- `GraphQLClient`, login mutation and JSON parsing helpers
- `DashboardCache` for the offline dashboard payload
- `Property` model, `PropertyFilters` and the filter sheet
- Ivory theme and app shell widgets (header, drawer, bottom bar, connection card, search bar)
- Media viewers (video, image gallery) and the interest-request chat

## Usage

The apps depend on it by path:

```yaml
dependencies:
  immoizi_core:
    path: ../../packages/immoizi_core
```

```bash
flutter pub get
flutter test
```
