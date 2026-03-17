# AI Blog Factory — n8n Workflow

Automated blog content pipeline: Google Sheets keyword → AI generate article → WordPress publish.

## Stack
- n8n (Docker self-hosted)
- AI Provider: Gemini / OpenAI / Claude (swappable)
- Google Sheets (trigger + tracking)
- WordPress (publish destination)

## Demo

Add a keyword to Google Sheets → workflow auto-generates a full SEO blog post and publishes it to WordPress in ~30 seconds.

**Workflow: 6 Nodes**

```
[Google Sheets Trigger]
        ↓
   [Set Prompt]          ← Build SEO prompt from keyword + tone + word_count
        ↓
[AI Router - Gemini]    ← Call Gemini 2.5 Flash API (swappable to GPT-4 / Claude)
        ↓
[Parse AI Response]     ← Extract TITLE / META / CONTENT from AI output
        ↓
 [WP Create Post]       ← Publish to WordPress via REST API
        ↓
 [Sheets Update]        ← Write back status="Published" + wp_url to Sheet
```

**Architecture**

```
┌─────────────────────────────────────────────────────────────┐
│                     Google Sheets (Input)                   │
│  keyword | tone | word_count | status | wp_url              │
└──────────────────────┬──────────────────────────────────────┘
                       │ row added trigger
                       ▼
              ┌─────────────────┐
              │   n8n (Docker)  │
              │                 │
              │  Set Prompt     │
              │       ↓         │
              │  Gemini API ────┼──► generativelanguage.googleapis.com
              │       ↓         │
              │  Parse Output   │
              │       ↓         │
              │  WordPress API ─┼──► WordPress (Docker / self-hosted)
              │       ↓         │
              │  Sheets Update  │
              └─────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  Google Sheets  │
              │  status=Published│
              │  wp_url=<link>  │
              └─────────────────┘
```

## Quick Start
```bash
# 1. Copy .env template va dien gia tri
cp .env.example .env
# Edit .env with your passwords + API keys

# 2. Start services
docker compose up -d

# 3. Access
# n8n:       http://localhost:5678
# WordPress: http://localhost:8080
```

## AI Provider Swap

Only 2 things to change when switching AI provider:

1. **AI Router node** — update URL + auth to new provider
2. **Parse AI Response** — uncomment the matching `extractText` line

Supported providers (code included as comments in Parse node):
- Gemini (default)
- OpenAI / GPT-4
- Claude / Anthropic

## Security
- Passwords/API keys trong .env (KHONG commit)
- .env.example = template an toan cho nguoi khac
- Credentials stored in n8n's encrypted credential store, NOT in workflow JSON
