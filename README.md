# Automation & QA Developer — Tasks Summary

This repository contains automated workflows for monitoring and alerting. The following summarizes each task folder and the workflows they contain.

---

## Bonus Task
- Title: Website Tracker / Uptime Monitor
- Description: n8n workflow that checks a website (`https://demo.realworld.show/`) every 5 minutes, logs success/failure status, and appends results to a Google Sheet. On error, it sends an email alert via Gmail and logs error details to a separate sheet.
- Key nodes: schedule trigger (Every 5 Minutes), HTTP request (Check Website Status), Set nodes to prepare success/error records, Google Sheets (appendOrUpdate), Gmail (error alerts), and a small Code node to log sheet errors.
- Notes: Google Sheets and Gmail credentials are used in the workflow. The workflow is configured to continue on Google Sheets errors and send notifications when storage fails.

---

## task 1
- Status: No task files or README found in the `task 1` folder at the time of scan.
- Next steps: If there are intended files or instructions for `task 1`, please add them to the `task 1` folder or send them here and I will update this summary.

---

## task 2
- Title: Crypto Market Monitoring Workflow
- Description: An n8n workflow that fetches live cryptocurrency data from CoinMarketCap, extracts and processes the top 5 cryptocurrencies, stores summary and detailed data in Google Sheets, and sends alert emails (via Gmail) for important price changes or storage errors.
- APIs used: CoinMarketCap Pro (`/v1/cryptocurrency/listings/latest` and `/v2/cryptocurrency/info`), Google Sheets API, Gmail API.
- Key transformations and behavior:
  - Split the `data` array into individual crypto items and limit to the top 5.
  - Sort by `cmc_rank` and prepare summary fields (id, name, symbol, price, percent changes, market cap).
  - Append summary rows to a Google Sheet and append detailed metadata (website, reddit, docs, source code) to a detail sheet.
  - Loop over each crypto to fetch additional metadata and store per-item details; the detail storage node uses `onError: continueErrorOutput` so the workflow continues even if one record fails.
  - Conditional `Check Price Change` node triggers low/high alert flows which set alert type and send emails (disabled in saved config but present in design).
- Notes & safety:
  - The workflow references API credentials (CoinMarketCap API key, Google and Gmail OAuth tokens). Do not commit secret keys publicly; rotate them if they were exposed.
  - The Google Sheet IDs and Gmail recipients are stored in the workflow configuration.

---

## How to use / Next steps
- To run or test these workflows, import the corresponding JSON into your n8n instance and ensure credentials (CoinMarketCap API key, Google Sheets, Gmail OAuth) are configured.
- If you want, I can:
  - Add a README inside `task 1` if you provide the task details.
  - Remove or redact any secrets from committed JSON files and replace them with placeholder references.

---

Generated: May 26, 2026
