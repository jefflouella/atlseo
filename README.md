# ATL SEO

One-page site for the Atlanta search marketing community.

## Local development

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Deploy to Railway

1. Push this repo to GitHub (`jefflouella/atlseo`).
2. In [Railway](https://railway.com), create a new project and connect the GitHub repo.
3. Railway detects Node.js and runs `npm start` (serves static files via `serve`).
4. After deploy, open the generated `*.up.railway.app` URL to verify.

### Custom domain

1. In Railway: Project > Service > Settings > Networking > Add Custom Domain.
2. Add the CNAME record Railway provides to your DNS (e.g. `atlseo.org` -> Railway hostname).
3. Railway provisions SSL automatically once DNS propagates.

## Structure

- `index.html` - single page (hero, about, T-shirt CTA)
- `styles.css` - all styles
- `assets/` - logo and lifestyle photo
