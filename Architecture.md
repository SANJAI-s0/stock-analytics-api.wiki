# Architecture

The Stock Analytics API follows a **modular layered architecture** to ensure maintainability, scalability, and separation of concerns.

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

## Benefits of This Architecture
- Clear separation of responsibilities
- Easier testing and debugging
- Scalable and maintainable codebase
