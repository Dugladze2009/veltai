# VeltAI — Kie.ai Integration

## სტრუქტურა
```
veltai/
├── api/
│   └── generate.js      ← Vercel serverless function (API proxy)
├── public/
│   └── index.html       ← შენი საიტი
├── vercel.json          ← Vercel config
└── README.md
```

## Deploy ნაბიჯები

### 1. GitHub-ზე ატვირთე
```bash
git init
git add .
git commit -m "VeltAI with Kie.ai integration"
git remote add origin https://github.com/ᲨᲔᲜᲘ_USERNAME/veltai.git
git push -u origin main
```

### 2. Vercel-ზე დააკავშირე
1. vercel.com → Login with GitHub
2. "Import Project" → შენი repo
3. Deploy

### 3. Environment Variable დაამატე
Vercel Dashboard → Project → Settings → Environment Variables:
```
KIE_API_KEY = შენი_kie_api_key_აქ
```
Redeploy!

### 4. მზადაა! 
საიტი იმუშავებს: https://veltai.vercel.app
Create ღილაკი → რეალური ვიდეო გენერდება Kie.ai-ით!

## API Flow
1. User clicks Create → `/api/generate` POST
2. Serverless function → kie.ai `/api/v1/veo/generate`
3. Poll every 5s until done (max 3 min)
4. Return video URL → show in player with download button

## ფასები (Kie.ai)
- Veo3 Fast: ~$0.05-0.10 per video
- Runway: ~$0.10 per video
