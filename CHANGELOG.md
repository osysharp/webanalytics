# Osysharp.WebAnalytics — changes

## 1.0.0
- Grouped into classes (`osy restructure`), one declaration per file. Calls move:
  - `AnalyticsConfiguration()` → `AnalyticsConfig.Current()`
- `AnalyticsConsentBar` is the kit's own now (`internal`): `Analytics()` draws it whenever the provider needs consent.
- `Analytics(…)`, `AnalyticsSetup`, `AnalyticsProvider`, `AnalyticsEvent` and `AnalyticsItem` keep their names.
- A project moves when it bumps the kit: `use Osysharp.WebAnalytics@1;`, then the call above.
