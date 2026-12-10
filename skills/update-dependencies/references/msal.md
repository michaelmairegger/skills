# MSAL (`@azure/msal-browser`, `@azure/msal-angular`)

## Migrationsanleitungen

- msal-browser: `https://learn.microsoft.com/en-us/entra/msal/javascript/browser/v<ALT>-migration`. Die URL trägt die **alte** Version, `v4-migration` beschreibt also den Schritt v4 → v5.
- Dieselben Anleitungen liegen im Repository [microsoft-authentication-library-for-js](https://github.com/AzureAD/microsoft-authentication-library-for-js) unter `lib/msal-browser/docs/` (z. B. `v4-migration.md`), dort auch weitere Anleitungen wie `redirect-bridge.md`.
- msal-angular: `lib/msal-angular/docs/v<ALT>-v<NEU>-upgrade-guide.md` im selben Repository (z. B. `v5-v6-upgrade-guide.md`). Die Major-Version von msal-angular ist an msal-browser gebunden, siehe `peerDependencies`; beide gemeinsam aktualisieren.
- Angular-Beispielprojekte: `samples/msal-angular-samples/` im selben Repository.
