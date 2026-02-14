# ⚡ Quick Start - 5 Minutes to Live Chatbot

Boss, **5 minute e** JARVIS chatbot live korte paren!

---

## 🎯 Fastest Way (Vercel - Recommended)

### Step 1: Get Groq API Key (2 min)

1. Visit: [https://console.groq.com/keys](https://console.groq.com/keys)
2. Sign in with Google/GitHub
3. Click **Create API Key**
4. Copy key: `gsk_xxxxxxxxxxxxxxxx`

### Step 2: Deploy (3 min)

1. Click: [![Deploy](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/piashmsuf-eng/JARVIS-WEB-CHATBOT)

2. **Login** to Vercel (use GitHub)

3. **Add Environment Variable**:
   ```
   Name: GROQ_API_KEY
   Value: gsk_your_key_from_step_1
   ```

4. Click **Deploy**

5. **Wait 2 minutes** for build

6. **Done!** Click the URL → Chat with JARVIS!

---

## 🏠 Run Locally

```bash
# Clone
git clone https://github.com/piashmsuf-eng/JARVIS-WEB-CHATBOT.git
cd JARVIS-WEB-CHATBOT

# Install
pnpm install

# Add API key
cp .env.example .env.local
# Edit .env.local → add your GROQ_API_KEY

# Run
pnpm dev

# Open: http://localhost:3000
```

---

## ✅ Test

1. Open chatbot
2. Type: **"Hello, who are you?"**
3. JARVIS responds with voice ✅
4. Success!

---

## 🎨 Customize

Edit personality: `app/api/chat/route.ts` (line 13)  
Change voice: `hooks/use-jarvis-voice.ts` (line 100)  
Modify UI: `components/*.tsx`

---

**That's it!** 🚀

Full docs: [README.md](README.md) | [DEPLOYMENT.md](DEPLOYMENT.md)
