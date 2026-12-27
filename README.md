# HR Workflow Automation Agent (n8n)

An HR helpdesk for retail store employees, built with n8n, Google Gemini, Google Sheets and Gmail.

## Workflows
| File | What it does |
|---|---|
| HR_Helpdesk.json | Answers HR policy questions, creates tickets and shows ticket status |
| HR_Assistant.json | Lets HR officers view and update tickets by chat |
| HR_Daily_Digest.json | Emails HR a daily summary of open tickets |

## Setup
1. Create a Google Sheet with a tab named `tickets` and these headings:
   `ticket_id, created_at, emp_id, priority, summary, status, assigned_to, hr_reply`
2. Import each JSON file into n8n.
3. Add your own Gemini, Google Sheets and Gmail credentials.
4. Select your sheet in every Sheets node, then check the column values and filters.
5. Replace `your-email@example.com` in the Gmail nodes.

## Limitations
- The policies are samples. Replace them with real ones.
- There is no employee login, so anyone with a ticket number can see its status.
- Keep HR Assistant private. It can read and change tickets.
