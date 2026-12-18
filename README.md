# Deep Rough

A daily golf trivia game: name anything that fits the prompt, and the rarer your correct answer, the better your score.

- `index.html` is the whole game.
- `days/YYYY-MM-DD.json` holds each day's researched round (Chicago time). A new file is added every night; if a day's file is missing, the game uses its built-in questions.
- `.github/workflows/publish-rounds.yml` copies new round files that the nightly task pushes to a `claude/` branch onto main, so they go live.
- `.nojekyll` tells GitHub Pages to serve the files as they are.
