# 🧾 Invoice Agent — n8n Workflow

> Send an invoice photo to Telegram, and the agent automatically extracts all data, saves it to Google Sheets, creates a calendar reminder, uploads the file to Google Drive, and replies with a summary — all in seconds.

---

## 🔄 What It Does

```
User sends invoice photo to Telegram bot
       ↓
Download image from Telegram
       ↓
OCR scan via ocr.space API
       ↓
AI extracts structured data (Mistral)
       ↓
┌──────────────────┬─────────────────────┬──────────────────────┐
│  Google Calendar  │   Google Sheets DB   │   Google Drive       │
│  (due date event) │  (invoice record)    │  (original image)    │
└──────────────────┴─────────────────────┴──────────────────────┘
       ↓
Invoice Agent composes a friendly summary
       ↓
Telegram bot replies to user with summary + Drive link
```

---

## 🧩 Workflow Nodes

| Node | Type | Purpose |
|------|------|---------|
| Telegram Trigger | Trigger | Listens for incoming photos from users |
| Download File | Telegram | Downloads the photo file from Telegram servers |
| Analyze Image | HTTP Request | Sends image to ocr.space for text extraction |
| Set1 | Set | Stores raw OCR text for downstream nodes |
| AI Agent | AI Agent | Extracts structured invoice fields from OCR text |
| Code in JavaScript | Code | Parses and normalizes AI JSON output |
| Create an event | Google Calendar | Creates a due-date reminder event |
| Update Database | Google Sheets | Appends invoice record to spreadsheet |
| Telegram (download) | Telegram | Re-downloads file for Drive upload |
| Add Invoice Image to Drive | Google Drive | Saves the invoice image to a Drive folder |
| Set | Set | Combines all data (OCR, Drive link, Calendar link) |
| Invoice Agent | AI Agent | Generates a friendly user-facing summary |
| Reply | Telegram | Sends the summary back to the user |

---

## 📊 Extracted Invoice Fields

The AI extracts these fields from OCR text:

| Field | Description |
|-------|-------------|
| `invoiceNumber` | Invoice # / Reference number |
| `invoiceDate` | Date of invoice (YYYY-MM-DD) |
| `dueDate` | Payment due date (YYYY-MM-DD) |
| `subtotalAmount` | Pre-tax amount |
| `taxAmount` | Tax / VAT amount |
| `totalAmount` | Final total |
| `billingAddress` | Bill To address |
| `notes` | Terms, instructions, notes |

All amounts are normalized to 2 decimal places. Dates are validated to `YYYY-MM-DD` format.

---

## ⚙️ Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- A Telegram bot (create one via [@BotFather](https://t.me/BotFather))
- Mistral Cloud API key
- Google account with Sheets, Drive, and Calendar access
- Free [ocr.space](https://ocr.space/ocrapi) API key

### Credentials Needed

| Service | Credential Type |
|---------|----------------|
| Telegram Bot | `telegramApi` |
| Mistral Cloud | `mistralCloudApi` |
| Google Sheets | `googleSheetsOAuth2Api` |
| Google Drive | `googleDriveOAuth2Api` |
| Google Calendar | `googleCalendarOAuth2Api` |

### Things to Configure Before Running

**Google Sheets** — Update the spreadsheet ID in the **Update Database** node:
```
1In8sLcV4J8sKZe452F7qbwFW6w_DouOFLAyZNLwiXVg  ← replace with your sheet ID
```
Your sheet needs these columns: `Invoice Number`, `Date`, `Total Amount ($)`, `Billing Address`, `Due Date`, `Notes`, `tax`, `subtotal`

**Google Drive** — Update the folder ID in **Add Invoice Image to Drive**:
```
11dO1CybxyOXnGjXX9uwnD_VKlHJs6fDQ  ← replace with your Drive folder ID
```

**Google Calendar** — Update the calendar ID in **Create an event**:
```
b277743d86a162c9...@group.calendar.google.com  ← replace with your calendar ID
```

**OCR API Key** — Replace the key in **Analyze Image** headers:
```
K86946843788957  ← replace with your ocr.space API key
```

---

## 💬 Example Interaction

**User sends:** *[photo of invoice]*

**Bot replies:**
```
Thank you for submitting your invoice!

Here are the key details:
• Total Amount: $1,250.00
• Due Date: 2025-06-15
• Notes: Payment due within 30 days

Your invoice has been saved to Google Drive.
Click here to view it.

A calendar reminder has also been set for the due date.
```

---

## 📁 Files

```
├── invoice-agent.json    # n8n workflow export (import this into n8n)
└── README.md
```

### How to Import
1. Open your n8n instance
2. Go to **Workflows → Import from File**
3. Select `invoice-agent.json`
4. Connect all credentials listed above
5. Update the Google Sheets, Drive, and Calendar IDs
6. Replace the OCR API key
7. Activate the workflow
8. Send an invoice photo to your Telegram bot
