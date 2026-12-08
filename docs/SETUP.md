# Setup Instructions

## Requirements

- An n8n instance (local or cloud)
- A Google account
- Google Sheets access
- Gmail access

## Installation

1. Download `customer-order-processing.json` from the `workflow` folder.
2. Open your n8n instance.
3. Select **Import from File**.
4. Choose the downloaded JSON file.
5. Open the imported workflow.

## Configure Credentials

### Google Sheets
1. Create a Google Sheets spreadsheet.
2. Create a worksheet named `Orders`.
3. Configure the Google Sheets node with your own credentials.
4. Select your spreadsheet and worksheet.

### Gmail
1. Configure your Gmail OAuth2 credentials in n8n.
2. Select your Gmail credential in the email node.
3. Verify the recipient email expression.

## Webhook Configuration

The workflow uses a POST webhook with the path:

`customer-order`

Use the webhook test URL while testing. Activate the workflow to use its production URL.

## Important

This repository contains a sanitized workflow export. You must configure your own credentials and spreadsheet settings before running it.
