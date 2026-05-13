# CS Coach Funnel V2

Gym Member Machine internal coaching tool — combines the original Funnel Diagnostic with marketing economics in one read.

**What it does:**
- Funnel conversion analysis (Lead → Book → Show → FEO → Membership) with stage benchmarks, bottleneck detection, and complaint-quality diagnostics
- Speed-to-lead and call-volume diagnostics with GMM Follow-Up tactics
- Churn coaching with retention insights and lifetime impact
- Marketing economics: ROAS, member CAC, LTV, payback, channel mix, health score
- Churn improvement simulator with before/after LTV and CAC-to-LTV
- Offer-aware (Direct / Free Trial / Low Barrier / Challenge) — math and recommendations adapt

Built with **React + Vite + Tailwind CSS + lucide-react**.

---

## Local development

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually `http://localhost:5173`).

## Production build

```bash
npm run build
```

Outputs to `dist/`. Preview locally with `npm run preview`.

---

## Deploy to Vercel

1. Push this repo to GitHub.
2. Go to [vercel.com](https://vercel.com), click **Add New → Project**, and import the repo.
3. Vercel auto-detects Vite. No build settings to change. Click **Deploy**.

Vercel runs `npm run build` and serves the `dist/` folder. Every push to `main` auto-deploys; pushes to other branches get preview URLs.

### Optional: deploy via CLI

```bash
npm install -g vercel
vercel
```

Follow the prompts. First deployment links the project; subsequent runs of `vercel --prod` push production updates.

---

## File map

```
.
├── index.html              HTML entry point
├── package.json            Dependencies and scripts
├── postcss.config.js       PostCSS (for Tailwind)
├── tailwind.config.js      Tailwind config
├── vite.config.js          Vite config
└── src/
    ├── App.jsx             The full diagnostic tool (~5,400 lines)
    ├── index.css           Tailwind directives
    └── main.jsx            React entry point
```

All logic lives in `src/App.jsx`. Key sections inside the file:

- **Benchmarks & thresholds** (top of file, lines 27–55) — churn bands, conversion targets
- **Bucket definitions** (around line 800) — the diagnostic playbooks and resource links
- **Component definitions** (around line 1100) — `SectionCard`, `NumberInput`, `InfoTooltip`, `FunnelStage`, etc.
- **Main `App` component** (line 1550+) — state, calculations, render
- **Marketing Economics block** (line 4644+) — the new V2 marketing layer
