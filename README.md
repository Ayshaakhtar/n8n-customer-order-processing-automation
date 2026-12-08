# Customer Order Processing Automation

An end-to-end workflow built with **n8n** to automate customer order processing, stock availability checks, order validation, Google Sheets recordkeeping, and Gmail notifications.

## Project Overview

This automation receives customer orders through a webhook, validates order details, calculates the total price, checks stock availability, and processes the order accordingly.

## Features

- Webhook-based order submission
- Automatic order total calculation
- Customer information and order validation
- Stock availability checking
- Automatic order approval or rejection
- Google Sheets order database integration
- Gmail order confirmation notifications
- Invalid order handling with HTTP 400 responses

## Technologies Used

- n8n
- Google Sheets
- Gmail
- Webhooks
- JSON
- JavaScript expressions

## Workflow

1. Receive customer order through webhook.
2. Format order data and generate an order ID.
3. Calculate the total order amount.
4. Validate customer and order information.
5. Check stock availability.
6. Approve or reject the order.
7. Save the order details in Google Sheets.
8. Send an email notification to the customer.

## Test Scenarios

| Scenario | Expected Result |
|---|---|
| Valid order, quantity within stock limit | Approved |
| Valid order, quantity above stock limit | Rejected |
| Invalid quantity or missing information | HTTP 400 error |

## Repository Structure

```text
├── workflow/
│   └── Day_12_Customer_Order_Processing_Automation.json
├── docs/
├── examples/
├── screenshots/
└── README.md
```

## Setup

Import the workflow JSON into your n8n instance. Configure your own Google Sheets and Gmail credentials, update the required spreadsheet settings, and activate the workflow.

See the `docs` folder for setup and testing instructions.

## Learning Outcomes

- Building webhook-driven automations
- Data transformation and validation
- Conditional logic and branching
- Integrating third-party services
- Error handling
- Automating business processes

## Workflow Screenshots

### Complete Workflow
![Workflow Overview](screenshots/workflow-overview.png)

### Approved Order Execution
![Approved Order](screenshots/order-approved.png)

### Rejected Order Execution
![Rejected Order](screenshots/order-rejected.png)

**Project:** Day 12 of my Automation Engineering learning journey.
