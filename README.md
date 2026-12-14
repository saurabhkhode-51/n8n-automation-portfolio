# n8n Automation Portfolio

Hi, I am **Saurabh Khode**, founder of **INDUVYAKAT** (Data - AI - Robots). I am learning Data Analytics with GenAI and building practical n8n automations for small businesses.

## Projects

### 1. Daily Sales Email
Every morning at 9:00 AM, n8n reads sales orders from Google Sheets, calculates total revenue, total orders and the top region in a Code node, and sends a clean HTML report email automatically.

- Tools: n8n Schedule Trigger, Google Sheets, JavaScript Code node, Gmail
- Result on sample data: total revenue 260000, 8 orders, top region North

### 2. Lead Form System
A customer fills a simple form (name, phone, work needed). The lead is saved to Google Sheets and an instant email alert is sent, so no enquiry is missed.

- Tools: n8n Form Trigger, Google Sheets Append Row, Gmail
- Verified: one test lead created exactly one sheet row and one alert email

### 3. Region Report
Sales orders are grouped by region in a JavaScript Code node to calculate region-wise totals, with yesterday's date added for daily reporting.

- Tools: n8n, Google Sheets, JavaScript
- Result: North 80000, East 80000, South 50000, West 50000 (total 260000)
- Same logic as Excel SUMIF and SQL GROUP BY

## Skills shown

- n8n triggers: Schedule, Form, Webhook concepts
- Google Sheets and Gmail automation with OAuth credentials
- JavaScript in Code nodes: map, grouping, totals, date logic
- Error handling, retries and publishing workflows
- Business-first thinking: reports and leads for small businesses

## About INDUVYAKAT

INDUVYAKAT - Technology for Everyone. Data, AI and Robots, explained simply for India.
