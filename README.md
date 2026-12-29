# HR Workflow Automation Agent (n8n)

An HR helpdesk for retail store employees, built with n8n, Google Gemini, Google Sheets and Gmail.

## How it works
```mermaid
flowchart LR
  E[Employee chat] --> H[HR Helpdesk] <--> S[(HR Helpdesk sheet)]
  H --> C[(HR Confidential sheet)]
  O[HR officer] --> A[HR Assistant] <--> S
  S --> D[Daily Digest] --> M1[Email to HR]
  S <--> L[Leave Alerts] --> M2[Email to employee]
```

## Repository structure
- `workflows/`: n8n JSON files
- `screenshots/`: images of the working system
- `report/`: project report

## Screenshots
![HR Helpdesk workflow](screenshots/1-helpdesk-workflow.png)
![HR Assistant](screenshots/4-hr-assistant.png)
![Dashboard](screenshots/3-dashboard.png)

## Features
- Answers HR policy questions in chat
- Creates tickets and shows their status
- Keeps the text of sensitive complaints in a separate private sheet
- Shows leave balance, takes leave requests and emails the manager
- Emails employees when leave is approved or rejected
- Shows pending onboarding documents
- Lets HR officers view and update tickets by chat
- Sends HR a daily summary

## Workflows
| File | What it does |
|---|---|
| HR_Helpdesk.json | Employee chat: questions, tickets, leave and documents |
| HR_Assistant.json | HR officer chat: view and update tickets |
| HR_Daily_Digest.json | Daily email of open tickets at 9 AM |
| HR_Leave_Alerts.json | Hourly check that emails leave decisions |

## Google Sheets setup
Spreadsheet `HR Helpdesk`:

| Tab | Headings in row 1 |
|---|---|
| tickets | ticket_id, created_at, emp_id, priority, summary, status, assigned_to, hr_reply |
| employees | emp_id, name, role, store, CL, SL, EL, aadhaar, pan, photos, bank, education, address, email |
| leave_requests | request_id, created_at, emp_id, type, start, end, days, status, notified |

A separate spreadsheet `HR Confidential`, shared only with the Internal Committee:

| Tab | Headings in row 1 |
|---|---|
| Cases | ticket_id, created_at, message |

A `Dashboard` tab with formulas and a chart can be added to summarise tickets, leave and documents. Use made-up data for testing. Store only Yes or No for documents, never ID numbers.

## Install
1. Create the sheets above.
2. Import each JSON file from `workflows/` into n8n.
3. Add your own Gemini, Google Sheets and Gmail credentials.
4. Select your sheet in every Google Sheets node, then check the columns and filters.
5. Replace `your-email@example.com` in the Gmail nodes.

## Chat commands
- `balance VM001`
- `apply CL VM001 2027-01-11 to 2027-01-12`, then `confirm apply ...`
- `leave status LV-123456`
- `documents VM001`
- `status of HR-123456`

## Limitations
- There is no employee login. Anyone can use another employee's ID or a ticket or request number.
- Sensitive messages are detected by keywords, which can miss some.
- n8n execution history stores chat messages, including complaints.
- The policies are samples.
- Leave days include weekly offs.
- Keep HR Assistant private. It can read and change tickets.

## Future scope
Employee login, WhatsApp, real HR system, interview scheduling, resume screening with human review.
