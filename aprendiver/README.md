# Privacy policy page

`index.html` is the app's privacy policy (Spanish and English on one page). It is
a single file: no fonts, scripts or trackers from other sites.

## Before publishing: fill in the placeholders

| Placeholder | What to put |
|---|---|
| `{{APP_NAME}}` | The app's name as on Google Play |
| `{{PACKAGE_NAME}}` | `com.avetris.<name>` |
| `{{LEGAL_NAME}}` | Your legal name or company name (Play requires the developer to be identifiable) |
| `{{COUNTRY}}` | Country of the developer |
| `{{CONTACT_EMAIL}}` | The support email shown on the Play listing |
| `{{MAESPECIAL_URL}}` | The Maespecial website |
| `{{DATA_AUTHORITY}}` | For Spain: Agencia Española de Protección de Datos, www.aepd.es |

Search the file for `{{` to check none are left.

## Publish on GitHub Pages

1. Create a **separate public repository** (for example `Avetris/privacy`); the app repository can stay private.
2. Put `index.html` in it, at the root or in a folder named after the app.
3. Settings → Pages → Deploy from branch → `main` / root.
4. The address will be `https://avetris.github.io/privacy/` (or `.../privacy/<app>/`).
5. Put that address in `PrivacyPolicyUrl` of `source/setting_files/AppSettings.json` (then rebuild and upload `config/app_config.json`, see `tools/build_app_config.py`), in the Play Console (App content → Privacy policy) and on the store listing.
6. When the text changes, update the date in the page and raise `PrivacyPolicyVersion` in the same AppSettings so every family sees the welcome screen once more.

## Keep it true

The policy describes what the app does today: Google Play Games sign-in and saved games
(the progress lives in the family's Google account; no usage events are sent), child-directed AdMob ads (rated G, no `AD_ID`), Google Play
billing and the in-app review prompt, plus the internet permission only. If any of
that changes (a new SDK, a new permission, new data), update this page and the three
lines of the in-app welcome screen (`PRIVACY.POINT_*` in `translation.csv`).

This text is a careful draft, not legal advice.
