# n8n Workflow: Cold Email MX, Security Gateway & DMARC Lead Filter

Ready-to-import **n8n workflow template** for cold email agencies, SDR teams, and **Instantly / Smartlead / Clay** users. Automatically splits your prospect list by email provider (Google Workspace vs. Microsoft 365) and filters out domains protected by strict enterprise spam gateways (**Mimecast**, **Proofpoint**, **Barracuda**, **Cisco**) before you burn your sender reputation.

Powered by the **Cold Email MX, Security Gateway, DMARC/SPF & SSL Auditor** Actor on Apify Store:
https://apify.com/lupik/cold-email-mx-dmarc-auditor

## What this workflow automates
- **ESP Matching (Google to Google / M365 to M365):** Identifies `emailProvider` for every domain or email address (including SPF fallback detection behind gateways).
- **Spam Firewall Filtering:** Flags enterprise Secure Email Gateways (`securityGateway`) and assigns a `coldEmailDifficulty` label so you can route hard domains separately.
- **DMARC, SPF & SSL Audit:** Extracts `dmarcPolicy`, `hasSpf`, `securityGrade` (A-F), and `sslDaysRemaining` — ideal for cybersecurity/IT outreach hooks.
- **Ready for Instantly & Smartlead:** The final `IF` node splits clean leads from blocked/invalid domains so you can push them directly to your campaign tool or Google Sheets.

## Quick Setup (2 Minutes)
1. Download `n8n-cold-email-mx-auditor-workflow.json` from this repository.
2. In n8n, go to **Workflows -> Import from File** and select the downloaded JSON.
3. Open the **Audit MX, SEG & DMARC via Apify** node and replace `YOUR_APIFY_API_TOKEN` with your Apify API token.
4. Click **Test workflow** to audit the sample domains (`stripe.com`, `microsoft.com`, `hello@apify.com`).

## Pricing
Pay-per-event on Apify: **$0.003 per audited domain** ($3.00 per 1,000 domains). Pure DNS + TLS checks with zero browser overhead.
