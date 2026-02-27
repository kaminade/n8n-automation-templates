# 🤖 Free AI Automation Templates (n8n + Make.com)

> The largest open-source collection of ready-to-use AI automation workflow templates.
> Built by a Japanese creator who automates everything — including the creation of this repository.

[![Stars](https://img.shields.io/github/stars/kaminade/n8n-automation-templates?style=social)](https://github.com/kaminade/n8n-automation-templates)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Templates](https://img.shields.io/badge/Templates-15%2B-blue)](./workflows)

---

## ⭐ Star this repo to get notified when new templates drop

📧 **Get templates delivered weekly** → [Subscribe to AI Automation Weekly](https://beehiiv.com)
▶️ **Video tutorials** → [YouTube Channel](https://youtube.com/@kaminade)
👥 **Free community** → [Join on Skool](https://skool.com)

---

## 📋 Template Categories

### 🎬 Content Creation (5 templates)
| Template | Description | Tools Used |
|----------|-------------|------------|
| [youtube-to-newsletter.json](./workflows/content-creation/youtube-to-newsletter.json) | Auto-generate newsletter from YouTube video transcript | n8n + Claude API |
| [content-recycler.json](./workflows/content-creation/content-recycler.json) | Turn 1 video into 10 pieces of content | n8n + OpenAI |
| [auto-subtitles.json](./workflows/content-creation/auto-subtitles.json) | Generate subtitles in multiple languages | n8n + Whisper API |
| [blog-from-video.json](./workflows/content-creation/blog-from-video.json) | Convert video transcript to SEO blog post | n8n + Claude API |
| [social-media-scheduler.json](./workflows/content-creation/social-media-scheduler.json) | Auto-schedule posts across platforms | n8n + Buffer API |

### 📧 Email & Newsletter (3 templates)
| Template | Description | Tools Used |
|----------|-------------|------------|
| [smart-email-responder.json](./workflows/email/smart-email-responder.json) | AI-drafted email replies | n8n + Claude API + Gmail |
| [newsletter-auto-draft.json](./workflows/email/newsletter-auto-draft.json) | Auto-draft weekly newsletter from RSS sources | n8n + RSS + OpenAI |
| [email-categorizer.json](./workflows/email/email-categorizer.json) | Auto-categorize and prioritize emails | n8n + OpenAI + Gmail |

### 🔍 Research & Monitoring (3 templates)
| Template | Description | Tools Used |
|----------|-------------|------------|
| [competitor-monitor.json](./workflows/research/competitor-monitor.json) | Track competitor content + daily digest | n8n + RSS + Claude |
| [news-aggregator.json](./workflows/research/news-aggregator.json) | AI-curated industry news digest | n8n + RSS + OpenAI |
| [price-tracker.json](./workflows/research/price-tracker.json) | Monitor product prices and alert on drops | n8n + HTTP + Slack |

### 💼 Business Operations (2 templates)
| Template | Description | Tools Used |
|----------|-------------|------------|
| [lead-capture-crm.json](./workflows/business/lead-capture-crm.json) | Auto-capture and score leads | n8n + Airtable + OpenAI |
| [meeting-notes.json](./workflows/business/meeting-notes.json) | Auto-transcribe and summarize meetings | n8n + Whisper + Claude |

### 🌐 Translation & Localization (2 templates)
| Template | Description | Tools Used |
|----------|-------------|------------|
| [content-translator.json](./workflows/translation/content-translator.json) | Translate content to 5 languages automatically | n8n + Claude + DeepL |
| [bilingual-pipeline.json](./workflows/translation/bilingual-pipeline.json) | Japanese ↔ English content pipeline | n8n + Claude + ElevenLabs |

---

## 🚀 Quick Start

### Option 1: n8n Cloud (Easiest — Recommended for Beginners)
1. Sign up for [n8n Cloud](https://n8n.io) (free tier available)
2. Go to **Workflows** → **Import from file**
3. Select any `.json` file from this repo
4. Update your API keys in the credential nodes
5. Click **Activate** and you're done!

### Option 2: n8n Self-Hosted (Free Forever)
```bash
# Using Docker (recommended)
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n

# Or via npm
npm install n8n -g
n8n start
```
Then visit `http://localhost:5678` and import workflows.

---

## 🔧 Tools You'll Need

Most templates use some combination of these tools:

| Tool | What For | Cost |
|------|----------|------|
| [n8n](https://n8n.io) | Workflow automation engine | Free (self-hosted) or from $20/mo |
| [OpenAI API](https://platform.openai.com) | GPT-4o for AI tasks | Pay-per-use |
| [Claude API](https://console.anthropic.com) | Claude for translation + writing | Pay-per-use |
| [ElevenLabs](https://elevenlabs.io) | AI voice generation | Free tier or from $5/mo |
| [Beehiiv](https://beehiiv.com) | Newsletter platform | Free up to 2,500 subs |
| [DeepL](https://deepl.com) | High-quality translation | Free tier available |

---

## 📅 New Templates Every Week

I add new templates every Friday. **Star ⭐ this repo** to get notified.

For early access to premium templates + video tutorials, join the newsletter:
→ [AI Automation Weekly](https://beehiiv.com)

---

## 🤝 Contributing

Found a bug? Have an improvement? PRs are welcome!

1. Fork this repo
2. Create your branch (`git checkout -b feature/amazing-workflow`)
3. Commit your changes (`git commit -m 'Add amazing workflow'`)
4. Push to the branch (`git push origin feature/amazing-workflow`)
5. Open a Pull Request

---

## 📄 License

MIT License — use these templates however you want, commercially or personally.

---

## 👋 About Me

I'm a Japanese creator who builds AI automations and teaches them in English —
using AI itself to bridge the language barrier.

- 🎥 [YouTube](https://youtube.com/@kaminade)
- 🐦 [Twitter/X](https://twitter.com/kaminade)
- 📧 [Newsletter — AI Automation Weekly](https://beehiiv.com)
- 👥 [Free Community on Skool](https://skool.com)

If these templates save you time, please consider:
- ⭐ Starring this repo (it helps others find it)
- 📢 Sharing it with a friend who needs automation
- 📧 Subscribing to get new templates weekly

ありがとう！(Thank you!)
