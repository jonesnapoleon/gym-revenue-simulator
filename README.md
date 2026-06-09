# gym-revenue-simulator

Interactive 10-year financial model for a gym in Komplek Graha, Medan.
Single self-contained `index.html` — no build step, no dependencies, no CDN.
Drag the variables (members, price, churn, PT, costs, your capital) and watch
the cash runway, payback, and return-vs-bond verdict update live.

## Run locally
Just open `index.html` in a browser. That's it.

## Deploy
Static site. Vercel serves `index.html` automatically — no framework config needed.

### One-shot: GitHub repo + Vercel deploy
Requires the GitHub CLI (`gh`) and Vercel CLI (`vercel`) installed and logged in:

```bash
gh auth login        # once, if not already
npm i -g vercel       # once, if not already

# from inside this folder:
gh repo create gym-revenue-simulator --public --source=. --remote=origin --push
vercel deploy --prod --yes
```

`gh repo create --source=. --push` creates the GitHub repo and pushes in one call.
`vercel deploy --prod --yes` uploads the current folder and returns a live URL.

### Auto-deploy on every push (optional)
Link the repo so Vercel rebuilds on `git push`:

```bash
vercel link --yes
vercel git connect
```

## Files
- `index.html` — the simulator
- `vercel.json` — clean URLs, no trailing slash
- `.gitignore`
