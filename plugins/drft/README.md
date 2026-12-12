# DRFT

Tailor your resume to a job without losing your voice.

Give DRFT your resume and a job description. It puts your most relevant work first, strengthens vague lines and cuts AI slop. When a line needs a detail you haven't given, it asks. You accept or reject every edit.

## Install

In Claude Code:

```text
/plugin marketplace add myekini/drft-skill
/plugin install drft@drft
```

Requires Node 18 or later.

## Use

| Command | What it does |
|---|---|
| `/drft:setup` | Imports your resume from a PDF, Word file or text |
| `/drft:tailor` | Suggests edits for a job description, checks them and exports the version you accept |
| `/drft:status` | Shows every application and updates its status |

You can also ask in plain words: "Set up DRFT with my resume."

## What you get

- **Edits in your voice.** DRFT measures how you write and warns when an edit drifts from it or uses AI filler.
- **Your structure.** Job titles, employers, dates and degrees stay as you wrote them.
- **Nothing invented.** A script blocks numbers, tools, titles and scope that aren't in your resume or the facts you confirmed.
- **Files to send.** A PDF, a Word file and notes on what changed for each job.
- **A record of every application.** Each job keeps its own version and status. Your original is never overwritten.

## What it runs and what it shares

- **Local scripts.** The plugin runs its own Node scripts, which are plain source in `skills/drft/scripts`. They have no dependencies, use no AI and make no network requests.
- **Local files.** It reads the resume you give it and writes to a `drft/` folder in your project. That folder holds your contact details, so keep it out of public repositories.
- **PDF export.** It opens an installed Chrome, Edge, Chromium or Brave in the background to print a local page, using a temporary profile that it deletes afterward. Without one of those browsers, you still get the Word file and a page you can print.
- **Your AI model.** Claude reads your resume and the job description to suggest edits, under your Claude plan's privacy settings. DRFT has no server, account or tracking.

## Limits

The checker follows rules. It can miss a claim or flag a good line. A clean check means an edit matches what you gave it, not that it's true. Read every edit before you send your resume.

[Full documentation](https://github.com/myekini/drft-skill) · [Report a problem](https://github.com/myekini/drft-skill/issues) · MIT licensed
