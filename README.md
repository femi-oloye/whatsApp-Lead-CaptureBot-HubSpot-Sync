# whatsApp-Lead-CaptureBot-HubSpot-Sync
WhatsApp Lead Capture Bot + HubSpot Sync for a real estate agent

# Project Goal
Capture leads via WhatsApp, qualify them with a short conversational flow, auto-create/update contacts in HubSpot, and trigger an automated 1-hour follow-up message — delivered as a turnkey bot a real estate agent can use immediately.

# Discovery and Scope
## Objectives of this phase
- Define who the bot will serve and the exact outcomes it must deliver.
- Finalize required data fields, integration endpoints, and business rules.
- Produce a one-page spec with acceptance criteria, timeline, and deliverables you can share with the client.

## Deliverables from Discovery
- One-page Project Spec (title, goal, scope, timeline, price, deliverables)
- Required-fields list (HubSpot mapping)
- Channel & infra decisions (WhatsApp provider, sandbox vs live)
- Acceptance criteria checklist (what “done” looks like)
- Risk & constraints log
- Sign-off line for client approval

# Whatsapp Lead Capture Bot Intake Form
Please fill out the form below and paste your answers back here or save as a markdown file in your repo

1. Business and Contact
- Business name:
- Primary contact name:
- Primary contact role:
- Primary contact email:
- Primary contact phone:

2. Project Goal and Metrics
- Primary goal (capture leads / book appointments / qualify leads / other):

- Top 3 KPIs to measure success (e.g., leads per day, time-to-first-response, booking rate):
  1.
  2.
  3.

3. Target Audience and Use Cases
- Who messages this WhatsApp number (buyers, renters, coaching clients, general inquiries, etc.):
- Example user intents or sample messages (1–2 real examples):

4. Required Data Fields to Capture
- Minimum fields to collect (list each on a new line):
- Name
- Phone number
- Intent (buy / sell / rent / other)
- Location / area of interest
- Budget range
- Additional fields:

5. HubSpot Details
- HubSpot account available (Yes / No):
- HubSpot portal ID or owner email:
- HubSpot properties to update or create (list internal names if known):
- Upsert key to use (phone / email / other):

6. WhatsApp and Messaging Provider
- Preferred WhatsApp provider (WhatsApp Cloud API / Twilio / Other):
- Do you have a verified WhatsApp Business account and phone number (Yes / No):
- Sender number to use (if known):
- Use sandbox/test number first (Yes / No):

7. Entry Points and Traffic Sources
- How will users reach WhatsApp (website CTA, Facebook/Instagram ads, organic link, QR code, manual share):
- Specific landing pages or ads to integrate (list URLs or names):

8. Integrations and Automation Tools
- Primary CRM or datastore (HubSpot / Google Sheets / Airtable / Notion / Other):
- Orchestration tool (n8n / Make / Zapier / None):
- Calendar needed (Calendly / Google Calendar / None):
- Analytics or log destination (Google Sheet / Slack / Email / Other):

Business Rules and Lead Qualification
- Qualification logic (e.g., budget >= $X → hot lead):
- Duplicate handling policy (upsert on phone → update existing / always create new):
- Follow-up schedule desired (e.g., 1 hour, 24 hours, 3 days):
- Opt-out keyword and handling (e.g., STOP → confirm opt-out and stop messages):

10. AI Behavior and Compliance
- Use ChatGPT for open replies and qualification (Yes / No):
- Allowed automated message types (transactional only / marketing allowed with consent):
- Languages required (list languages):
- Consent requirements (explicit consent required? Yes / No; exact text to record if provided):

11. Security and Access
- Who will provide API keys and credentials (Client / Contractor):
- Where should credentials be stored (client vault / shared secure file / other):
- Any special security or privacy constraints:

12. Timeline and Budget
- Desired delivery date:
- Budget constraints or target price:

13. Acceptance Criteria
Tick the items that define “done” for this project

- [ ] Contact created or updated in HubSpot within X minutes of chat completion
- [ ] No duplicate contacts created for same phone number (upsert works)
- [ ] Follow-up message sent at scheduled time and logged
- [ ] Bot validates phone input and prompts correction on invalid input
- [ ] Consent recorded in HubSpot with timestamp
- [ ] Demo video provided and approved by client

14. Additional Notes and Special Requirements
- Notes:

Client Sign-off
I confirm the details in this Project Spec and approve the scope, timeline, and acceptance criteria.

- Client name:
- Signature (typed):
- Date:
