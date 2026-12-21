# Contributing to ARA 2909 — Home Guardian · Garden

Thanks for helping this local-first, trilingual garden guardian grow.

## Ground rules
- **Local-first:** no accounts, tracking, cloud cameras or network calls for core features. Safety notes, travel plans and key holders stay on the device.
- **i18n parity:** every user-facing string exists in EN, PT-BR and ES across `README.md`, `README.pt-BR.md`, `README.es.md` and `docs/guide.md`.
- **Guardian focus:** locks, lighting, safe storage, children and pets, storm preparation and privacy.

## Develop and test
1. Open `index.html` directly; there is no build step.
2. Run before committing:

   ```bash
   node tests/run.mjs
   ```

3. CI runs the same command on Node 20 for every push and pull request.

## Pull requests
- Small, descriptive commits; update `CHANGELOG.md` for user-visible changes.
- Test narrow (phone) and wide layouts; screenshots welcome.
- Never commit personal data: real addresses, key locations, alarm codes or travel dates.
