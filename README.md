Internlytic Automation Project

Project Overview

This project automates intern record management using n8n, Google Sheets, and Gmail.

Tools Used

- n8n Cloud
- Google Sheets
- Gmail

Workflow Process

1. Manual Trigger starts the workflow.
2. Google Sheets retrieves intern records.
3. IF node checks whether tasks are completed.
4. Eligible interns have Certificate Status updated to Ready.
5. Workflow activity is recorded in Workflow Logs.
6. Gmail sends admin notifications.
7. Interns with incomplete tasks receive deadline reminders.
8. Missing email addresses trigger an admin alert.
9. Missing email cases are recorded in Workflow Logs.

Google Sheets Structure

Intern Records

- Intern_ID
- Name
- Email
- Tasks_Status
- Certificate_Status
- Reminder_Status

Workflow Logs

- Timestamp
- Intern_ID
- Name
- Action
- Status
- Details

Error Handling

The workflow checks for missing email addresses. If an email is missing, an admin notification is sent and the issue is recorded in Workflow Logs.

Testing

The workflow was tested using fictional intern records, including completed tasks, incomplete tasks, admin notifications, and missing email addresses.

Credentials

Google Sheets and Gmail credentials are connected through n8n. Passwords and credentials are not included in this project.

Deliverables

- n8n workflow JSON export
- Google Sheets demo
- Workflow screenshots
- README documentation