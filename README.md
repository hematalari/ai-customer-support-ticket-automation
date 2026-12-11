# AI-Powered Customer Support & Ticket Routing Automation

An end-to-end AI-powered customer support automation system built using **n8n, JavaScript, OpenRouter, Slack, Gmail SMTP and REST APIs**.

The system automates customer support ticket intake, AI-based classification, department routing, SLA monitoring, critical escalations and ticket resolution.

## Project Overview

Customer support teams often spend considerable time manually reviewing, categorizing, prioritizing and assigning incoming support requests.

This project addresses these challenges through three interconnected n8n workflows that automate the customer support ticket lifecycle.

### Key Features

- Automated ticket intake through REST API webhooks.
- Input validation and data normalization.
- Duplicate ticket detection.
- AI-powered ticket classification and prioritization.
- Sentiment and urgency analysis.
- Intelligent department-based routing.
- Automated customer acknowledgement emails.
- Scheduled SLA monitoring.
- Automated follow-up reminders.
- Critical ticket escalation.
- Ticket resolution and closure management.
- Individual and batch API request processing.
- Invalid and unknown ticket detection.

## System Architecture

The solution consists of three independent workflows.

### Workflow 1: AI Customer Support & Ticket Routing

**Purpose:** Automatically receive, validate, analyze and route customer support tickets.

Architecture:

```text
Webhook
   |
Split Out
   |
Validate Ticket Data
   |
IF - Valid / Invalid
   |
Normalize Customer Data
   |
Duplicate Ticket Check
   |
Insert New Ticket
   |
Merge
   |
AI Ticket Analysis
   |
Update Ticket with AI Analysis
   |
Switch - Department Routing
   |
   +--> Technical Support
   +--> Billing Support
   +--> Account Support
   +--> Refunds Support
   +--> General Support
   |
Slack Notifications
   |
Customer Acknowledgement Email
```

**AI Analysis Capabilities**

The AI model analyzes ticket information and generates structured output containing:

| Field | Description |
|---|---|
| Ticket Category | Identifies the type of support request |
| Priority | CRITICAL, HIGH, MEDIUM or LOW |
| Sentiment | POSITIVE, NEUTRAL, NEGATIVE or ANGRY |
| Urgency | IMMEDIATE, HIGH, NORMAL or LOW |
| Department | Identifies the responsible support team |
| Suggested Resolution | Recommends a possible solution |
| Analysis Summary | Summarizes the customer issue |

OpenRouter is integrated through n8n's Basic LLM Chain and Structured Output Parser.

### Workflow 2: Ticket Follow-up & SLA Monitoring

**Purpose:** Monitor unresolved tickets, identify SLA breaches and escalate critical issues.

Architecture:

```text
Schedule Trigger (Every 15 Minutes)
   |
Get Open Tickets
   |
Calculate Ticket Age
   |
Check SLA Breach
   |
   +--> Department-Based Slack Reminders
   |       |
   |   Update Reminder Tracking
   |
   +--> Check Critical Priority
           |
       Critical Escalation Alert
           |
       Update Escalation Tracking
```

**Configured SLA Thresholds**

| Priority | SLA |
|---|---:|
| CRITICAL | 1 Hour |
| HIGH | 4 Hours |
| MEDIUM | 24 Hours |
| LOW | 72 Hours |

Additional functionality:

- Automatically retrieves OPEN tickets.
- Calculates ticket age using JavaScript.
- Sends reminders after SLA breaches.
- Suppresses repeated reminders for four hours.
- Maintains reminder counts and timestamps.
- Sends additional management alerts for critical tickets.
- Tracks escalation status and timestamps.
- Excludes resolved and closed tickets from monitoring.

### Workflow 3: Ticket Resolution Management

**Purpose:** Process ticket resolution requests, validate incoming data and update existing tickets.

Architecture:

```text
Receive Ticket Resolution
   |
Normalize Resolution Requests
   |
Respond to Webhook (HTTP 202)
   |
Validate Resolution Request
   |
   +--> Invalid Request
   |       |
   |   Slack Notification
   |
   +--> Valid Request
           |
       Check Ticket Existence
           |
           +--> Existing Ticket
           |       |
           |   Update Ticket Resolution
           |
           +--> Unknown Ticket
                   |
               Slack Notification
```

**Key Capabilities**

- Supports individual resolution requests.
- Supports batch resolution requests.
- Validates ticket ID, resolution status, notes and agent details.
- Accepts RESOLVED and CLOSED statuses.
- Checks whether a ticket exists before updating.
- Updates ticket status and resolution information.
- Records resolution timestamps.
- Sends Slack alerts for invalid and unknown ticket requests.
- Returns structured JSON acknowledgement with HTTP 202 Accepted.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Docker | Local self-hosted environment |
| JavaScript | Validation, normalization and data processing |
| OpenRouter | AI model integration |
| Structured Output Parser | Structured AI responses |
| n8n Data Tables | Ticket storage and management |
| Slack API | Support notifications and escalations |
| Gmail SMTP | Automated customer emails |
| REST APIs | Webhook-based communication |
| PowerShell | API testing |

## Database Design

The project uses an n8n Data Table named:

`customer_support_tickets`

Important fields include:

- ticket_id
- customer_email
- normalized_phone
- customer_name
- subject
- category
- priority
- department
- ticket_status
- created_at
- ticket_category
- sentiment
- urgency
- suggested_resolution
- analysis_summary
- reminder_status
- last_reminder_at
- reminder_count
- escalation_status
- last_escalated_at
- resolution_notes
- resolved_by
- resolved_at

The table stores ticket information, AI analysis results, reminder tracking and resolution details.

## Testing & Validation

All three workflows were executed and their major processing paths were tested.

| Test Scenario | Result |
|---|---|
| Valid ticket submission | PASS |
| Invalid ticket validation | PASS |
| Duplicate ticket detection | PASS |
| AI ticket classification | PASS |
| Department-based routing | PASS |
| Customer acknowledgement email | PASS |
| SLA breach detection | PASS |
| Four-hour reminder suppression | PASS |
| Critical ticket escalation | PASS |
| Resolved/closed ticket exclusion | PASS |
| Individual resolution request | PASS |
| Batch resolution processing | PASS |
| Unknown ticket detection | PASS |
| Invalid resolution request | PASS |
| Database resolution update | PASS |
| HTTP 202 webhook acknowledgement | PASS |

Testing was performed using sample customer support data and simulated HTTP requests.

## Project Structure

Recommended repository organization:

```text
ai-customer-support-ticket-automation/
│
├── workflows/
│   ├── workflow-01-ticket-routing.json
│   ├── workflow-02-sla-monitoring.json
│   └── workflow-03-ticket-resolution.json
│
├── test-data/
│   └── sample-support-tickets.json
│
├── screenshots/
│   ├── workflow-01/
│   ├── workflow-02/
│   └── workflow-03/
│
├── docs/
│   └── project-case-study.md
│
├── README.md
└── .gitignore
```

## Setup & Installation

### Prerequisites

- Docker Desktop
- n8n
- OpenRouter API key
- Slack workspace and application
- Gmail account with SMTP App Password

### 1. Start n8n

Run your local n8n Docker environment.

Access the n8n interface:

```text
http://localhost:5678
```

### 2. Import Workflows

Import the three workflow JSON files from the `workflows/` directory.

### 3. Configure Credentials

Reconnect the required credentials:

- OpenRouter API credentials.
- Slack OAuth2 credentials.
- Gmail SMTP credentials.

**Important:** Credentials are not included in the exported workflow files.

### 4. Configure Data Table

Create the `customer_support_tickets` Data Table and configure the columns documented above.

### 5. Activate and Test

Configure the webhook endpoints and test the workflows using the supplied sample data.

For local webhook testing, use the webhook URLs generated by your n8n instance.

## Skills Demonstrated

This project demonstrates practical experience in:

- AI workflow engineering.
- n8n workflow development.
- JavaScript programming.
- REST API integration.
- Webhook development.
- JSON data processing.
- Conditional logic and routing.
- Database operations.
- AI prompt engineering.
- Structured AI output handling.
- Slack and SMTP integrations.
- Scheduled automation.
- SLA monitoring.
- Error and exception handling.
- Batch processing.
- End-to-end workflow testing.

## Future Improvements

Potential enhancements include:

- Customer self-service support portal.
- Knowledge-base and FAQ integration.
- AI-powered semantic ticket search.
- Automated resolution suggestions using historical tickets.
- Retry mechanisms and centralized error logging.
- Independent critical escalation scheduling.
- Production database integration.
- Authentication and access control for public-facing APIs.
- Monitoring dashboards and analytics.

## Conclusion

This project demonstrates how AI and workflow automation can transform a manual customer support process into a structured, intelligent and automated system.

By combining AI-based ticket analysis, JavaScript, REST APIs, database operations, Slack and email integrations, the solution covers the major stages of the customer support lifecycle.

#### Workflow Screenshots

![Ai Ticket Resolution](<Execution Evidence/Screenshot 2026-12-11 200052.png>)

![Department Routing](<Execution Evidence/Screenshot 2026-12-11 200128.png>)

![Ticket Routing Workflow](<Execution Evidence/Screenshot 2026-12-11 200203.png>)

#### Workflow Screenshots

![Workflow Execution](<Execution Evidence/Screenshot 2026-12-11 200236.png>)

![Workflow Execution](<Execution Evidence/Screenshot 2026-12-11 200300.png>)

![Workflow Execution](<Execution Evidence/Screenshot 2026-12-11 200330.png>)




**Project Status: Completed and Tested**

---

**Developed as an AI Automation Engineering Portfolio Project.**