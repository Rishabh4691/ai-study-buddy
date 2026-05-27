# ai-study-buddy 📚

Paste any YouTube video link, PDF, or article URL into a Telegram chat. Get back a clean summary, 5 key takeaways, and a set of flashcard-style questions to test yourself — all in under 30 seconds.

Built for students and self-learners who consume a lot of content and want to actually retain it.

---

## What it does

**Input:** Any of these in Telegram
- YouTube URL → transcribes + summarises
- PDF link → extracts + summarises  
- Article/blog URL → scrapes + summarises

**Output:** Sent back to your Telegram in 30 seconds

```
📖 Summary
This video explains how Clay works as a data 
enrichment tool, routing each contact through 
20+ data vendors in a waterfall to find verified 
emails and phone numbers...

🎯 5 Key Takeaways
1. Waterfall enrichment beats single-vendor data every time
2. Clay connects to 50+ data sources natively
3. You can run AI prompts on every row in your table
4. Outputs push directly to HubSpot via native integration
5. Free tier allows 100 credits/month to start

🃏 Test Yourself
Q: What is waterfall enrichment?
Q: Name 3 data sources Clay connects to
Q: What happens when no vendor finds a match?
Q: How does Clay connect to HubSpot?
Q: What is a Clay "credit"?

---
⏱ Processed in 18 seconds
```

---

## How it works

```
You send a URL to Telegram bot
        ↓
n8n Telegram Trigger
        ↓
URL type detection (YouTube / PDF / article)
        ↓
┌─────────────────────────────────┐
│  YouTube → yt-dlp transcript    │
│  PDF → PDF extract via HTTP     │
│  Article → HTTP scrape + clean  │
└─────────────────────────────────┘
        ↓
Groq LLM (llama3-70b)
Prompt: summarise + extract takeaways + generate questions
        ↓
Formatted response sent back to Telegram
```

---

## Stack

| Tool | Purpose |
|---|---|
| n8n | Orchestration — handles all routing logic |
| Telegram Bot | Input + output interface |
| Groq LLM (llama3-70b) | Summarisation + question generation |
| HTTP Request node | Scrape articles and PDFs |
| YouTube Transcript API | Pull transcripts from YouTube videos |

---

## Setup

### 1. Create Telegram bot via @BotFather

### 2. Get free Groq API key
Sign up at console.groq.com — completely free

### 3. Import workflow.json into n8n

### 4. Add credentials
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`  
- `GROQ_API_KEY`

### 5. Activate and start learning

---

## Supported content types

| Type | Example | How it's processed |
|---|---|---|
| YouTube | youtu.be/xyz | Transcript extracted via API |
| PDF | any direct .pdf URL | Text extracted via HTTP |
| Article | any blog/news URL | Scraped and cleaned |
| Twitter/X thread | x.com/... | Thread content extracted |

---

## Customisation

Change the prompt in the Groq node to adjust:
- Summary length (brief vs detailed)
- Number of flashcard questions (default 5)
- Language (works in German, Hindi, any language)
- Output format (add timestamps for YouTube, add source links)

---

## Why flashcards matter

Reading a summary is passive. Answering questions about the content forces active recall — the single most effective technique for long-term retention according to cognitive science research. This bot adds that layer automatically on every piece of content you consume.

---

## What I want to add next

- `/quiz` command — bot quizzes you on content you saved last week
- Notion integration — save summaries to a personal knowledge base
- Spaced repetition — resurface old flashcards at optimal intervals
- Voice input — send a voice note, get a summary back

---

*Vibe coded with n8n + Groq. Works on n8n cloud free tier. All content processing happens in real time — nothing stored.*
