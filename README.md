# Level Up score mirror

A public GitHub Pages repository that republishes the Level Up score board, because VRChat trusts
`*.github.io` but not `*.workers.dev`. `scores.json` shows player display names publicly.

## Set up (once)

1. Create a **public** repository `levelup-score-mirror` and push this folder to its `main` branch,
   committing with the account's GitHub noreply address. No secrets go in it.
2. Repository Settings > Pages > Deploy from a branch > `main`, folder `/`.
3. Actions tab > "Mirror Level Up scores" > Run workflow, to check it works.

The world reads `https://<account>.github.io/levelup-score-mirror/scores.json`.

A new score reaches this file in about 10 minutes (GitHub may run schedules late), and the world
re-reads it every 5 minutes.

## Removing it

Delete the repository. The boards then show only the scores made in the current instance.
