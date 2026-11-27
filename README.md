# Course-Inquiry-Auto-Triage-Bot
An n8n workflow that receives course inquiries (Bangla, English or Banglish) through a webhook, validates and de-duplicates them, classifies each one with Claude, and routes the result to Slack, Google Sheets and Gmail. Every request is logged, and every request gets an HTTP response.
