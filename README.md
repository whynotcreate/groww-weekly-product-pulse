# Groww Weekly Product Pulse

An AI-powered n8n workflow that analyses customer reviews of the Groww app and generates a structured weekly Product Pulse, identifies recurring customer confusion around fees, and creates a customer-facing fee explanation.

## Project Overview

This project transforms raw customer reviews into actionable product insights and ready-to-use customer communication.

The workflow:
1. Retrieves Groww customer reviews from an n8n Data Table.
2. Selects the latest seven calendar days of reviews available in the dataset.
3. Analyses reviews using an AI model to identify themes, customer quotes, and recurring fee-related confusion.
4. Generates a weekly Product Pulse with key observations and recommended product actions.
5. Retrieves official Groww pricing and fee information.
6. Generates a customer-facing fee explanation with official source links.
7. Validates the generated outputs against formatting and content requirements.
8. Presents the results for human approval.
9. On approval, adds an entry to Google Docs and creates a Gmail draft. The email is not sent automatically.

## Demo

**Public n8n Form:** https://sv-sv.app.n8n.cloud/form/groww-product-pulse-demo

The form allows users to trigger the analysis and review the generated outputs before approving or rejecting them.

## Workflow Architecture

Google Play Store Reviews CSV  
→ n8n Data Table  
→ Latest 7-Day Review Selection  
→ Batch Processing  
→ AI Review Analysis  
→ Theme Aggregation  
→ Official Groww Fee Information Retrieval  
→ AI Output Generation  
→ Validation  
→ Human Approval  
→ Google Docs Update + Gmail Draft

## Dataset

The project uses a static dataset of publicly available Groww app reviews covering approximately 8–12 weeks.

The workflow selects the latest seven calendar days available in the dataset, rather than relying on the date on which the workflow is executed.

See `groww_reviews.csv`.

## Key Outputs

- Up to five review themes, with the top three highlighted
- Three real customer quotes
- Identification of recurring fee-related confusion, where present
- Weekly Product Pulse (maximum 250 words)
- Three recommended product actions
- Customer fee explanation (maximum six bullets)
- Two official source links
- Human approval before Google Docs and Gmail actions

## Tools and Technologies

- n8n — Workflow automation
- Google Gemini — AI review analysis and output generation
- Google Sheets / n8n Data Tables — Review data storage
- Google Docs — Product Pulse documentation
- Gmail — Draft customer communication

## Repository Contents

- `workflow.json` — Exported n8n workflow
- `groww_reviews.csv` — Review dataset
- `source_urls.md` — Official Groww source URLs
- `sample_product_pulse.md` — Example generated output
- `screenshots/` — Workflow and demo screenshots

## Setup Notes

To run this workflow independently, users need to import the workflow into n8n, configure their own credentials and Google integrations, create the required Data Table, and update the document and email destination settings.

Credentials and private configuration values are not included in this repository.

## Human Approval and Safety

The workflow includes a human approval step before any Google Docs update or Gmail draft creation.

Rejecting the analysis stops the workflow without creating either output. Approving it creates a Google Docs entry and a Gmail draft; it does not send the email.

---

**Project:** Groww Weekly Product Pulse  
**Platform:** n8n  
**Purpose:** Customer review intelligence and product decision support
