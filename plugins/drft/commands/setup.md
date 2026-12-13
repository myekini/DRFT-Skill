---
description: Set up DRFT with your resume (attach a PDF, Word file or paste the text)
argument-hint: "[path to your resume, or attach it]"
---

`drft <command>` below means `node "${CLAUDE_PLUGIN_ROOT}/skills/drft/scripts/drft.mjs" <command>`, run from the person's folder. It ships with this plugin, so it is never missing and never on the PATH. Load the drft skill first: it has the rules and file formats.

Set up the person's resume. Follow its import steps exactly: extract the original text, write `drft/resume.md`, run `drft init` with `--source`, and fix anything the import check reports.

Then run `drft lint` and, in plain words, name the three fixes that would help most. Offer to make them, asking for any missing facts first.

If they also gave a job description or asked you to tailor, don't stop here: carry on with the skill's tailoring playbook in the same turn (`drft new`, the requirement map, the edits you can already make, and your questions). Otherwise end with the next step: paste a job description and run /drft:tailor.

If they gave no resume, ask them to attach their PDF or Word file, or paste the text.

Resume: $ARGUMENTS
