---
description: Show your applications and update one (applied, interview, offer…)
argument-hint: "[company] [applied|interview|offer|rejected|withdrawn]"
---

`drft <command>` below means `node "${CLAUDE_PLUGIN_ROOT}/skills/drft/scripts/drft.mjs" <command>`, run from the person's folder. It ships with this plugin, so it is never missing and never on the PATH. Load the drft skill first: it has the rules and file formats.

If a company and a status were given, run `drft track <app> <status>`. Then run `drft track` and show every application as a short table: company, role, status, applied date, and where its PDF is.

If there are no applications yet, say so and suggest /drft:tailor with a job description.

Request: $ARGUMENTS
