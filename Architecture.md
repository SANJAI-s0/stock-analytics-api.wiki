# Architecture

The Stock Analytics API follows a **modular layered architecture** to ensure maintainability, scalability, and separation of concerns.

**flowchart TB**

    User[User / Browser]

    Frontend[Static HTML Frontend<br/>static/index.html]

    FastAPI[FastAPI Application<br/>app/main.py]

    CompanyAPI[/Company API<br/>GET /company/{symbol}/]
    MarketAPI[/Market API<br/>GET /market/{symbol}/]
    HistoryAPI[/History API<br/>POST /history/]
    AnalysisAPI[/Analysis API<br/>POST /analysis/]

    Services[Service Layer<br/>yahoo_client.py<br/>analytics.py]

    Yahoo[Yahoo Finance API<br/>(yfinance)]

    Data[Pandas & NumPy<br/>Data Processing]

    User --> Frontend
    Frontend --> FastAPI

    FastAPI --> CompanyAPI
    FastAPI --> MarketAPI
    FastAPI --> HistoryAPI
    FastAPI --> AnalysisAPI

    CompanyAPI --> Services
    MarketAPI --> Services
    HistoryAPI --> Services
    AnalysisAPI --> Services

    Services --> Yahoo
    Yahoo --> Data
    Data --> Services

---

## Application Layers

### API Layer
Handles HTTP requests and responses.
- Located in `app/api/`
- Defines routes for company, market, history, and analysis endpoints

### Service Layer
Contains business logic and external API integration.
- Located in `app/services/`
- Communicates with Yahoo Finance and performs analytics

### Models Layer
Defines request and response schemas.
- Located in `app/models/`
- Uses Pydantic for validation

### Utilities
Reusable helper functions.
- Located in `app/utils/`
- Includes input and date validation

### Frontend Layer
Static HTML frontend served by FastAPI.
- Located in `static/index.html`
- Communicates with backend using REST APIs

---

## Benefits of This Architecture
- Clear separation of responsibilities
- Easier testing and debugging
- Scalable and maintainable codebase
