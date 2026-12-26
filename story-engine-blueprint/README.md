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

## Rating engine & separation
- Intended rating runs G → PG → PG-13 → R → NC-17 → X → XXX, with a heuristic classifier that scans the blueprint and reports a minimum rating with its signals. The classifier advises; human review decides.
- **Hard separation:** X / XXX (and NC-17) material is adult-only, in an adult-only separated place with an 18+ gate. It must never be published in a PG or general place. The export gate blocks a rating/destination mismatch.
- **Adult boundaries:** adult-rated material involves lawful, consenting adults (18+) only. No minors, no implied minors, no aging-up. The gate blocks adult export when minor references are detected, and requires the adult-only confirmation before NC-17 / X / XXX export.
- Adult exports are filename-labelled `ADULT-ONLY-<rating>-…` so they cannot be mistaken for general-audience files.

## Editions
- **Giveaway / download edition (`index.html`)** — single HTML file, no dependencies, works offline. No AI included. Optional AI: add your own key (bring-your-own-key); it stays in your browser session and goes only to your provider. Price set by Roger, Dec 25, 2026: **$10** (2 Federation tokens). Each buyer may give **one free copy to a friend** for their own pleasure, including lawful adult literature under the rating separation rules above.
- **Federation edition (`federation.html`)** — same blueprint, AI drafting wired to Hydra, the Federation mind, proposal-only. This is the advancing, evolving Federation version; the giveaway stays frozen and dependency-free.
- Write whatever is lawful, for the public or for your own pleasure. Rating separation always applies: adult-only material stays in adult-only places.
