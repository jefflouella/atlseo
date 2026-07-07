# ATL SEO

One-page site for the Atlanta search marketing community.

## Local development

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Deploy to Railway

**Live site:** [https://atlseo-production.up.railway.app](https://atlseo-production.up.railway.app)

**Railway project:** [railway.com/project/4035f81c-e885-435b-8997-1d5893113c0f](https://railway.com/project/4035f81c-e885-435b-8997-1d5893113c0f)

**GitHub repo:** [github.com/jefflouella/atlseo](https://github.com/jefflouella/atlseo)

The site is deployed via Railway CLI. To redeploy after changes:

```bash
git push origin main
railway up -d
```

Or connect the GitHub repo in the Railway dashboard (Project > Service > Settings > Source) for automatic deploys on push.

### Custom domain

1. In Railway: Project > Service > Settings > Networking > Add Custom Domain.
2. Add the CNAME record Railway provides to your DNS (e.g. `atlseo.org` -> Railway hostname).
3. Railway provisions SSL automatically once DNS propagates.

## Structure

- `index.html` - single page (hero, about, T-shirt CTA)
- `styles.css` - all styles
- `assets/` - logo and lifestyle photo
