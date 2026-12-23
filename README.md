# Car Maintenance Center: Automated Booking Service (n8n)

This is an automated booking service for a car maintenance center. Customers book a service through a simple online form, and every booking is saved to Google Sheets automatically.

Its main feature is urgent-case alerts. When a customer reports that their case is urgent, for example an engine problem or an accident, the center immediately gets a Gmail alert, so it can respond quickly to the cases that matter most. The customer chooses how urgent their case is, and the workflow decides who gets alerted.

The booking form is designed to work on mobile phones as well as computers, so booking a service is quick and easy for anyone.

I built it with n8n, Google Cloud, Google Sheets and the Google APIs, with help from Claude Code while I was learning. It currently runs on a self-hosted copy of n8n on my laptop, and I tested it with sample bookings. Putting it online so customers can reach it from their phones is the next step.

## How it works

```
Booking form  ->  Google Sheets  ->  IF (urgent?)  ->  Gmail alert
```

1. **Form (n8n Form Trigger).** The customer enters their name, phone number, service type (oil change, brakes, engine problem, AC repair or general check), preferred date, how urgent it is, and any notes.
2. **Google Sheets.** Each booking is added as a new row in a sheet called "Car Service Bookings", with the time it was submitted.
3. **IF node.** Checks the urgency answer. Anything other than "No" counts as urgent.
4. **Gmail.** For urgent bookings only, it sends an email with the customer's details so someone can call them back quickly.

Non-urgent bookings are saved to the sheet and nothing else happens.

## Tools

- n8n 2.x (Community edition, self-hosted on Windows with Node.js 24)
- Google Sheets API, Google Drive API and Gmail API
- Google Cloud Console for the OAuth 2.0 client
- Claude Code, which I used as a guide while learning and debugging

## What I would add next

- A Car Model field on the form
- A confirmation email to the customer
- A weekly summary of bookings by service type
- Hosting it online so the form can be reached from outside my laptop

## Screenshots

The workflow in n8n:

![Workflow](screenshots/workflow.png)

The booking form customers fill in:

![Booking form](screenshots/form.png)