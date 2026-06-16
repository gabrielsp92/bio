# gabrielsoares.dev — personal bio

A single self-contained `index.html`. The page's photo, résumé PDF, fonts, and
rendering runtime are all inlined into that one file, so there is **no build step
and no `node_modules`** — Netlify just serves it.

> Note: the page loads its rendering engine (React) from a public CDN at runtime,
> so it needs an internet connection to display. That's always true for a hosted
> site, so it's a non-issue for Netlify.

## Repository layout

```
.
├── index.html      ← the entire site (self-contained)
├── netlify.toml     ← Netlify config (publish dir + headers)
└── README.md
```

## Deploy to Netlify

### Option A — Git (recommended)

1. Create a repo and push these files
2. In Netlify: **Add new site → Import an existing project**, pick the repo.
3. Leave the **build command empty** and set **publish directory** to `.`
   (the included `netlify.toml` already does this). Deploy.

### Option B — Drag & drop

Go to <https://app.netlify.com/drop> and drop this folder in. Done.

### Option C — Netlify CLI

```bash
npm i -g netlify-cli
netlify deploy --prod --dir .
```

## Custom domain (gabrielsoares.dev)

In Netlify: **Site configuration → Domain management → Add a domain** →
`gabrielsoares.dev`. Then either:

- **Use Netlify DNS** — point your registrar's nameservers to the ones Netlify
  shows, or
- **Keep your registrar's DNS** — add the `A` / `CNAME` records Netlify lists.

HTTPS (Let's Encrypt) is provisioned automatically once DNS resolves.

## Updating the content

This `index.html` is a compiled snapshot — don't hand-edit it. To change copy,
skills, photo, or the résumé, edit the source design and re-export a fresh
`index.html`, then commit and push (Netlify auto-deploys on push).
