<p align="center">
  <img src="https://img.shields.io/badge/N8N-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="N8N"/>
  <img src="https://img.shields.io/badge/OpenAI-GPT%20Powered-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/Gmail-Email%20Delivery-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/>
</p>

# 📰 AI Agent Fundamentals — Automated Daily News Briefing

> An intelligent, fully automated news briefing system powered by **N8N** and **OpenAI** that collects, summarizes, and delivers a daily digest of top news articles straight to your inbox.

---

## 🌟 Key Features

| Feature | Description |
|---------|-------------|
| 🕗 **Scheduled Automation** | Runs daily at 8:00 AM — no manual intervention needed |
| 📡 **Multi-Source Aggregation** | Pulls headlines from BBC News, TechCrunch, and NY Times |
| 🤖 **AI-Powered Summarization** | Uses OpenAI GPT to generate concise 2-sentence summaries |
| 📧 **Styled Email Delivery** | Sends a beautifully formatted HTML email briefing via Gmail |
| 🛡️ **Error Monitoring** | Separate error-handler workflow sends instant alert emails on failure |

---

## 🏗️ System Architecture

```
┌─────────────────┐
│  ⏰ Schedule     │   Triggers at 8:00 AM daily
│  Trigger (CRON) │
└────────┬────────┘
         │
         ├──────────────────────┬──────────────────────┐
         ▼                      ▼                      ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│  📡 BBC News    │   │  📡 TechCrunch  │   │  📡 NY Times    │
│  RSS Feed       │   │  RSS Feed       │   │  RSS Feed       │
└────────┬────────┘   └────────┬────────┘   └────────┬────────┘
         │                      │                      │
         ▼                      ▼                      ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│  🔢 Limit (3)   │   │  🔢 Limit (3)   │   │  🔢 Limit (3)   │
└────────┬────────┘   └────────┬────────┘   └────────┬────────┘
         │                      │                      │
         └──────────────────────┼──────────────────────┘
                                ▼
                   ┌─────────────────────┐
                   │  🔀 Merge All Feeds │
                   └─────────┬───────────┘
                             ▼
                   ┌─────────────────────┐
                   │  🔄 Loop Over       │◄──────────────┐
                   │  Articles           │               │
                   └─────────┬───────────┘               │
                             ▼                           │
                   ┌─────────────────────┐               │
                   │  🤖 OpenAI GPT      │               │
                   │  Summarization      │               │
                   └─────────┬───────────┘               │
                             ▼                           │
                   ┌─────────────────────┐               │
                   │  ✏️ Extract Fields   │───────────────┘
                   └─────────────────────┘
                             │ (when all done)
                             ▼
                   ┌─────────────────────┐
                   │  📊 Aggregate All   │
                   │  Summaries          │
                   └─────────┬───────────┘
                             ▼
                   ┌─────────────────────┐
                   │  🎨 Build HTML      │
                   │  Email Template     │
                   └─────────┬───────────┘
                             ▼
                   ┌─────────────────────┐
                   │  📧 Gmail: Send     │
                   │  Daily Briefing     │
                   └─────────────────────┘
```

---

## 📂 Project Structure

```
AI Agent Fundamentals/
├── workflow 1.json    # Error Handler Workflow
├── workflow 2.json    # Main Daily News Briefing Pipeline
├── .gitignore         # Git ignore rules
└── README.md          # Project documentation
```

### Workflow 1 — Error Handler 🛡️

A dedicated error-handling workflow that acts as a safety net:
- **Triggers** automatically when any workflow execution fails
- **Sends** a styled HTML error alert email with:
  - Failed workflow name
  - Error message details
  - The node that caused the failure
  - Timestamp of the failure

### Workflow 2 — Daily News Briefing Pipeline 📰

The main automation pipeline with the following stages:

| Stage | Node | Purpose |
|-------|------|---------|
| 1 | Schedule Trigger | CRON job — fires at `0 8 * * *` (8 AM daily) |
| 2 | RSS Feed Readers (×3) | Fetches latest articles from BBC, TechCrunch, NY Times |
| 3 | Limit Nodes (×3) | Caps each feed to the top 3 articles |
| 4 | Merge | Combines all 9 articles into a single stream |
| 5 | Loop + OpenAI | Iterates through articles, generating AI summaries |
| 6 | Aggregate | Collects all summarized articles |
| 7 | Code Node | Builds a responsive, styled HTML email template |
| 8 | Gmail | Delivers the final briefing email |

---

## 🚀 Getting Started

### Prerequisites

- [N8N](https://n8n.io/) instance (self-hosted or cloud)
- Gmail account with OAuth2 configured
- OpenAI API key

### Installation

1. **Import Workflows** — Import both `workflow 1.json` and `workflow 2.json` into your N8N instance

2. **Configure Credentials** — Set up the following in N8N's credential manager:
   - **Gmail OAuth2** — For sending emails  
   - **OpenAI API** — For AI-powered article summarization

3. **Update Placeholders** — Replace the following in both workflow files:
   ```
   YOUR_EMAIL@example.com   →  your actual email address
   YOUR_STUDENT_ID          →  your student ID
   ```
   > **Note:** Credential IDs are automatically assigned by N8N upon import — no manual changes needed.

4. **Activate** — Enable both workflows in the N8N editor

---

## 🔒 Security

All sensitive information has been sanitized before publishing:

| Data Type | Status |
|-----------|--------|
| Email addresses | ✅ Replaced with placeholder |
| Gmail OAuth2 credentials | ✅ Replaced with placeholder |
| OpenAI API credentials | ✅ Replaced with placeholder |
| Webhook IDs | ✅ Replaced with placeholder |
| N8N Instance ID | ✅ Replaced with placeholder |
| Student ID | ✅ Replaced with placeholder |

---

## 🛠️ Tech Stack

- **[N8N](https://n8n.io/)** — Workflow automation platform
- **[OpenAI GPT](https://openai.com/)** — AI language model for news summarization
- **[Gmail API](https://developers.google.com/gmail/api)** — Email delivery via OAuth2
- **RSS Feeds** — BBC News, TechCrunch, NY Times Technology

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
