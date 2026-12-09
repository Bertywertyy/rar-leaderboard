# RAR Benchmark Leaderboard

Team leaderboard for comparing our RAR (Redundancy Addition and Removal) implementations
on the ITC'99 circuits **b17, b18, b19**. Each person uploads the `<circuit>_result.json`
made by `tools/submit.py` from the satrar team kit, and the page ranks the entries.

Live page: https://claude.ai/artifact/6YtaEghADGP1rhjuPEUPrq

## How it works

- Everything is in one file: `index.html`, with plain HTML, CSS and JavaScript and no build step.
- It runs as a **Claude artifact**. The data and the login come from the artifact runtime:
  - `db.collection("results")` holds one document per person, keyed by user id.
    Anyone can read it, and you can only write your own document.
  - `db.doc("config")` holds the settings. Anyone can read it, and only the owner can change it.
  - `user.me()`, `user.id()`, `user.isOwner()` and `user.profiles()` give the visitor's
    identity and name.
- Opening `index.html` straight from disk or from GitHub Pages will **not** load any data,
  because those runtime objects only exist inside claude.ai.

## Scoring rules (keep these fair)

- Results that are disqualified or unverified never set the "best" value for a measure.
- Each per-measure score is capped at 100%.
- An entry is rejected if more than 1% of its ABC checks are undecided.
- ABC counts are converted to numbers before use, because some submissions send them as strings.

## Working together

1. Make a branch, edit `index.html`, and open a pull request.
2. After it is merged, **any teammate with edit access to the artifact** can publish it.
   In Claude (Claude Code or claude.ai), ask: *"Publish index.html from rar-leaderboard to the
   artifact https://claude.ai/artifact/6YtaEghADGP1rhjuPEUPrq"*. The live page updates for everyone.
3. Always publish from an up-to-date `main` (`git pull` first). Otherwise you can overwrite
   someone else's change on the live page.

Edit access is given from the artifact's **Share** menu:
- Choose **Editor** for teammates outside the organization.
- Choose **Contributor** for teammates in the same organization.

Note: in the page's data rules, the leaderboard settings (`config`) can still be changed only by
the artifact owner. Editing and publishing the page code does not need that.
