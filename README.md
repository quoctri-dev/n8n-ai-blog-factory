# AI Blog Factory — n8n Workflow

Automated blog content pipeline: Google Sheets keyword → AI generate article → WordPress publish.

## Stack
- n8n (Docker self-hosted)
- AI Provider: Gemini / OpenAI / Claude (swappable)
- Google Sheets (trigger + tracking)
- WordPress (publish destination)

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
Chi can doi 1 node (AI Router) + 1 dong code (Parse Response).
Xem chi tiet trong workflows/README.md (sau khi build).

## Security
- Passwords/API keys trong .env (KHONG commit)
- .env.example = template an toan cho nguoi khac
