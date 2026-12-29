# Voicekhata
# VoiceKhata
**Speak. Record. Remember.**

A Telugu and English credit ledger for kirana stores and small merchants. Handwritten udhaar or appu records can get lost, especially when customers repay in several instalments. VoiceKhata lets the owner dictate or type an entry, check the customer and resulting balance, then confirm it. It keeps the full history and prepares reminders for the owner to send.

![VoiceKhata desktop](docs/dashboard-1440.png)

[Mobile screenshot](docs/dashboard-390.png) · [Laptop screenshot](docs/dashboard-1366.png) · [Technical walkthrough](TECHNICAL_EXPLANATION.md) · [Verification notes](PROJECT_STATUS.md)

**SmartDocs assessment prototype.** The complete ledger demo runs locally without an API key. A Groq key enables audio transcription and model-assisted command interpretation. The first visit opens a sample store, so reviewers can try the workflow immediately.

## Contents

- [Run on Windows](#run-on-windows) · [Two-minute demo](#two-minute-demo)
- [Using the ledger](#using-the-ledger) · [Commands and voice entry](#commands-and-voice-entry)
- [Configuration](#configuration) · [Architecture](#architecture) · [Project structure](#project-structure)
- [API reference](#api-reference) · [PowerShell example](#powershell-example)
- [Testing](#testing) · [Troubleshooting](#troubleshooting)
- [Deployment preparation](#deployment-preparation) · [Limits and next steps](#limits-and-next-steps)

## Run on Windows

### Prerequisites

| Requirement | When you need it |
|---|---|
| Python 3.11 with pip and venv | Backend, startup scripts and tests |
| PowerShell and two available ports, 3001 and 8001 | Windows launcher |
| A modern browser | Dashboard and ledger. The automated browser checks use Microsoft Edge |
| Internet access | Initial dependency installation and optional external services |
| Microphone and Groq key | Live speech entry only |

The frontend bundles its scripts, icons and fonts. Local setup requires no npm build or separate database server.

### Quick start

If you downloaded the ZIP, extract it first. Use the directory containing `start.ps1` and `backend`. Replace the example path if your checkout is elsewhere.

~~~powershell
Set-Location C:\VoiceKhata\VoiceKhata
powershell -ExecutionPolicy Bypass -File .\start.ps1
~~~

The script installs Python packages in .venv, initializes SQLite, checks both servers and opens [VoiceKhata](http://localhost:3001). Use -NoBrowser to skip opening a window. Stop the local servers before restarting or changing configuration.

| Local service | Address | Expected result |
|---|---|---|
| Frontend | [localhost:3001](http://localhost:3001) | Dashboard with sample records on first visit |
| API health | [localhost:8001/health](http://localhost:8001/health) | `{"status":"ok"}` |
| Interactive API | [localhost:8001/docs](http://localhost:8001/docs) | Swagger UI |

### Stop the servers

~~~powershell
powershell -ExecutionPolicy Bypass -File .\stop.ps1
~~~

The stop script checks the recorded process IDs, executable and ports before stopping the launcher's processes. It leaves the SQLite database in place.

### Manual start

Use the project root in both terminals with Python 3.11 on your PATH. Stop manually launched servers with Ctrl+C in each terminal.

~~~powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r backend/requirements.txt
.venv\Scripts\python -m uvicorn backend.main:app --port 8001 --no-access-log
# Second terminal
.venv\Scripts\python -m http.server 3001 --bind 127.0.0.1 --directory frontend
~~~

## Two-minute demo

1. The first visit opens a private demo for **Sri Lakshmi Kirana Store**, with 30 synthetic customers and 180 dated transactions. Phone numbers are intentionally empty. Settings → Use my store switches to an independent empty ledger. Try demo returns to the sample ledger. Reset demo replaces only the current demo.
2. Select Type command and try “Ramesh ki 500 rupayalu appu ichanu”. Choose between Ramesh and Ramesh Kumar. Check the amount, review and confirm. Check the change in total outstanding.
3. Open that customer and record a ₹200 payment. Review the remaining debt. Use Correct or Reverse to demonstrate the audit trail. Download a PDF statement.
4. Switch to తెలుగు. Open the assistant and try “Ee roju entha credit ichanu?” or “Who owes me the most money?”.
5. In Reminders, choose a customer and preview the Telugu or English message. Copy it or open WhatsApp. Sending is always manual. Reports includes date filters, charts, PDF and CSV downloads.

## Using the ledger

### Choose the right store

The demo and your personal store have separate access tokens. **Reset demo** invalidates your current demo token and creates a fresh sample store. It leaves your personal ledger intact. The reset is useful before a presentation.

Choose **Use my store** for a blank ledger. In **Settings**, enter your store name, owner name, preferred language and default credit period. The initial credit period is 14 days. The application accepts 0 through 365 days. The top-bar language switch remembers your preference in the current browser. Each customer's language also determines the initial reminder language.

> Keep the same browser profile and frontend address. The browser stores the access token, while the server stores the ledger. Clearing site data or switching between localhost and 127.0.0.1 can make an existing store inaccessible. This prototype has no account recovery.

### Everyday tasks

| Task | Where to go | What to check |
|---|---|---|
| Find a customer | Customers → search by name or phone | Check the ID when names are similar |
| Create an account | Add customer | A name is required. Phone is optional and accepts 10–15 digits with an optional leading + |
| Give credit | Add credit → Review transaction | Check the amount in rupees, transaction date, due date and updated balance |
| Receive a payment | Record payment → Review transaction | Confirm the customer and amount. A partial payment leaves the rest outstanding |
| Fix an entry | Transactions → Correct | Verify the replacement. The original is marked reversed and linked through the audit log |
| Undo an entry | Transactions → Reverse | Check that later payments still have enough credit to settle against |
| Retire a customer | Customer profile → Archive | History and debt remain in the ledger. Restore the customer to record new entries |
| Download a statement | Customer profile → Statement | Select the dates and choose PDF or CSV |
| Review late payments | Reminders → overdue filter | Choose 7+, 15+, 30+ or 60+ days and review the last repayment |

### How balances work

**Outstanding balance = confirmed credit − confirmed payments.** The backend stores money in integer paise and uses Indian Standard Time for the business date. A credit becomes overdue the day after its due date, and only its unpaid portion counts.

Payments settle the oldest credit first, using first-in, first-out allocation (FIFO). For a customer starting with no balance, the following four entries leave ₹200 outstanding.

| Entry | First credit left | Second credit left | Outstanding |
|---|---:|---:|---:|
| ₹500 credit | ₹500 | ₹0 | ₹500 |
| ₹300 credit | ₹500 | ₹300 | ₹800 |
| ₹200 payment | ₹300 | ₹300 | ₹600 |
| ₹400 payment | ₹0 | ₹200 | ₹200 |

The last payment clears ₹300 from the first credit and ₹100 from the second. A correction, backdated payment or reversal must leave a valid balance at **every** point in the timeline. The backend rejects overpayments, future transaction dates, nonpositive amounts and due dates earlier than the credit.

### Reports and reminders

The dashboard calculates totals from the store's transactions. The active customer count excludes archived customers. Their unpaid debt still contributes to outstanding credit.

- **Reports** includes daily credit, daily collections, weekly transactions, monthly activity, customer balances, overdue customers and custom ranges. Select the dates and press **Apply**. Balance reports show the position at the end of the selected period.
- **PDF statements** show the store, customer, period, opening balance, activity, closing balance and generation date. Long cell contents may be shortened. CSV keeps the full descriptions and uses integer paise for monetary columns.
- **WhatsApp reminders** start as editable drafts. A 10-digit phone number gets India's country code 91. Check the recipient and wording before sending. The history records draft generation, not delivery or subsequent edits. Demo customers have no phone numbers.

## Commands and voice entry

Open **Type command** to use the parser without a microphone. The examples below describe the intended interpretation. Actual balances come from the selected store.

| Command | Expected result |
|---|---|
| Ramesh ki 500 rupayalu appu ichanu | Prepare a ₹500 credit and ask which Ramesh in the demo |
| రమేష్ కి ఐదు వందల రూపాయలు అప్పు ఇచ్చాను | Prepare the same credit using Telugu number words |
| Ramesh 200 rupayalu kattadu | Prepare a ₹200 repayment |
| Suresh paid 300 rupees | Prepare a ₹300 repayment, subject to available credit |
| Add 750 rupees credit to Ravi | Prepare a credit and show matching customers |
| Ramesh inka entha ivvali? | Look up balances for matching customers |
| How much money do I need to collect? | Return total outstanding credit |
| Show customers who haven't paid for 30 days | List customers with sufficiently old unpaid credit and no recent repayment |
| Ee roju entha credit ichanu? | Return today's credit |
| Ee roju entha amount vachindi? | Return today's collections |

Khata Assistant also supports questions such as “Who owes me the most money?” and “What was my total collection last week?” Last week means the previous Monday through Sunday.

### From speech to confirmation

1. Configure Groq, open the microphone panel, select **Start recording** and allow microphone access. Speak one transaction at a time.
2. The browser displays a timer and waveform. Stop the recording to upload it. The recorder stops automatically after about a minute.
3. The backend checks the file type, signature and 8,000,000-byte limit. It accepts WebM, Ogg, WAV and MP4 audio and forwards it to Whisper for transcription.
4. The interpreter extracts a proposed intent, name and amount. Pydantic checks the structure. The backend resolves customers and calculates balances. The model has no database query interface.
5. Review the transcript, choose the correct customer or add a new one, and fix any missing details. Check the previous and updated balances before selecting **Confirm transaction**. You can also edit, cancel or record again.

When no key is configured, manual entry and typed rules remain available. If transcription fails, type the command. If model classification fails, the backend tries local rules. These rules cover common phrases and number expressions. Unusual word order, accents and spelling variations may require manual correction.

## Configuration

No key is needed for the ledger, typed commands, deterministic assistant or reports. To use speech, copy .env.example to .env in the project root and set GROQ_API_KEY there. Restart the API. Use a microphone-capable browser on localhost or HTTPS. Audio and typed commands go to Groq when configured. Avoid real customer details in demonstrations.

| Variable | Purpose |
|---|---|
| GROQ_API_KEY | Optional server secret, never set in frontend files |
| GROQ_LLM_MODEL | Defaults to openai/gpt-oss-20b |
| GROQ_WHISPER_MODEL | Defaults to whisper-large-v3-turbo |
| DATABASE_URL | Defaults to sqlite:///voicekhata.db relative to the working directory |
| FRONTEND_URL | Allowed frontend origins, comma separated, including protocol and port |
| window.API_URL | Public backend origin in frontend/config.js, without trailing slash |

See [Groq's model catalogue](https://console.groq.com/docs/models) for model availability. On transcription failure type the command manually. Classification failures fall back to rules.

To create a local configuration without replacing an existing file, run the following in PowerShell.

~~~powershell
if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item -LiteralPath .env.example -Destination .env
}
~~~

Edit the copy in a text editor. Keep the key out of frontend files, screenshots, Git and submission archives. With a key enabled, both typed commands and transcripts may include customer details sent to Groq. Use synthetic examples for demonstrations. The application does not keep a permanent copy of the raw recording.

## Architecture

~~~mermaid
flowchart LR
  UI[HTML and vanilla JS] -->|Fetch with bearer token| API[FastAPI and Pydantic]
  UI --> Charts[Chart.js]
  API --> NLP[Command interpreter]
  NLP --> Rules[Local rules]
  NLP -->|Optional audio and text| Groq[Whisper and LLM]
  API --> Ledger[Ledger and reports]
  Ledger --> SQL[SQLAlchemy]
  SQL --> DB[(SQLite or PostgreSQL)]
  Ledger --> Export[Pandas and ReportLab]
~~~

The responsive single-page interface uses hash navigation, Lucide, Inter and Noto Sans Telugu. Backend modules separate routes, commands, ledger replay, analytics, exports and SQLAlchemy models.

| Database table | Meaning |
|---|---|
| stores | Merchant preferences, default credit term and language |
| demo_sessions | Hashed bearer token, store ID, demo flag and expiry |
| customers | Store-owned identity, contact information, notes and archive flag |
| transactions | Dated integer paise entries, status, method, due date and per-customer retry key |
| credit_allocations | Payment-to-credit links and settled amounts |
| reminders | Generated message drafts with customer and time |
| audit_logs | Create, reversal and correction records with transaction ID |

## Project structure

~~~text
VoiceKhata/
├── frontend/
│   ├── index.html          Single-page application shell
│   ├── app.js              Views, language switching, recorder and Fetch requests
│   ├── style.css           Desktop and mobile layouts
│   ├── config.js           Public API origin
│   ├── assets/             Chart.js, Lucide, fonts, logo and licenses
│   └── vercel.json         Static hosting headers
├── backend/
│   ├── main.py             FastAPI routes, request validation and store access
│   ├── models.py           SQLAlchemy models, connections and business clock
│   ├── ledger.py           FIFO replay, allocation rebuilds and demo data
│   ├── commands.py         Speech upload, model extraction, rules and assistant
│   ├── analytics.py        Chart series and overdue ageing
│   ├── reports.py          CSV and PDF generation
│   ├── *.ttf               Embedded PDF fonts
│   └── requirements.txt    Python dependencies
├── tests/                  Pytest suite and Playwright scripts
├── docs/                   Desktop, laptop and phone screenshots
├── .env.example            Configuration template
├── start.ps1 / stop.ps1    Windows process management
├── render.yaml             Backend deployment configuration
├── PROJECT_STATUS.md       Test results and limitations
└── TECHNICAL_EXPLANATION.md  Implementation and interview notes
~~~

## API reference

The local API base is `http://localhost:8001`. Open [Swagger UI](http://localhost:8001/docs) to try requests or inspect the [OpenAPI schema](http://localhost:8001/openapi.json). Create a session with an empty POST request to `/api/demo` or `/api/session`. In Swagger, paste the returned token into **Authorize**. Other clients send `Authorization: Bearer <token>`.

Only the health check and the two session creation routes in this table are public. Use customer and transaction IDs returned by the current store.

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Check that the API responds |
| POST | `/api/demo` | Create a seeded store and return its token |
| POST | `/api/session` | Create a blank store and return its token |
| POST | `/api/demo/reset` | Revoke the demo token and return a replacement |
| GET | `/api/dashboard` | Read store settings, KPIs, customers, transactions and chart data |
| GET, PATCH | `/api/settings` | Read or update store details and credit terms |
| GET, POST | `/api/customers` | List or create customers |
| GET, PATCH | `/api/customers/{id}` | Read or edit a customer |
| PATCH | `/api/customers/{id}/archive` | Toggle archive status. Calling it twice restores the starting state |
| GET | `/api/customers/{id}/transactions` | Read one customer's history |
| GET, POST | `/api/transactions` | Read the store timeline or commit a reviewed entry |
| POST | `/api/transactions/preview` | Validate and compute balances, then roll back the preview |
| POST | `/api/transactions/{id}/reverse` | Reverse a confirmed entry and rebuild allocations |
| GET | `/api/audit` | Read creation, reversal and correction events |
| POST | `/api/voice/transcribe` | Send multipart audio in the field `file` |
| POST | `/api/voice/parse` | Interpret text without saving a transaction |
| POST | `/api/assistant/query` | Classify a ledger question and return the result |
| GET | `/api/reminders` | Read outstanding accounts and generated drafts |
| POST | `/api/reminders/generate` | Create a draft using `customer_id` and `language` |
| GET | `/api/reports/{kind}` | Retrieve a report as JSON |
| GET | `/api/reports/customer/{id}` | Retrieve one customer's statement |
| GET | `/api/reports/export/{fmt}` | Download a PDF or CSV |

Both text endpoints accept the following JSON. The text must contain 1–400 characters. Supported language values are `en` and `te`.

~~~json
{
  "text": "Ramesh ki 500 rupayalu appu ichanu",
  "language": "en"
}
~~~

For transaction commands, inspect `intent`, `matches`, `needs_clarification`, `transaction_type` and `amount_paise`. For questions, display `answer`. Never use a parsed response alone as authority to commit a transaction.

### Report parameters

- Report kinds are `daily`, `collections`, `weekly`, `monthly`, `outstanding`, `overdue`, `range` and `customer`.
- Supply inclusive `start` and `end` dates as `YYYY-MM-DD`. The end date cannot be in the future.
- Use `/api/reports/export/csv?kind=monthly` for monthly transactions. For a statement use `/api/reports/export/pdf?kind=customer&id=<customer_id>` with the chosen customer ID.

## PowerShell example

Run these blocks in order in one PowerShell window while the backend is running. This creates a separate demo session from the one in your browser. The first block **only previews** a ₹500 credit. It uses a customer ID from the new session and keeps the token in memory.

~~~powershell
$api = 'http://localhost:8001/api'
$demo = Invoke-RestMethod -Method Post -Uri "$api/demo"
$headers = @{ Authorization = "Bearer $($demo.token)" }
$customers = Invoke-RestMethod -Uri "$api/customers" -Headers $headers
$customer = $customers | Where-Object { $_.name -eq 'Ramesh' } | Select-Object -First 1

$entry = @{
    customer_id = $customer.id
    transaction_type = 'CREDIT'
    amount_paise = 50000
    description = 'Sample grocery purchase'
    entry_method = 'manual'
    idempotency_key = [guid]::NewGuid().ToString()
}
$request = @{
    Method = 'Post'
    Headers = $headers
    ContentType = 'application/json'
}
$preview = Invoke-RestMethod @request -Uri "$api/transactions/preview" -Body ($entry | ConvertTo-Json)
$preview | Select-Object customer_id, transaction_type, amount_paise, previous, balance
~~~

Check the customer and both balances in paise. **Run the next block only if you want to save the demo entry.** The web interface normally handles this confirmation. Direct API clients must implement their own review step.

~~~powershell
$entry.expected_balance = $preview.previous
$saved = Invoke-RestMethod @request -Uri "$api/transactions" -Body ($entry | ConvertTo-Json)
$saved | Select-Object id, status, balance
Invoke-RestMethod -Uri "$api/customers/$($customer.id)/transactions" -Headers $headers
~~~

For a payment, build a fresh request with `transaction_type = 'PAYMENT'`, a new key and no due date. For a correction, include `correction_of` with the original transaction ID. Review the replacement using the same preview process.

If a response is lost, check the history before trying again. Retry an unchanged entry with its original `idempotency_key`. Reusing a key for different data on the same customer can return HTTP 409. If the customer's balance changed after preview, fetch a new preview and review it again.

## Testing

Run the commands from the project root after installing dependencies. The backend tests start their own test client. The three browser scripts require both local servers.

~~~powershell
.venv\Scripts\python -m pytest -q
.venv\Scripts\python -m pip install playwright
# With both servers running locally and Microsoft Edge installed
.venv\Scripts\python tests/browser.py
.venv\Scripts\python tests/controls.py
.venv\Scripts\python tests/recording.py
~~~

Pytest uses a temporary database. Browser tests use new local demo sessions and write screenshots. Run these tests without a live provider key. The recording test uses synthetic audio and intercepts the transcription request.

| Previously recorded check | Result |
|---|---|
| Pytest | 35 passed, one TestClient deprecation warning |
| Edge at 1440 × 900, 1366 × 768 and 390 × 844 | Passed the scripted dashboard, transaction, language and download workflows |
| Additional controls | Passed archive and restore, report filters, settings, demo reset and intercepted WhatsApp navigation |
| Synthetic recording | Passed audio capture, timer, multipart upload and review with a stub transcript |

See [PROJECT_STATUS.md](PROJECT_STATUS.md) for test scope. Live Groq recognition, physical microphones, real WhatsApp delivery, PostgreSQL hosting and cloud deployments remain unverified.

## Troubleshooting

| Symptom | What to do |
|---|---|
| Python or pip is missing | Run `python --version` and `py -0p`. Make Python 3.11 available before creating the virtual environment |
| Port 3001 or 8001 is in use | Check whether VoiceKhata is already running. Use the stop script for a previous launcher session. Leave unrelated processes alone |
| Dashboard shows Retry | Open the health URL. Check `8001.log` for backend startup errors and `3001.log` for frontend requests |
| Browser reports a CORS error | Compare the exact browser origin with `FRONTEND_URL` and the API origin with `frontend/config.js`. Restart the API after editing .env |
| Microphone option is unavailable | Check the backend key, restart the API, grant microphone permission and use localhost or HTTPS. Type a command while investigating |
| Demo returns HTTP 401 | Reload the page after the expired token is rejected. Demo tokens expire after seven days |
| HTTP 404 for a customer | Fetch customers with the current token. IDs from another demo or a reset session will not work |
| HTTP 409 when saving | Review the current balance and history. Check for a stale preview, reversed entry or conflicting retry key |
| HTTP 422 on a payment | Check the amount in paise, date, active status and available credit on that date. Omit the payment due date |
| Old entries appear to be missing | Check demo versus personal mode, browser profile, frontend origin, archive filter and database path before changing anything |
| Downloaded CSV amounts look 100 times too large | The monetary columns use paise. Divide by 100 for rupee display |

## Deployment preparation

1. Use this folder as the repository root. Exclude .env, database files, logs, local environments and node_modules. Keep the packaged fonts, licenses and frontend assets.
2. Create a persistent PostgreSQL database. Set DATABASE_URL to its private connection URI e.g. postgresql://USER:PASSWORD@HOST:5432/DBNAME with the provider's required TLS options. SQLAlchemy uses psycopg 3. New tables initialize on startup. Existing SQLite data is not imported.
3. Configure the Render web service from render.yaml. Set FRONTEND_URL to the exact Vercel origin and optionally set GROQ_API_KEY in Render secrets. Verify /health and /docs. Avoid temporary cloud filesystems for SQLite.
4. Set window.API_URL in frontend/config.js to the Render HTTPS origin. On Vercel select frontend as project root, static hosting, no build command and the current directory as output. Verify the final origin matches Render CORS. Test a fresh demo from the HTTPS URL.
5. Before accepting real customer records add account login, recovery, role controls, abuse protection, backup and retention policies. No external deployment has been performed.

## Limits and next steps

This is an assessment prototype. The browser holds the only store credential in localStorage. Clearing site data loses access. Shared browser profiles share that credential. Keep exports and restrict access. Demo credentials expire after seven days. Expiry does not purge old data. A production service needs scheduled cleanup and rate limits on store creation, transcription and export endpoints. Dashboard snapshots and client pagination suit small ledgers. OCR and offline sync are future work. Review speech results, due dates, phone numbers and customer identity before acting.

