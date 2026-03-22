# Home Divide

A simple webapp for couples to privately log their household tasks, then compare them side by side.

## How it works

1. **Person A** opens `person-a.html` on their device and adds all the tasks they do at home
2. **Person B** opens `person-b.html` on their device and does the same
3. Both hit "I'm done — save my tasks"
4. Together, they open `compare.html` to see the big reveal — a side-by-side breakdown with a time split bar

> **Note:** Tasks are stored in the browser's localStorage. The compare page works when both people use the **same device/browser**, or when hosted on a shared domain (same origin). For true cross-device use, a backend would be needed.

## Files

| File | Purpose |
|------|---------|
| `person-a.html` | Task entry page for Person A (warm clay theme) |
| `person-b.html` | Task entry page for Person B (cool teal theme) |
| `compare.html` | Side-by-side comparison reveal page |

## Deploy to Vercel

### Option 1 — Vercel CLI (fastest)

```bash
npm i -g vercel
vercel
```

Follow the prompts. Your app will be live at a `*.vercel.app` URL in under a minute.

### Option 2 — GitHub + Vercel (recommended for ongoing use)

1. Create a new repo on GitHub and push these files:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/home-divide.git
   git push -u origin main
   ```

2. Go to [vercel.com](https://vercel.com) → New Project → Import your GitHub repo

3. Vercel auto-detects it as a static site — no config needed. Click **Deploy**.

4. Share the URLs:
   - Person A: `https://your-app.vercel.app/person-a.html`
   - Person B: `https://your-app.vercel.app/person-b.html`
   - Compare: `https://your-app.vercel.app/compare.html`

## Local development

Just open any `.html` file directly in your browser — no server needed.
