# Carbon Insight Dashboard — Netlify Deployment

## Folder Structure

```
netlify-deploy/
├── index.html                        ← The dashboard (no API key inside)
├── netlify.toml                      ← Netlify build & headers config
├── netlify/
│   └── functions/
│       └── gemini.js                 ← Serverless proxy (key lives here, server-side)
└── README.md
```

## How the Security Works

The Gemini API key is **never** in the HTML file.

- The browser calls `/.netlify/functions/gemini` (your own Netlify function)
- The Netlify function reads the key from an **environment variable** and forwards the request to Google
- The key never leaves Netlify's servers — it is invisible to anyone viewing the page source

## Deployment Steps

### 1. Push to GitHub
Create a new GitHub repository and push this entire folder:
```bash
git init
git add .
git commit -m "Initial deployment"
git remote add origin https://github.com/YOUR_USERNAME/carbon-insight-dashboard.git
git push -u origin main
```

### 2. Connect to Netlify
1. Go to https://app.netlify.com
2. Click **Add new site → Import an existing project**
3. Choose **GitHub** and select your repository
4. Build settings are auto-detected from `netlify.toml` — click **Deploy site**

### 3. Add the Environment Variable (CRITICAL)
1. In your Netlify site dashboard, go to **Site configuration → Environment variables**
2. Click **Add a variable**
3. Set:
   - **Key:** `GEMINI_API_KEY`
   - **Value:** your actual Gemini API key
4. Click **Save** then **Trigger redeploy**

Your site is now live with a secure, key-free frontend.

## Environment Variables

| Variable         | Required | Description                        |
|------------------|----------|------------------------------------|
| `GEMINI_API_KEY` | Yes      | Your Google Gemini API key         |

## Local Testing

To test the serverless function locally, install the Netlify CLI:
```bash
npm install -g netlify-cli
netlify dev
```
Then open http://localhost:8888 — the proxy function runs locally with your environment variables.
