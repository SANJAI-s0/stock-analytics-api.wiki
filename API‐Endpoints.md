# API Endpoints

Below are the REST API endpoints exposed by the Stock Analytics API.

---

## Company Information

**Endpoint:**  
GET `/company/{symbol}`

**Description:**  
Returns detailed company information such as name, sector, industry, and officers.

**Example:**  
`/company/AAPL`

---

## Real-Time Market Data

**Endpoint:**  
GET `/market/{symbol}`

**Description:**  
Fetches current market price, change, volume, and market state.

**Example:**  
`/market/TSLA`

---

## Historical Market Data

**Endpoint:**  
POST `/history`

**Request Body:**
```json
{
  "symbol": "AAPL",
  "startDate": "2023-01-01",
  "endDate": "2023-12-31",
  "interval": "1d"
}
