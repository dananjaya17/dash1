# Store Analytics Dashboard

Multi-week store income report analyzer powered by Claude AI.

## Deploy to Vercel (5 minutes)

### 1. Push to GitHub
```bash
git init
git add .
git commit -m "initial commit"
# Create a new repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/store-dashboard.git
git push -u origin main
```

### 2. Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) → **Add New Project**
2. Import your GitHub repo
3. Click **Deploy** (no build settings needed)

### 3. Add your API key
1. In your Vercel project → **Settings** → **Environment Variables**
2. Add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your key starting with `sk-ant-...`
3. Click **Save** → go to **Deployments** → **Redeploy**

That's it. Your dashboard is live at `your-project.vercel.app`.

## Project Structure
```
store-dashboard/
├── api/
│   └── claude.js        # Serverless proxy (keeps API key secret)
├── public/
│   └── index.html       # Full dashboard app
├── vercel.json          # Routing config
└── package.json
```

## How it works
- The browser **never** sees your API key
- PDF text is extracted client-side (PDF.js)
- Text is sent to `/api/claude` (your Vercel function)
- The function adds your secret key and calls Anthropic
- Structured JSON comes back and renders the dashboard
