# Story Engine Blueprint

A content-neutral scaffold for fiction-generation pipelines. Single static HTML file, no build step.

## Publish
1. Push this folder to GitHub.
2. Settings → Pages → Source: `main` / `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/`.

## Use
- Fill the form; it autosaves to browser localStorage.
- **Export JSON** produces a file matching `schema/blueprint.schema.json`.
- **Import JSON** loads a saved blueprint.
- **Print / PDF** gives a clean printed copy.

## Adapting to a genre
The skeleton is identical across genres. Domain framing lives in:
- §1 `genre / subgenre`, `tone & register`
- §2 `banned moves / clichés`
- §4 scene cards (goal / obstacle / turn / outcome / sensory palette)

Quality comes from §§3–7 — state tracking, scene turns, continuity log, revision loop — not from the genre label.

## Feeding an engine
The exported JSON is the contract. A pipeline can read `project`, `voice`, `characters`, `scenes`, and `continuityLog` directly; assemble the draft prompt from `prompt.draftPrompt`; and run drafts through `rubric` for the revision pass.
