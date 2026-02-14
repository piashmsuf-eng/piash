# 🤖 JARVIS - Web AI Chatbot

> An intelligent, emotionally aware AI assistant with a warm, charming female personality

A modern web-based chatbot built with Next.js, featuring real-time AI conversations powered by Groq's Llama 3.3 70B model and natural voice synthesis.

![Next.js](https://img.shields.io/badge/Next.js-16.1.6-black)
![React](https://img.shields.io/badge/React-19-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## ✨ Features

### 🤖 **Intelligent AI Personality**
- **Female AI Character**: Warm, charming, calm, and naturally engaging
- **Emotional Intelligence**: Empathetic, supportive, and emotionally balanced
- **Human-like Conversation**: Natural language, no robotic responses
- **Powered by Groq**: Llama 3.3 70B Versatile model

### 🎙️ **Voice Synthesis**
- **Web Speech API**: Natural text-to-speech output
- **Smart Voice Selection**: Automatically picks best female voice
- **Voice Customization**: Adjustable rate, pitch, volume
- **Toggle Control**: Enable/disable voice anytime

### 💬 **Modern Chat Interface**
- **Real-time Streaming**: See responses as they're generated
- **Typing Indicators**: Visual feedback during AI processing
- **Smooth Animations**: Polished UI transitions
- **Responsive Design**: Works on desktop, tablet, mobile

### 🎨 **Beautiful UI**
- **Shadcn/ui Components**: Professional UI component library
- **Tailwind CSS**: Modern, utility-first styling
- **Theme Support**: Built-in light/dark mode
- **Accessible**: WCAG compliant components

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18+ or 20+
- **pnpm** (recommended) or npm
- **Groq API Key** (free)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/piashmsuf-eng/JARVIS-WEB-CHATBOT.git
   cd JARVIS-WEB-CHATBOT
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   # or
   npm install
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env.local
   ```
   
   Edit `.env.local` and add your Groq API key:
   ```env
   GROQ_API_KEY=gsk_your_actual_key_here
   ```

4. **Run development server**
   ```bash
   pnpm dev
   # or
   npm run dev
   ```

5. **Open browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

---

## 🔑 Get Groq API Key

1. Visit [https://console.groq.com](https://console.groq.com)
2. Sign up for free account
3. Go to **API Keys** section
4. Click **Create API Key**
5. Copy key (format: `gsk_...`)
6. Paste in `.env.local`

**Note**: Groq offers generous free tier! ⚡

---

## 📁 Project Structure

```
JARVIS-WEB-CHATBOT/
├── app/
│   ├── api/
│   │   └── chat/
│   │       └── route.ts          # AI chat endpoint (Groq integration)
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Main chat page
│   └── globals.css               # Global styles
├── components/
│   ├── chat-header.tsx           # App header with status
│   ├── chat-message.tsx          # Message bubbles
│   ├── chat-input.tsx            # Input field + send button
│   ├── welcome-screen.tsx        # Initial screen with suggestions
│   ├── typing-indicator.tsx      # Loading animation
│   ├── jarvis-avatar.tsx         # AI avatar
│   ├── theme-provider.tsx        # Theme management
│   └── ui/                       # Shadcn/ui components
├── hooks/
│   ├── use-jarvis-voice.ts       # Voice synthesis hook
│   ├── use-toast.ts              # Toast notifications
│   └── use-mobile.tsx            # Mobile detection
├── lib/
│   └── utils.ts                  # Utility functions
├── .env.example                  # Environment template
└── package.json                  # Dependencies
```

---

## 🛠️ Tech Stack

- **Framework**: [Next.js 16](https://nextjs.org/) (App Router)
- **Language**: [TypeScript 5.7](https://www.typescriptlang.org/)
- **UI Library**: [React 19](https://react.dev/)
- **Styling**: [Tailwind CSS 3.4](https://tailwindcss.com/)
- **Components**: [Radix UI](https://www.radix-ui.com/) + [shadcn/ui](https://ui.shadcn.com/)
- **AI SDK**: [Vercel AI SDK](https://sdk.vercel.ai/)
- **AI Model**: [Groq](https://groq.com/) - Llama 3.3 70B
- **Voice**: Web Speech API

---

## 🌐 Deployment

### Deploy to Vercel (Recommended - 1 Click)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/piashmsuf-eng/JARVIS-WEB-CHATBOT)

1. Click button above
2. Connect GitHub account
3. Add environment variable:
   - `GROQ_API_KEY` = your Groq API key
4. Deploy!

**Your chatbot will be live at**: `https://your-app.vercel.app`

### Deploy to Netlify

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod
```

Add `GROQ_API_KEY` in Netlify dashboard → Site settings → Environment variables

---

## 🎨 Customization

### Change AI Personality

Edit `app/api/chat/route.ts` line 13-65 (JARVIS_SYSTEM_PROMPT)

### Change AI Model

Edit `app/api/chat/route.ts` line 73:
```typescript
model: groq('llama-3.3-70b-versatile'),  // Change this
```

**Available Groq models:**
- `llama-3.3-70b-versatile` (default - best quality)
- `llama-3.1-70b-versatile`
- `mixtral-8x7b-32768`
- `gemma2-9b-it`

### Adjust Voice Settings

Edit `hooks/use-jarvis-voice.ts` line 100-102:
```typescript
utterance.rate = 0.95   // Speed (0.5 - 2.0)
utterance.pitch = 1.1   // Pitch (0.0 - 2.0)
utterance.volume = 1    // Volume (0.0 - 1.0)
```

---

## 🧪 Development

### Run locally
```bash
pnpm dev
```

### Build for production
```bash
pnpm build
pnpm start
```

### Lint code
```bash
pnpm lint
```

---

## 📱 Integration with Android

To integrate this web chatbot with RUDRA Android app:

1. **WebView Integration**:
   - Deploy web app to Vercel
   - Add WebView in RUDRA Android app
   - Load: `https://your-jarvis.vercel.app`

2. **API Integration**:
   - Use JARVIS API endpoint from Android
   - HTTP POST to `/api/chat`
   - Stream responses

---

## 🆘 Troubleshooting

### "API Key not found" error
- Check `.env.local` file exists
- Verify `GROQ_API_KEY` is set correctly
- Restart dev server after adding key

### Voice not working
- Check browser compatibility (Chrome recommended)
- Voice only works in browser (not in build/preview mode sometimes)
- Try different browsers

### Build errors
- Delete `node_modules` and `.next` folders
- Run `pnpm install` again
- Clear pnpm cache: `pnpm store prune`

---

## 📄 License

MIT License - Free to use, modify, and distribute

---

## 🔗 Links

- **Groq Console**: [https://console.groq.com](https://console.groq.com)
- **Next.js Docs**: [https://nextjs.org/docs](https://nextjs.org/docs)
- **AI SDK Docs**: [https://sdk.vercel.ai/docs](https://sdk.vercel.ai/docs)
- **Shadcn/ui**: [https://ui.shadcn.com](https://ui.shadcn.com)

---

## 🎯 Roadmap

- [ ] Add conversation history
- [ ] Implement voice input (Speech Recognition)
- [ ] Add user authentication
- [ ] Multi-language support
- [ ] File upload capability
- [ ] Mobile app version
- [ ] Custom voice models

---

**Built with ❤️ | Powered by Groq AI**
