# README — Crypto Market Monitoring Workflow

This n8n workflow automates cryptocurrency market monitoring using the CoinMarketCap API. The workflow collects live cryptocurrency market data, filters the top 5 cryptocurrencies, enriches them with additional metadata, stores processed data in Google Sheets, and generates alert notifications based on price changes.

---

# APIs Used

## 1. CoinMarketCap API

Used to fetch real-time cryptocurrency market information.

### Endpoints Used

#### `/v1/cryptocurrency/listings/latest`
Retrieves latest cryptocurrency market listings and statistics.

#### `/v2/cryptocurrency/info`
Retrieves detailed metadata about individual cryptocurrencies.

### Why It Was Used

- Provides accurate live crypto market data.
- Supports pricing, ranking, market capitalization, and metadata retrieval.
- Enables enrichment of cryptocurrency information.

---

## 2. Google Sheets API

Used for storing processed cryptocurrency data.

### Why It Was Used

- Simple cloud-based data persistence.
- Maintains historical records for summaries and detailed crypto information.
- Useful for reporting and future analysis.

---

## 3. Gmail API

Used to send alert and error notification emails.

### Why It Was Used

- Sends notifications for important market movements.
- Alerts users when workflow storage operations fail.

---

# Data Transformations Performed

The workflow performs several transformations on the raw API response.

---

## 1. Extracting the Data Array

The `data` array from the CoinMarketCap response is split into individual cryptocurrency items for independent processing.

### Why

This allows:
- filtering,
- sorting,
- looping,
- conditional checks,
- and enrichment per cryptocurrency.

---

## 2. Filtering Top 5 Cryptocurrencies

The workflow limits the dataset to only the top 5 cryptocurrencies.

### Why

- Reduces processing overhead.
- Focuses analysis on the most important assets.
- Improves workflow performance.

---

## 3. Sorting by Market Rank

Cryptocurrencies are sorted using the `cmc_rank` field.

### Why

- Organizes coins by market position.
- Improves readability and reporting consistency.

---

## 4. Flattening Nested JSON

Nested API fields such as:

```json
quote.USD.price
quote.USD.percent_change_24h


## Error Path Behavior

The workflow includes error handling for Google Sheets storage operations.

### Error handling logic
- The "Store Crypto Details" node uses the continueErrorOutput setting.
- If storing detailed crypto information fails, the workflow does not terminate; execution continues and an error notification is triggered.

### Error notification
- A Gmail alert is sent with the message:

```
Crypto Workflow Error - Google Sheets Storage Failed
```
