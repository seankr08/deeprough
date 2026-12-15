# Deep Rough

A daily golf trivia game: name anything that fits the prompt, and the rarer your correct answer, the better your score.

- `index.html` is the whole game.
- `days/YYYY-MM-DD.json` holds each day's researched round (Chicago time). A new file is added every night; if a day's file is missing, the game uses its built-in questions.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## Writing questions

Questions should feel like a broad category with room to dig deep:

- **Big answer pools.** Aim for 50+ accepted answers, and 100+ when the category allows. Wrong answers are rejected, so a correct but obscure answer missing from the list gets turned down. Drop any category that can't reach about 35.
- **Mix three shapes in a round:** a broad list ("Name a famous golf course"), a list with one twist ("a men's major champion born outside the United States"), and wordplay or crossover ("a word that comes right after 'golf'", "a celebrity known for playing golf").
- **A long tail of weights.** A few obvious answers carry most of the weight, and most entries sit under 1 so deep cuts score as eagles and aces.
- **Generous aliases** for nicknames, spellings and short forms.
