# Contributing to ARA 2831 — Archaeologist · Coins

Thank you for helping this local-first, trilingual (EN/PT/ES) history and heritage agent grow.

## Principles
- **Local-first:** `index.html` must keep working offline, with no account, server, tracking or required network calls. Field notes stay on the device unless exported by the user.
- **i18n parity:** every user-facing string and document change lands in English, Portuguese and Spanish together; keep the three READMEs structurally aligned and mirror guide/scenario sections.
- **Context is evidence:** coin examples must state context, stratigraphy and associated finds when known, distinguish single finds from hoards, and never invent find-spots, permits or provenance.
- **Responsible practice:** respect excavation law, treasure-reporting channels and site protection; no guidance that encourages illegal detecting or unrecorded removal.

## Development
1. Open `index.html` directly in a browser — there is no build step.
2. Run before committing:

   ```bash
   node tests/run.mjs
   ```

   It checks required files, README i18n parity and page references.
3. Keep commits small, one logical change each, and preserve semantic HTML, keyboard access and contrast.

## Pull requests
Describe the change, languages updated, and paste the `node tests/run.mjs` result. CI runs the same command on push and pull requests.
