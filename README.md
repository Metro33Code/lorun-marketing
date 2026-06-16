# Lorun landing page

The marketing site for [lorun.ai](https://lorun.ai) — an AI tutor that connects
to a student's Canvas/Google Classroom courses. Plain HTML/CSS, no framework, no build step.

## Files

| File | What it is |
|------|------------|
| `index.html` | The landing page (header, hero, how it works, comparison, email capture, footer) |
| `styles.css` | All styling + the brand design system (colors are CSS variables at the top) |
| `privacy.html` / `terms.html` | Stub legal pages (so the footer links don't 404) |
| `netlify.toml` | Netlify config — static publish, no build command |
| `.gitignore` | Ignores `.DS_Store`, editor folders, `.netlify/` |

## Editing copy

All copy lives directly in `index.html` — open it and edit the text between the
tags. The sections are clearly commented (`<!-- ── Hero ── -->`, etc.).

To change brand colors, edit the CSS variables in the `:root` block at the top of
`styles.css` — every element references them, so one change re-themes the site.

## Preview locally

No build needed. Either open `index.html` in a browser, or serve it:

```bash
cd Lorun-marketing
python3 -m http.server 8000
# then visit http://localhost:8000
```

> Note: the email form only **records submissions when deployed to Netlify** —
> Netlify Forms is processed server-side at their edge. Locally the form will
> appear to submit (and show the thank-you) but nothing is stored.

## The email form (how leads are captured)

The "Notify me" form uses **[Netlify Forms](https://docs.netlify.com/forms/setup/)**:

- Netlify auto-detects the form via the `data-netlify="true"` attribute and the
  hidden `form-name` field, then stores every submission.
- A honeypot field (`bot-field`) filters out basic spam bots.
- A little JS submits the form via `fetch` so the visitor stays on the page and
  sees an inline "you're on the list" message. If JS is disabled or the request
  fails, it falls back to a normal POST (Netlify's default success page).

**Where submissions show up:** Netlify dashboard → your site → **Forms** → `notify`.
You can also set up email/Slack notifications there (Forms → Settings & usage →
form notifications). Free tier covers 100 submissions/month.

## Deploy

Pushing to the connected GitHub repo's default branch auto-deploys via Netlify.
There's no build step, so deploys are near-instant.

## TODOs

- Replace the `Contact` email (`derinscottlowe@gmail.com`) if a support address is preferred.
- Add a real `og-image.png` (1200×630) for social sharing — the meta tag points
  at `/og-image.png` but the file doesn't exist yet.
- Flesh out `privacy.html` and `terms.html` before public launch.
- Re-add a "Sign in" link (header) pointing at the real dashboard URL once there's
  a place to sign in — removed for now since the app login isn't live yet.
