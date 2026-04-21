# PhishMind 2.0 — Deployment Guide

## Stack
- React 18 + Vite 5
- Zustand (state management)
- Recharts (radar chart)
- Azure Static Web Apps (hosting)

---

## Local Development

```bash
# 1. Clone / unzip this project
cd phishmind2

# 2. Install dependencies
npm install

# 3. Run development server (hot reload)
npm run dev
# → Opens at http://localhost:5173

# 4. Build for production
npm run build
# → Output in /dist folder

# 5. Preview production build locally
npm run preview
```

---

## Deploy to Azure Static Web Apps

### Option A — GitHub Actions (recommended, auto-deploys on push)

1. Push this repo to GitHub
2. Go to Azure Portal → Create a resource → Static Web App
3. Connect your GitHub repo and branch (main)
4. Set:
   - App location: `/`
   - Output location: `dist`
   - API location: (leave empty)
5. Azure creates `.github/workflows/azure-deploy.yml` automatically
   (or use the one included in this repo)
6. Copy the deployment token from Azure Portal → Settings → Deployment token
7. Add it to GitHub → Settings → Secrets as `AZURE_STATIC_WEB_APPS_API_TOKEN`
8. Every push to main auto-deploys

### Option B — Azure CLI (manual)

```bash
# Install Azure Static Web Apps CLI
npm install -g @azure/static-web-apps-cli

# Build first
npm run build

# Deploy (prompts for Azure login)
swa deploy ./dist --deployment-token <YOUR_TOKEN>
```

### Option C — Drag & drop via Azure Portal

1. Run `npm run build` locally
2. Go to Azure Portal → Your Static Web App → Deployment → Manual Deploy
3. Zip the `/dist` folder and upload

---

## Custom Domain (e.g. phishmind.co.uk via IONOS)

1. Azure Portal → Your Static Web App → Custom domains → Add
2. Enter: `www.phishmind.co.uk`
3. Azure gives you a CNAME value
4. In IONOS DNS: Add CNAME record
   - Host: `www`
   - Points to: `<your-app>.azurestaticapps.net`
   - TTL: 3600
5. Azure validates and enables HTTPS automatically (free Let's Encrypt cert)

---

## Project Structure

```
phishmind2/
├── public/
│   ├── staticwebapp.config.json   ← Azure routing & security headers
│   └── shield.svg                 ← Favicon
├── src/
│   ├── components/
│   │   ├── Landing.jsx            ← Welcome screen
│   │   ├── ModeSelect.jsx         ← IT Pro / General / Older Adults
│   │   ├── Briefing.jsx           ← Pre-game Mayer (2009) briefing
│   │   ├── Game.jsx               ← Main gameplay (timer, choices, CBM, tags)
│   │   ├── Feedback.jsx           ← Post-answer explanation
│   │   ├── RoundEnd.jsx           ← Between rounds debrief
│   │   └── Report.jsx             ← Full 3-layer analysis + radar chart
│   ├── engine/
│   │   └── scoring.js             ← IRT, Bloom, CBM, DPS, PMT, Cialdini, CRS
│   ├── store/
│   │   └── gameStore.js           ← Zustand state + localStorage persistence
│   ├── data/
│   │   └── questions.js           ← 6 tagged questions (extend to 42 for full version)
│   ├── styles/
│   │   └── global.css             ← Complete dark-theme design system
│   ├── App.jsx                    ← Screen router
│   └── main.jsx                   ← Entry point
├── index.html
├── vite.config.js
├── package.json
└── .github/workflows/
    └── azure-deploy.yml           ← Auto CI/CD

```

---

## Extending the Question Bank

To add more questions, edit `src/data/questions.js`.
Each question requires these fields:

```js
{
  id: 'R1Q4',
  mode: ['professional', 'general', 'older'],  // which modes show this
  principle: 'authority',     // Cialdini principle tag
  bloom_level: 3,             // 1-6 (Bloom's taxonomy)
  dp_difficulty: 0.72,        // System-1 trigger strength 0-1
  pmt_construct: 'response_efficacy',
  irt: { a: 1.2, b: 0.4 },   // IRT discrimination and difficulty
  isomorph_group: 'IG_AUTH_003',
  from: 'sender@fake.com',
  subject: 'Subject line',
  body: 'Email body text...',
  tag_label: 'Type of attack',
  tag_color: 'badge-red',
  choices: [
    { id:'A', text:'...', safe:false, risk:0.9, verify:0.0, pmt_type:'maladaptive', bias:['authority'] },
    { id:'B', text:'...', safe:true,  risk:0.0, verify:1.0, pmt_type:'adaptive',    bias:[] },
    // ...
  ],
  reasons: ['tag1', 'tag2', 'tag3', 'tag4', 'tag5'],
  explanation: 'Full explanation shown after answer...'
}
```

For the full 7×2 = 14 questions per mode (42 total), follow the same schema.
The scoring engine auto-adapts to any number of questions.

---

## Scoring System Summary

| Component | Formula | Source |
|-----------|---------|--------|
| Outcome | Bloom(level) × IRT(a,b) × CBM_norm × 5 | Lord (1980), Bloom (1956), Gardner-Medwin (2006) |
| CBM (correct) | Low=+1, Med=+2, High=+3 | Gardner-Medwin (2006) |
| CBM (wrong)   | Low=0, Med=−2, High=−6   | Gardner-Medwin (2006) |
| S1 penalty    | −0.4 if wrong AND rt<8s  | Kahneman (2011) |
| DPS | 0.4×(1−R_S1) + 0.4×γ + 0.2×consistency | Evans (2008), Stanovich (2000) |
| PMT-CAS | 0.5×ThreatApp + 0.5×CopingApp − 0.35×MC | Rogers (1975), Boss et al. (2015) |
| Bias vector | Error × (1 − attribution) × urgency_mult | Cialdini (2001), Ferreira (2015) |
| CRS | 0.30×DPS + 0.40×PMT + 0.30×(1−σ̄) | Fornell & Larcker (1981) |

---

## Research Citations

- Bloom et al. (1956) — Taxonomy of Educational Objectives
- Boss et al. (2015) — PMT in information security (MIS Quarterly)
- Cialdini (2001) — Influence: Science and Practice
- Evans (2008) — Dual-Process Theory (Annual Review of Psychology)
- Ferreira et al. (2015) — Persuasion principles in phishing
- Fornell & Larcker (1981) — Composite reliability (JMR)
- Gardner-Medwin (2006) — Confidence-Based Marking
- Grimes et al. (2007) — Older adults and cyber threats
- Ifinedo (2012) — PMT and IS security compliance
- Kahneman (2011) — Thinking, Fast and Slow
- Kruger & Dunning (1999) — Unskilled and Unaware
- Lord (1980) — Item Response Theory
- Mayer (2009) — Multimedia Learning (pre-training principle)
- Rogers (1975) — Protection Motivation Theory
- Schraw (2009) — Metacognitive monitoring
- Sheng et al. (2010) — Phishing susceptibility demographics (CHI)
- Stanovich & West (2000) — Individual differences in reasoning
- Vishwanath et al. (2011) — Why people get phished
- Workman (2008) — Phishing and social engineering (JASIST)
- Wright et al. (2014) — Influence techniques in phishing (ISR)
