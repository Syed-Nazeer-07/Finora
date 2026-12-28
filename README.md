<div align="center">
  <img src="static/branding/finora-mark.svg" width="72" alt="Finora logo" />

  <h1>Finora</h1>
  <p><strong>See how everyday spending affects your budget and savings goals.</strong></p>
  <p>Track spending, budgets, savings goals and investment records in one account-scoped dashboard.</p>
  <p><a href="https://finora-nine-puce.vercel.app">Live application</a> &nbsp;·&nbsp; <a href="#local-setup">Local setup</a> &nbsp;·&nbsp; <a href="#architecture">Architecture</a> &nbsp;·&nbsp; <a href="#testing">Testing</a></p>
  <p><sub>Python · Flask · PostgreSQL · SQLAlchemy · JavaScript</sub></p>
</div>

---

## From CS50x to a full-stack application

Finora helps users record everyday financial activity, plan budgets and follow progress toward savings targets. The project began as a **Harvard CS50x final project** and grew into a full-stack application with authentication, relational data modeling, interactive reporting and cloud deployment.

| Record | Plan | Understand |
| --- | --- | --- |
| Log income, expenses and investment records | Create category budgets and savings targets | Review balances, spending patterns and cash flow |

### Try a sample budget

Use fictional amounts in a test account. Set a monthly food budget of 3,000, record two expenses of 450 and 300, then check that the total is 750. Edit the second expense to 200 and check that spending falls to 650. This tests the connection between the transaction list, budget and dashboard.

## Features

| Area | Functionality |
| --- | --- |
| Dashboard | Income, expenses, balances, budget usage and goal progress |
| Transactions | Create, edit, delete, search and categorize activity |
| Budgets | Compare category spending against user-defined limits |
| Savings | Record contributions and track targets |
| Investments | Maintain investment records and their contribution to the financial overview |
| Reporting | Interactive charts, spending patterns, cash flow and data export |
| Account | Profile settings, authenticated records, email verification and optional Google sign-in |

> Finora is a tracking and planning tool. It does not connect directly to bank accounts, move money or execute trades. Financial insights are informational.

## Engineering highlights

- **Full-stack Flask:** server-rendered Jinja pages with vanilla JavaScript interactions, rather than a separate React application.
- **Relational persistence:** SQLAlchemy models with SQLite for local development and PostgreSQL for durable hosted records.
- **Account isolation:** authenticated financial operations, backend input validation and session-based access.

## Architecture

Finora uses a server-rendered Flask application with JavaScript-enhanced pages. Financial operations are processed through Flask API routes, persisted using SQLAlchemy, and associated with the authenticated account.

```text
                       FINORA
                          │
                  Browser interface
             HTML · CSS · JavaScript
                          │
                 Flask application
             Pages · JSON APIs · Auth
                          │
                 SQLAlchemy ORM
                          │
           ┌──────────────┴─────────────┐
           │                            │
      PostgreSQL                     SQLite
      (hosting)                   (local dev)
```

### Technology

| Area | Stack |
| --- | --- |
| **Application** | Python, Flask, Jinja2 |
| **Interface** | HTML, CSS, vanilla JavaScript, Tailwind CSS, Chart.js, Lucide |
| **Persistence** | SQLAlchemy, Flask-SQLAlchemy, PostgreSQL, SQLite |
| **Authentication** | Flask sessions, password hashing, Google OAuth with Authlib |
| **Email** | Resend or SMTP for verification and password recovery |
| **Deployment** | Vercel with external PostgreSQL (Neon) |
| **Development** | pytest, Node.js built-in test runner, Flask-Migrate / Alembic |

### Repository layout

```text
Finora/
├── app.py                 Flask app, models, routes, and APIs
├── requirements.txt       Python dependencies
├── .env.example           Environment template
├── templates/             Authentication and application pages
├── static/
│   ├── css/               Styles
│   ├── js/                Frontend interactions and charts
│   └── branding/          Visual identity
└── tests/                 Backend and frontend tests
```

## Local setup

**Requirements:** Python 3.12 (recommended), Git, and pip.

**1. Clone the repository**

```bash
git clone https://github.com/Syed-Nazeer-07/Finora.git
cd Finora
```

**2. Create a virtual environment**

<details>
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

</details>

<details>
<summary><strong>macOS / Linux</strong></summary>

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

</details>

**3. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

**4. Configure your environment**

Copy the included `.env.example` to `.env` and replace the placeholder `SECRET_KEY`. The sample configuration uses SQLite for local development.

Email verification and password recovery require a configured email provider; Google sign-in requires OAuth credentials. See the comments in [`.env.example`](.env.example) for the supported variables.

**5. Start the server**

```bash
flask --app app run --debug
```

Open [localhost:5000/login](http://127.0.0.1:5000/login).

## Deployment

Finora is designed to run on **Vercel** with a durable external **PostgreSQL** database. For a separate deployment, configure `DATABASE_URL`, `SECRET_KEY`, and production settings in the hosting environment. Email and Google OAuth features need their own provider configuration.

<details>
<summary><strong>Deployment configuration details</strong></summary>

1. Import this repository into Vercel and set the project root to the repository root.
2. Provision a PostgreSQL database, such as Neon, and set `DATABASE_URL`.
3. Set a secure `SECRET_KEY`, `FLASK_ENV=production`, and `PREFERRED_URL_SCHEME=https`.
4. Configure `RESEND_API_KEY` and `EMAIL_FROM` or valid SMTP credentials for account emails.
5. If using Google OAuth, configure your production domain's `/auth/google/callback` redirect URI.
6. Redeploy, then test account creation, verification, login, financial changes, and persistence using your production configuration.

**Storage:** use external PostgreSQL for hosted financial records; SQLite files inside serverless deployments are not suitable for durable persistence.

</details>

## Testing

The repository contains tests for authentication, financial operations, data validation, and user data isolation.

```bash
# Python test suite
python -m pytest -q

# JavaScript test suite (Node.js required)
node --test tests/*.test.cjs
```

These commands run the automated test suites locally; they are not a substitute for checking optional integrations in a deployed environment.

## Security & privacy

- Financial records are accessed through authenticated, account-scoped routes.
- Credentials and service keys are configured through environment variables rather than committed to source.
- Password handling, session management, and financial input validation are implemented on the backend.
- Deployments should use HTTPS, protect database access, maintain backups, and review security controls before storing sensitive real-world information.

## Project background

Built by [Syed Nazeer S](https://github.com/Syed-Nazeer-07) as a CS50x final project, then expanded to practice full-stack engineering. Further work may include recurring transactions, historical reporting, accessibility refinements and automated checks.
