# 🚀 Deployment Guide - JARVIS Web Chatbot

Complete guide to deploy JARVIS chatbot to various platforms.

---

## 🎯 Option 1: Vercel (Recommended) ⚡

**Why Vercel?**
- Built for Next.js (fastest)
- Free SSL + CDN
- Auto deployments on git push
- Free tier includes 100GB bandwidth

### Steps:

#### A. One-Click Deploy (Easiest)

1. Click this button:
   
   [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/piashmsuf-eng/JARVIS-WEB-CHATBOT)

2. **Connect GitHub** account

3. **Configure Project**:
   - Repository name: `JARVIS-WEB-CHATBOT`
   - Framework Preset: **Next.js** (auto-detected)

4. **Add Environment Variable**:
   - Name: `GROQ_API_KEY`
   - Value: `gsk_your_groq_api_key`

5. Click **Deploy**

6. **Done!** Your app is live at `https://your-app.vercel.app`

#### B. Manual Deploy via CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
cd JARVIS-WEB-CHATBOT
vercel
```

When prompted:
- Link to existing project? **No**
- Project name: `jarvis-web-chatbot`
- Directory: `./`
- Override settings? **No**

Add environment variable:
```bash
vercel env add GROQ_API_KEY
# Paste your Groq API key when prompted
```

Redeploy:
```bash
vercel --prod
```

---

## 🌊 Option 2: Netlify

### Steps:

1. **Install Netlify CLI**
   ```bash
   npm install -g netlify-cli
   ```

2. **Login**
   ```bash
   netlify login
   ```

3. **Build the app**
   ```bash
   cd JARVIS-WEB-CHATBOT
   pnpm build
   ```

4. **Deploy**
   ```bash
   netlify deploy --prod
   ```

5. **Set Environment Variable**:
   - Go to Netlify dashboard
   - Site settings → Environment variables
   - Add `GROQ_API_KEY` = `gsk_your_key`

6. **Redeploy** (to pick up env var)
   ```bash
   netlify deploy --prod
   ```

---

## 🐳 Option 3: Docker

### Dockerfile (Create this)

```dockerfile
FROM node:20-alpine AS base

# Install pnpm
RUN npm install -g pnpm

WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

COPY . .
RUN pnpm build

EXPOSE 3000
CMD ["pnpm", "start"]
```

### Build & Run

```bash
docker build -t jarvis-chatbot .
docker run -p 3000:3000 -e GROQ_API_KEY=gsk_your_key jarvis-chatbot
```

---

## ☁️ Option 4: Railway

1. Visit [https://railway.app](https://railway.app)
2. Click **New Project → Deploy from GitHub**
3. Select `JARVIS-WEB-CHATBOT` repository
4. Add environment variable:
   - `GROQ_API_KEY` = your key
5. Deploy!

---

## 🔒 Environment Variables

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `GROQ_API_KEY` | ✅ Yes | Groq API key | `gsk_abc123...` |

---

## ✅ Verify Deployment

1. Open deployed URL
2. Type "Hello" in chat
3. Should see JARVIS respond
4. Voice should speak (if enabled)
5. Success! ✅

---

## 🐛 Troubleshooting

### "API Key Missing" in production
- Verify env var is set in platform dashboard
- Check exact name: `GROQ_API_KEY` (case-sensitive)
- Redeploy after adding env var

### Build fails
- Check Node.js version (needs 18+)
- Try: `pnpm install --frozen-lockfile`
- Clear cache and rebuild

### Voice not working on mobile
- Some mobile browsers don't support Web Speech API
- Works best on Chrome desktop
- iOS Safari has limited support

---

## 🌍 Custom Domain

### Vercel:
1. Dashboard → Project → Settings → Domains
2. Add your domain
3. Update DNS records as instructed

### Netlify:
1. Site settings → Domain management
2. Add custom domain
3. Configure DNS

---

## 💰 Cost Estimate

| Platform | Hosting | Bandwidth | API Calls | Total |
|----------|---------|-----------|-----------|-------|
| **Vercel Free** | Free | 100GB/mo | Groq free tier | **$0** |
| **Netlify Free** | Free | 100GB/mo | Groq free tier | **$0** |
| **Railway** | ~$5/mo | Unlimited | Groq free tier | **~$5/mo** |

**Groq Free Tier**: 14,400 requests/day, 10,000 tokens/min

---

## 🔥 Performance Tips

1. **Enable caching** in `next.config.mjs`
2. **Optimize images** if you add any
3. **Use CDN** (Vercel includes this)
4. **Monitor Groq quota** in console

---

## 🆘 Support

- **Issues**: [GitHub Issues](https://github.com/piashmsuf-eng/JARVIS-WEB-CHATBOT/issues)
- **Groq Docs**: [https://console.groq.com/docs](https://console.groq.com/docs)
- **Next.js Docs**: [https://nextjs.org/docs](https://nextjs.org/docs)

---

**Happy Deploying!** 🚀
