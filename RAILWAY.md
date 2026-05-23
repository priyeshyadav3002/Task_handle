Deploying to Railway — quick steps

1) Push your repo to GitHub (or use local with Railway CLI).

2) Create a Railway project and connect your GitHub repo, or from terminal run:

```bash
# Install Railway CLI if needed
npm install -g railway
railway login
railway init    # follow prompts to create a new project
railway link    # link to an existing project or skip when using web UI
```

3) Configure environment variables in Railway (Project Settings → Variables) or via CLI:

```bash
railway variables set MONGODB_URI "mongodb+srv://<USER>:<PASSWORD>@cluster0..."
railway variables set NEXTAUTH_SECRET "<your-nextauth-secret>"
railway variables set NEXTAUTH_URL "https://<your-railway-service>.up.railway.app"
```

4) If you want Railway-hosted MongoDB, add the Mongo plugin in the Railway UI and copy its connection string to `MONGODB_URI`.

5) Build & Deploy
- If you connected via GitHub, Railway will build on push. Ensure build command is `npm run build` and start command is `npm start` in project settings.
- To deploy locally with Docker (Railway will build your Dockerfile automatically):

```bash
railway up        # runs local deploy and pushes image
```

6) After deploy, open project URL (Railway shows it) and set `NEXTAUTH_URL` to that URL.

Notes & tips
- Keep `.env.local` out of git.
- Use a secure `NEXTAUTH_SECRET` (openssl rand -base64 32).
- If you use Railway Mongo plugin, whitelist is handled by Railway.

If you want, I can:
- Add GitHub Action for CI/CD (push → Railway) or
- Run the Railway CLI commands here if you provide temporary Railway CLI auth token (not recommended). 

Tell me which option you prefer and whether you want a GitHub Action added.