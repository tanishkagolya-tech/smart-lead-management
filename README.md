# Smart Lead Management System

A customer enquiry website connected to an n8n workflow. It captures project details, qualifies leads by budget, saves enquiries to a data table, and sends a Gmail notification for qualified leads.

[Open the enquiry website](https://tanishkagolya-tech.github.io/smart-lead-management/)

## How it works

1. A customer submits their name, email, required service, and project budget.
2. An n8n webhook receives the form submission.
3. The Edit Fields node maps the inputs and converts the budget to a number.
4. The IF node checks whether the budget is at least ₹30,000.
5. Qualified leads are saved and trigger an email notification. Other enquiries are saved without sending an email.

## Workflow

```text
Enquiry form → Webhook → Edit Fields → IF budget ≥ ₹30,000
                                        ├─ Yes → Save lead → Gmail
                                        └─ No  → Insert row
```

## Tech stack

- HTML and CSS for the enquiry form
- GitHub Pages for website hosting
- n8n for webhook handling, data transformation, and conditional routing
- n8n Data Tables for lead storage
- Gmail for qualified-lead notifications

## Run your own copy

1. Import `workflows/smart-lead-management.json` into n8n.
2. Create a Data Table with `name`, `email`, and `service` text columns and a numeric `budget` column. Select it in both table nodes.
3. Connect your Gmail credentials and replace the placeholder notification email.
4. Publish or activate the workflow. Copy its production webhook URL into the form’s `action` attribute in `index.html`.
5. Submit dummy enquiries with budgets below and at or above ₹30,000. Check the saved rows and confirm that only the qualified enquiry triggers an email.

The exported workflow is a template. It does not include personal credentials or live Data Table IDs. The hosted form requires an active backend to process submissions.

## What I learned

I connected a static website to an event-driven workflow, mapped form data into typed fields, and used conditional routing to automate lead qualification and notifications.

## Future improvements

- Add server-side validation and spam protection.
- Track follow-up status and lead conversion.
- Build a dashboard for service demand and budget distribution.
