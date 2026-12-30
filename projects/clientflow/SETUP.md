# ClientFlow — Setup Guide

This guide explains how to import and configure the ClientFlow workflow in your own n8n instance.

## 1. Requirements

Before starting, you need:

- An n8n instance (local or cloud).
- A Groq API key.
- A Google account with access to Google Sheets.
- A Gmail account.

## 2. Import the Workflow

1. Download `ClientFlow_GitHub_Safe.json` from this repository.
2. Open your n8n instance.
3. Create a new workflow or open the workflow menu.
4. Select **Import from File**.
5. Choose the downloaded JSON file.

## 3. Configure Credentials

Connect your own accounts to the relevant nodes:

- **Groq:** Add your Groq API credentials to the chat model node.
- **Google Sheets:** Connect your Google account to the Google Sheets nodes.
- **Gmail:** Connect your Gmail account to the Gmail nodes.

Do not use someone else's credentials or API keys.

## 4. Configure Google Sheets

1. Create your own Google spreadsheet.
2. Set up the sheet with the columns required by the workflow.
3. Open each Google Sheets node.
4. Select your spreadsheet and the appropriate worksheet.
5. Replace any placeholder spreadsheet references with your own.

## 5. Configure Email

Open the Gmail notification node and replace the placeholder recipient email with your own business email address.

Check the personalized email and follow-up nodes to ensure they use your connected Gmail account.

## 6. Configure the Webhook

1. Open the Webhook node.
2. Check its HTTP method and path.
3. Use the Test URL while testing the workflow.
4. Activate the workflow when you are ready to use its Production URL.

## 7. Test the Workflow

Send a sample lead containing:

- Name
- Email
- Business
- Service
- Message
- Budget

Test different scenarios, including invalid email addresses, duplicate leads, and HOT, WARM, and COLD classifications.

Verify that the Google Sheets records, email notifications, and follow-up behavior work as expected.

## Important

This workflow is a portfolio project and template. You must configure your own credentials, spreadsheet, email address, and webhook before using it.

The workflow should be tested thoroughly before production use.
