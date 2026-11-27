# Course Inquiry Auto-Triage Bot (n8n + Claude)

An n8n workflow that receives course inquiries (Bangla, English or Banglish) through a webhook, validates and de-duplicates them, classifies each one with Claude, and routes the result to Slack, Google Sheets and Gmail. Every request is logged, and every request gets an HTTP response.

---

## 1. What It Does

| Step | Purpose |
|------|---------|
| Receive | `POST` webhook accepts an inquiry payload |
| Validate | Normalizes the payload; rejects requests with no phone or no message (HTTP 400) |
| De-duplicate | Detects repeat submissions, logs them, and ignores them |
| Triage | Claude classifies the inquiry and returns structured JSON |
| Retry | If Claude's output is not valid JSON, one retry is made |
| Fallback | If the retry also fails, a safe fallback result is used so nothing is lost |
| Route | A Switch node sends the result to the right action |
| Act | Hot leads: Slack alert + Sheets "Hot" tab + Gmail draft reply. Support issues: Slack escalation |
| Respond | Returns `200 Accepted`, `400 Rejected`, or `Duplicate Ignored` |

---

## 2. Workflow Diagram

![Workflow](./workflow.png)

> Save the workflow screenshot next to this file as `workflow.png`.

---

## 3. Flow, Group by Group

### Group 1: Intake and validation
1. **Inquiry Webhook** (`POST`): entry point.
2. **Config** (Set): central place for constants (sheet IDs, Slack channels, model name, thresholds).
3. **Normalize And Validate** (Code): cleans fields (trim, phone format, lowercase email, etc.).
4. **Phone And Message Present?** (IF):
   - **true** → Duplicate Check
   - **false** → Group 2 (Reject path)

### Group 2: Reject path
- **Prepare Reject Log** (Set) → **Log Rejected Request** (Google Sheets, append) → **Respond 400 Rejected**.

### Duplicate handling
- **Duplicate Check** (Code) → **Duplicate Submission?** (IF)
  - **true** → Prepare Duplicate Log → Log Duplicate (Sheets, append) → **Respond Duplicate Ignored**
  - **false** → Group 4 (Claude triage)

### Group 4: Claude triage, attempt 1
1. **Prepare Claude Request** (Code): builds the prompt and request body.
2. **Claude Call 1** (HTTP Request, `POST https://api.anthropic.com/v1/messages`).
3. **Parse Claude Output 1** (Code): extracts and parses the JSON from the response.
4. **JSON Valid 1?** (IF):
   - **true** → Group 6 (Decide route)
   - **false** → Group 5 (Retry)

### Group 5: Retry once
1. **Prepare Retry Request** (Code): stricter "JSON only" prompt.
2. **Claude Call 2 (Retry)** (HTTP Request).
3. **Parse Claude Output 2** (Code).
4. **JSON Valid 2?** (IF):
   - **true** → Group 6
   - **false** → **Fallback Result** (Set) → Group 6

### Group 6: Decide route and log
1. **Decide Route** (Set): maps the triage result to a route.
2. **Build Messages** (Set): builds the Slack message and the email draft text.
3. **Log Run** (Google Sheets, append): every processed inquiry is logged.
4. **Route By Result** (Switch, rules mode): sends the item to the matching branch.

### Group 7: Hot lead actions
- **Slack Hot Lead Alert** (Slack, post message)
- **Add To Hot Tab** (Google Sheets, append)
- **Gmail Draft Reply** (Gmail, create draft): a draft only. A human reviews and sends it.

### Escalation and response
- **Slack Support Escalation** (Slack, post message): for support or complaint-type inquiries.
- **Respond 200 Accepted** (Respond to Webhook): final response for all successfully processed inquiries.

---

## 4. Request Format

**Endpoint:** `POST <YOUR_N8N_URL>/webhook/<YOUR_WEBHOOK_PATH>`

```json
{
  "name": "Rahim Uddin",
  "phone": "01712345678",
  "email": "rahim@example.com",
  "message": "Web development course er fee koto? Kobe batch shuru hobe?",
  "source": "website"
}
```

> Adjust the field names to match your actual `Normalize And Validate` node.

### Responses

| Code | Meaning |
|------|---------|
| `200` | Accepted and processed |
| `400` | Rejected (phone or message missing) |
| `200` (duplicate message) | Duplicate submission ignored |

---

## 5. Claude Triage Output (JSON Contract)

Claude is instructed to return **JSON only**. Example shape:

```json
{
  "category": "hot_lead | warm_lead | general_info | support | spam",
  "language": "bn | en | banglish",
  "score": 0,
  "summary": "One-line summary of the inquiry",
  "suggested_reply": "Short reply draft"
}
```

> Replace the category list and score scale with exactly what your prompt in `Prepare Claude Request` uses.

If the output is invalid after both attempts, **Fallback Result** is used so the inquiry is still logged and handled by a human.

---

## 6. Setup

### Prerequisites
- n8n (cloud or self-hosted)
- Anthropic API key
- Google account (Sheets + Gmail OAuth)
- Slack workspace with a bot/app

### Credentials (create in n8n, never commit them)
| Node | Credential |
|------|------------|
| Claude Call 1 / Claude Call 2 | Header Auth: `x-api-key: <ANTHROPIC_API_KEY>`, plus header `anthropic-version: 2023-06-01` |
| Google Sheets nodes | Google Sheets OAuth2 |
| Gmail Draft Reply | Gmail OAuth2 |
| Slack nodes | Slack OAuth2 / Bot token |

### Google Sheet layout
One spreadsheet with these tabs:

| Tab | Written by |
|-----|-----------|
| `Runs` | Log Run |
| `Hot` | Add To Hot Tab |
| `Rejected` | Log Rejected Request |
| `Duplicates` | Log Duplicate |

### Import
1. n8n → **Workflows → Import from File** → select `workflow.json`.
2. Open **Config** and set your sheet ID, Slack channels and model name.
3. Re-attach credentials on every Google, Slack, Gmail and HTTP node.
4. Activate the workflow and use the **Production URL** for the demo.

---

## 7. Error Handling

| Failure | Behavior |
|---------|----------|
| Missing phone or message | Logged to `Rejected`, returns `400` |
| Duplicate submission | Logged to `Duplicates`, no Claude call, no alerts |
| Claude returns invalid JSON | One automatic retry with a stricter prompt |
| Retry also invalid | Fallback result, routed to a human |
| Node or API failure | Handled by the workflow's **Error Workflow** (set in Workflow Settings) |

---

## 8. Test Cases

Fill the **Actual** and **Pass** columns after running each case against the Production URL.

| # | Scenario | Input (summary) | Expected | Actual | Pass |
|---|----------|-----------------|----------|--------|------|
| 1 | Hot lead, English | Asks fee + enrollment today | Hot alert, Hot tab, Gmail draft, 200 | | ☐ |
| 2 | Hot lead, Bangla | Bangla message, wants to enroll | Same as #1 | | ☐ |
| 3 | Hot lead, Banglish | "Course e admit hobo, payment kivabe?" | Same as #1 | | ☐ |
| 4 | General info | Asks about syllabus only | Logged, no hot alert, 200 | | ☐ |
| 5 | Support issue | Complains about access or payment | Slack support escalation, 200 | | ☐ |
| 6 | Missing phone | No `phone` field | 400, row in `Rejected` | | ☐ |
| 7 | Missing message | Empty `message` | 400, row in `Rejected` | | ☐ |
| 8 | Duplicate | Same inquiry sent twice | Second one ignored, row in `Duplicates` | | ☐ |
| 9 | Invalid JSON from Claude | Force a bad output | Retry runs, then fallback if still bad | | ☐ |
| 10 | Spam / irrelevant | Random or promotional text | Logged only, no alerts | | ☐ |

---

## 9. Cost Estimate

Claude is called once per valid, non-duplicate inquiry (twice only on a retry).

```
monthly_cost ≈ inquiries × (input_tokens × input_price + output_tokens × output_price)
```

Fill in with your real numbers:

| Item | Value |
|------|-------|
| Model | `<model name>` |
| Avg input tokens / call | `<n>` |
| Avg output tokens / call | `<n>` |
| Inquiries / month | `<n>` |
| Retry rate | `<%>` |
| **Estimated monthly cost** | `<amount>` |

---

## 10. Known Limitations

- Duplicate detection only catches what the `Duplicate Check` logic can see; changed wording will slip through.
- Gmail replies are **drafts**, so a human must review and send them.
- Only one retry is made on invalid JSON.
- The webhook has no authentication unless you add it. Add a header token check before going live.

---

## 11. Repository Contents

```
.
├── README.md
├── workflow.json      # n8n export (credentials removed)
├── workflow.png       # screenshot of the canvas
└── tests/             # test evidence (optional)
```

---

**Built by:** ZS ROYAL ENGINEERING · AI Automation
