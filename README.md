# LoanPilot

A lending and repayment REST API built with **Python, FastAPI, and PostgreSQL**.

LoanPilot simulates the backend of a digital lending platform, managing loan applications, eligibility assessments, approvals, repayment schedules, payments, and overdue installments.

[LoanPilot API Documentation](loanpilot.png)

## Features

- User registration and JWT authentication.
- Role-based access control.
- Loan product management.
- Loan application and eligibility assessment.
- Application approval and rejection.
- Automatic repayment schedule generation.
- Full and partial loan repayments.
- Idempotent payment processing to prevent duplicate payments.
- Overdue installment processing.
- Administrative reports and audit logging.

## Tech Stack

- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Alembic
- Pydantic
- JWT
- Argon2
- Pytest
- Docker

## Running Locally

Clone the repository:

```bash
git clone https://github.com/ajide08/loan_pilot.git
cd loan_pilot
```

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your `.env` file with the required database and authentication settings.

Run migrations:

```bash
alembic upgrade head
```

Seed demo data:

```bash
python seed.py
```

Start the API:

```bash
uvicorn app.main:app --reload
```

API documentation: `http://127.0.0.1:8000/docs`

## Testing

Run the test suite:

```bash
pytest -v
```


## Live Demo

- API: https://loanpilot-api.onrender.com
- Documentation: https://loanpilot-api.onrender.com/docs

## Author

**PT Ajide**

[GitHub](https://github.com/ajide08)

---

LoanPilot is an educational portfolio project and is not intended for processing real financial transactions.