# ClientFlow

AI-powered customer management automation built with n8n.
## How It Works

1. **Lead Submission:** Receives customer details through an n8n webhook.
2. **Validation:** Checks required fields and validates the email address.
3. **AI Analysis:** Uses Groq AI to classify leads as HOT, WARM, or COLD.
4. **Duplicate Detection:** Checks Google Sheets for an existing email address.
5. **Lead Routing:** Sends each lead through the appropriate workflow branch.
6. **Email Automation:** Notifies the business about HOT leads and sends personalized emails to WARM leads.
7. **Follow-up:** Checks for customer replies and sends a follow-up when no reply is detected.
8. **Data Storage:** Saves lead information and AI analysis in Google Sheets.

## Tools & Technologies

- **n8n:** Workflow automation and orchestration.
- **Groq AI:** AI-powered lead classification.
- **Google Sheets:** Lead database and duplicate checking.
- **Gmail:** Email notifications, personalized outreach, and follow-ups.
- **JavaScript:** Data validation, processing, and transformation.
- **JSON:** Workflow configuration and data exchange.

## Project Status

Portfolio project — first version tested. Further validation is needed before production deployment.
## Workflow Screenshot

![ClientFlow Full Workflow](screenshots/Screenshot%202026-12-30%20175227.png)

## AI Lead Classification

![AI Lead Classification](screenshots/Screenshot%202026-12-30%20175343.png)

## Lead Routing and Follow-ups

![Lead Routing](screenshots/Screenshot%202026-12-30%20175510.png)

## Duplicate Lead Detection

![Duplicate Detection](screenshots/Screenshot%202026-12-30%20175619.png)

## Workflow Files

- [Download ClientFlow Workflow JSON](../../ClientFlow_GitHub_Safe%20(1).json)
- [Read Setup Guide](SETUP.md)
