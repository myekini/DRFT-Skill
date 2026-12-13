---
description: Tailor your resume to a job description, in your voice, without inventing facts
argument-hint: "[paste the job description or a link]"
---

`drft <command>` below means `node "${CLAUDE_PLUGIN_ROOT}/skills/drft/scripts/drft.mjs" <command>`, run from the person's folder. It ships with this plugin, so it is never missing and never on the PATH. Load the drft skill first: it has the rules and file formats.

Tailor the person's resume to this job. Follow its tailoring playbook: start the application with `drft new`, map every requirement, ask for the facts you need, propose edits, and run `drft check` before showing anything. Show the edits you can make from what's already there together with your questions, so they always get something to react to.

If DRFT isn't set up yet, run the setup first (the same steps as /drft:setup). If no job description was given, ask them to paste it.

When they accept, tell them where the PDF and Word files are, and give the fit numbers and real gaps in one line each.

Job: $ARGUMENTS
