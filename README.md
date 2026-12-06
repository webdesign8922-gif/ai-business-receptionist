# AI Business Receptionist

A bilingual (Arabic / English) AI receptionist that lives on a business website, answers customer questions from an approved knowledge base, and takes booking and quotation requests for human review — no request is ever confirmed automatically.

**Live demo:** https://webdesign8922-gif.github.io/ai-business-receptionist/

## What it does

- Answers questions about opening hours, prices and services — only from the business's own approved knowledge base, never invented answers
- Takes appointment and quotation requests and collects contact details only after explicit visitor consent
- Classifies and prioritises every enquiry (general, pricing, booking, complaint, urgent)
- Saves every conversation, lead and request in Google Sheets
- Emails the business instantly when a request needs a human
- Remembers each visitor's conversation, so short follow-ups ("on Monday") are understood in context
- Protects against duplicate records

## How it works

```
Website chat page (HTML/CSS/JS)
        │  POST {session_id, message, consent, contact}
        ▼
n8n workflow (webhook → validation → knowledge base lookup
        → AI agent (Google Gemini) → routing → Google Sheets
        → Gmail notification → response {reply, status})
```

## Tech stack

n8n Cloud · Google Gemini · Google Sheets · Gmail · HTML/CSS/JavaScript · GitHub Pages

## Status

Working system, tested end-to-end: knowledge-base answers (Arabic and English), booking requests with human review, lead capture with consent, duplicate protection, conversation context, and clean operation from empty sheets.
