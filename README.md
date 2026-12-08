# Car Mechanic Ticket Automation & Workshop Analytics (n8n + Power BI)

An end-to-end automotive workshop ticketing and analytics solution. Customers submit repair requests conversationally via a **Telegram Bot** powered by **n8n** and **Google Gemini** (with **OpenRouter** fallback), tickets and audit logs are automatically recorded in **Google Sheets** (with a clear migration path to **PostgreSQL**), and live operational KPIs are tracked in **Power BI**.

---

## Architecture Overview

1. **Telegram Intake & AI Assistant (`n8n`):**
   * Guides customers step-by-step to collect required vehicle and contact details (`Name`, `Phone Number`, `Email`, `Car Maker`, `Car Model`, `Issue` category, and `Issue Comment`).
   * Supports `/price` to display preliminary inspection and repair estimates directly from the pricing sheet, and `/reset` (or `/cancel`, `/start`) to clear session memory and start fresh.
   * Enforces prompt-injection guardrails and deterministic server-side validation (`Validate and Sanitize`) before allowing ticket creation.
2. **Ticket Logging, Audit Trail & Notifications (`n8n`):**
   * Generates sequential daily ticket IDs (`TKT-DDMMYYYY-0001`), appends records to the `Ticket Issue` sheet, and invokes the `Ticket Status Helper` sub-workflow to maintain an append-only `Status Log`.
   * Looks up issue-specific preliminary estimates and sends formatted confirmation messages to both **Telegram** and **Gmail** (with workshop team CC for single-thread email follow-ups).
3. **Workshop KPI Dashboard (`Power BI`):**
   * Connects to the ticket data to track open/pending jobs, issue category breakdowns, vehicle make/model trends, and resolution turnaround times.

---

## Repository Structure

```text
car-mechanic-ticket-automation/
├── README.md
├── .gitignore
├── n8n/
│   ├── Car_Mechanic_Telegram_Requests_v2_sanitized.json
│   ├── Ticket_Status_Helper_sanitized.json
│   ├── validate-and-sanitize.js
│   └── architecture-diagram.drawio
└── powerbi/
    ├── Car Mechanic Tickets.pbix        # or .pbip project folder
    ├── dax-measures.dax
    └── screenshots/
        ├── overview-dashboard.png
        └── open-tickets-card.png
```

---

## Setup & Configuration

### 1. Google Sheets Schema
Create a Google Spreadsheet with the following three tabs:

* **`Ticket Issue`**: `Ticket number`, `Name`, `Phone Number`, `Email`, `Car Maker`, `Car Model`, `Issue`, `comment`, `Ticket Raise`, `Resolve`, `Chat ID`, `Followup Stage`, `Followup Notes`, `Send Followup`, `Last Updated`
* **`Assesment Price`**: `Issue`, `Inspection Fee`, `Approx Repair Range`, `Inspection Notes`
* **`Status Log`**: `Log ID`, `Ticket number`, `Timestamp`, `Old Resolve`, `New Resolve`, `Followup Stage`, `Updated By`, `Notes`

### 2. n8n Workflow Import
1. Import `n8n/Ticket_Status_Helper_sanitized.json` first and note its assigned workflow ID.
2. Import `n8n/Car_Mechanic_Telegram_Requests_v2_sanitized.json`.
3. Configure your own credentials in n8n for:
   * **Telegram Bot API**
   * **Google Gemini (PaLM) API** & **OpenRouter API** (fallback model)
   * **Google Sheets OAuth2** & **Gmail OAuth2**
4. Replace `YOUR_GOOGLE_SHEET_ID` in the Google Sheets nodes with your spreadsheet ID, update `team@example.com` in the Gmail CC field, and link the `Call 'Ticket Status Helper'` node to your imported sub-workflow ID.
5. Activate both workflows.

### 3. Power BI Dashboard
1. Open `powerbi/Car Mechanic Tickets.pbix` (or `.pbip`) in **Power BI Desktop**.
2. Update the data source connection to point to your `Ticket Issue` and `Status Log` tables (or PostgreSQL database if migrated).
3. Click **Refresh** to load your ticket metrics and visuals.

---

## Future Roadmap: Migrating to PostgreSQL
While Google Sheets provides an accessible spreadsheet UI for workshop staff during prototyping, **PostgreSQL** is the recommended production upgrade:
* Native **n8n Postgres** nodes for reliable `Upsert` ticket updates and concurrent status logging.
* Persistent **Postgres Chat Memory** in n8n so active conversations survive container or Raspberry Pi restarts.
* Native **Power BI PostgreSQL connector** with query folding and fast relational reporting.

![Dashboard](power_bi/Screenshot/overview-dashboard.png)

![Architecture](n8n/workflowv2.drawio.png)
