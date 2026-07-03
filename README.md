# Portfolio site

Single static HTML file, no build step, no dependencies — deploys to
GitHub Pages in about two minutes.

## Deploy to GitHub Pages

```bash
# 1. Create a new repo on GitHub (e.g. "portfolio" or "<your-username>.github.io")
# 2. From this folder:
git init -b main
git add -A
git commit -m "portfolio: initial site"
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then in the GitHub repo: **Settings → Pages → Source: Deploy from a
branch → Branch: `main` / root**. Your site will be live at
`https://<your-username>.github.io/<repo-name>/` within a minute or two.

If the repo is named exactly `<your-username>.github.io`, it will be
served at the root domain (`https://<your-username>.github.io/`)
instead — that's the more professional-looking URL for a portfolio.

## Before you publish

- [ ] Swap the GitHub link placeholders in `index.html` (search for `href="#"` and `target="_blank" rel="noopener" href="https://github.com/"`) with your real GitHub profile and the InvoiceFlow repo URL
- [ ] Confirm the email address in the footer/CTA is the one you want clients to use
- [ ] After pushing InvoiceFlow, link directly to its README and to `BUGS_FOUND.md` from the "Flagship project" section
