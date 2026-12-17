# Ascend

The pub quiz that climbs to Heaven. Type your answers, rise through the sky in a hot-air balloon, and try not to sink to Hell.

## What’s in it

- **Solo climb:** four rounds of five questions plus a music round of five real song clips, then the Final Burn bonus round. Questions get harder as you climb.
- **Daily climb:** the same 25 questions for everyone each day.
- **Name That Tune:** four rounds of real song clips, one decade per round.
- **1,293 quiz questions** (`questions.json`) and **170 songs** (in `index.html`).

The whole game is one page (`index.html`) plus `questions.json`. There’s nothing to build or install.

## Putting it online with GitHub Pages (free)

1. Make the repository public: **Settings → General → Danger Zone → Change visibility → Public**. Free GitHub accounts can only host Pages from public repositories.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, the branch to **main** and the folder to **/ (root)**, then press **Save**.
4. After a minute or two the page shows your link, which looks like `https://<your-username>.github.io/ascend-quiz/`.

## Song clips

The music round plays 30-second previews from Apple Music. Each player’s browser looks up the song with Apple’s public search service and plays Apple’s preview. The game links back to each song on Apple Music. Check Apple’s terms for using previews before promoting the site widely.

If a song has no preview, the game swaps in a different song. If previews can’t be reached at all, it carries on with regular quiz questions.

## Running it on your own computer

Opening `index.html` straight from a folder won’t load `questions.json`. Serve the folder instead, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
