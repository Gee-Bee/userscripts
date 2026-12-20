# userscripts

Personal userscripts and cold backups of selected third-party scripts.

## Scripts

| Script | Scope | Source / Notes |
| --- | --- | --- |
| [example.user.js](https://raw.githubusercontent.com/Gee-Bee/userscripts/main/example.user.js) | both | Own script |
| [strava-custom-maps.user.js](https://raw.githubusercontent.com/gr4v1ty69/strava-scripts/main/strava-custom-maps.user.js) | both | MIT; cold backup in [`backup/`](backup/strava-custom-maps.user.js) |
| [strava-route-planner-for-all.user.js](https://raw.githubusercontent.com/gr4v1ty69/strava-scripts/main/strava-route-planner-for-all.user.js) | desktop | MIT; cold backup in [`backup/`](backup/strava-route-planner-for-all.user.js) |

Scope values: `desktop` (Violentmonkey), `iOS` (wBlock), `both`.

## Sync

- Desktop (Chrome / Firefox) and iOS (Safari / wBlock) use their own native sync mechanisms — intentionally separate so each platform only keeps the scripts it needs.
- Installed scripts auto-update from their `@updateURL` / `@downloadURL`.
- This README is the manual checklist for adding or removing scripts.
- Keep filenames in `main` stable after publishing (they are public update URLs).

## Editing & testing

Edit own scripts directly in the local repo checkout — do not leave unpushed edits in the Violentmonkey or wBlock editor (a higher remote `@version` will overwrite them).

1. Edit `<script>.user.js` locally.
2. Open/drop the local file in Violentmonkey with external-edit tracking enabled (keep that tab open while testing; in Chrome, allow file URL access for Violentmonkey once in `chrome://extensions`).
3. Save to auto-reload and test in the browser.
4. Bump `@version` (required for VM/wBlock to pull updates), then `git commit && git push`.

## Third-party backups

Files in `backup/` are cold snapshots kept in case an upstream repository disappears. Their original `@updateURL` / `@downloadURL` are intentionally left untouched so live updates continue coming from upstream. Check the license before adding a script to this public repo.