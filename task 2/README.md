# Crypto News Workflow

## Overview
This n8n workflow automates cryptocurrency market monitoring using the CoinMarketCap API. It collects live crypto market data, filters the top 5 cryptocurrencies, stores both summary and detailed information in Google Sheets, and generates alert notifications based on price changes. :contentReference[oaicite:0]{index=0}

---

# APIs Used

## 1. CoinMarketCap API
Used to fetch real-time cryptocurrency market data.

### Endpoints Used
- `/v1/cryptocurrency/listings/latest`
  - Retrieves the latest crypto listings and market statistics.
- `/v2/cryptocurrency/info`
  - Retrieves detailed information about a specific cryptocurrency.

### Why It Was Used
- Provides accurate and live cryptocurrency market data.
- Supports market ranking, pricing, market cap, and metadata retrieval.

---

## 2. Google Sheets API
Used to store processed cryptocurrency data.

### Why It Was Used
- Easy cloud-based data storage.
- Helps maintain structured records for summaries and detailed crypto information.
- Allows future reporting and analysis.

---

## 3. Gmail API
Used for sending alert and error notification emails.

### Why It Was Used
- Sends notifications for significant price changes.
- Alerts users when workflow storage operations fail.

---

# Workflow Flow

## 1. Trigger
The workflow starts through a Webhook trigger.

## 2. Fetch Latest Crypto Data
The workflow calls the CoinMarketCap Listings API to retrieve live cryptocurrency data.

## 3. Data Extraction & Filtering
- Extracts the `data` array.
- Limits results to the top 5 cryptocurrencies.
- Sorts cryptocurrencies by market rank.

## 4. Data Transformation
The workflow transforms raw API data into a clean structure containing:
- ID
- Name
- Symbol
- Slug
- Market Rank
- Price
- 1-hour Price Change
- 24-hour Price Change
- Market Capitalization

This transformation simplifies storage and analysis.

## 5. Store Summary Data
The transformed summary data is stored in Google Sheets (Sheet1).

## 6. Process Each Cryptocurrency
The workflow processes each cryptocurrency individually using batch processing.

## 7. Price Alert Check
The workflow checks whether the 24-hour percentage change is greater than the defined threshold.

### Alert Types
- Low Priority Alert
- High Priority Alert

Email nodes are currently disabled but fully configured.

## 8. Fetch Detailed Crypto Information
For each cryptocurrency, the workflow fetches:
- Description
- Category
- Logo
- Website
- Reddit
- Technical Documentation
- Source Code Links

## 9. Store Detailed Information
Detailed cryptocurrency data is stored in Google Sheets (Sheet2).

---

# Error Path Behavior

The workflow includes error handling during detailed data storage.

## Error Handling Process
- If the `Store Crypto Details` node fails,
- The workflow continues execution using `continueErrorOutput`,
- Then triggers the `Send Error Notification` Gmail node.

### Error Notification
An email is sent indicating:
> "Crypto Workflow Error - Google Sheets Storage Failed"

This ensures failures are detected without stopping the entire workflow.