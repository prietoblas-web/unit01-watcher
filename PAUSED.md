# PAUSED

The watcher is switched off. The wall it reported to has been taken down, so the
probe is paused to avoid false alarms. Nothing was deleted.

- Built: 29 Dec 2026, branch `dms-pause`
- Switched off: 29 Dec 2026, 10:20 Sydney time (probe disabled, wall PAUSED)

## What is off

- The `probe` workflow is **disabled** (the file is kept). Nothing is probed and no
  alert is sent.
- The Pages wall shows **PAUSED** (`docs/status.json` has `"overall": "paused"`).
- The push check is paused on the agent side, and its notifications are off.

`keepalive` stays enabled, so the schedule survives for later.

## Switching it back on

1. Turn the agent side back on first, and wait for a successful push ping.
2. Revert the PAUSED commit, so the wall reads live status again.
3. `gh workflow enable probe -R prietoblas-web/unit01-watcher`
4. Run the probe once by hand (`gh workflow run probe -R prietoblas-web/unit01-watcher`).
   Check that it reports `alive`.

Known issue: from 21 Dec 2026 the probe reported `silent` on every run. It cleared on its
own on 29 Dec 2026 at 06:31 Sydney time (last run before the pause: `alive`). The cause was
not found, so check the first manual run in step 4.
