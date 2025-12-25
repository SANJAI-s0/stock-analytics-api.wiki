# Setup & Installation

## Prerequisites
- Python 3.12
- Git

## Clone Repository
```bash
git clone https://github.com/SANJAI-s0/stock-analytics-api.git
cd stock-analytics-api
```

##Create Virtual Environment
```bash
python -m venv .venv
```

**Activate:**

1. Windows
```bash
.venv\Scripts\activate
```

2. Mac/Linux
```bash
source .venv/bin/activate
```

##Install Dependencies
```bash
pip install -r requirements.txt
```

##Run the Application
```bash
uvicorn app.main:app --reload
```

###Access Points

- Frontend: http://127.0.0.1:8000/
- Swagger Docs: http://127.0.0.1:8000/docs
