# Frontend

The Stock Analytics API includes a **simple HTML frontend** that is served directly by the FastAPI backend.  
This frontend allows users to interact with all API endpoints through a web browser.

---

## Purpose

The frontend is designed to:
- Demonstrate frontend–backend integration
- Allow easy testing of API endpoints without external tools
- Provide a simple user interface for project demonstration and evaluation

This approach avoids frontend frameworks and focuses on backend functionality.

---

## Technology Stack

- HTML5
- CSS
- Vanilla JavaScript (Fetch API)

No external libraries or frameworks are used.

---

## Location

The frontend file is stored in the following path:

#static/index.html
```bash
It is served by FastAPI as the root page.

---

## Access URL
When the backend is running, the frontend can be accessed at: http://127.0.0.1:8000/
```

---

## How It Works

1. The browser loads `index.html` from the FastAPI server.
2. User enters a stock symbol (e.g., AAPL).
3. Button clicks trigger JavaScript `fetch()` requests.
4. Requests are sent to backend REST API endpoints.
5. JSON responses are displayed on the page.

---

## Supported Actions

The frontend provides buttons for:

- Get Company Information
- Get Real-Time Market Data
- Get Historical Market Data
- Get Analytical Insights

Each button maps directly to a backend API endpoint.

---

## API Communication

The frontend communicates with the backend using REST calls such as:

- `GET /company/{symbol}`
- `GET /market/{symbol}`
- `POST /history`
- `POST /analysis`

Because the frontend is served by the same server, no CORS configuration is required.

---

## Advantages of This Approach

- Simple and lightweight
- No build tools or dependencies
- Fully integrated with backend
- Ideal for academic projects and demonstrations

---

## Note

This frontend is intended for demonstration and testing purposes.  
In production systems, a dedicated frontend framework (React, Angular, etc.) would typically be used.
