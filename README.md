# Áurea Den

[Português](README.pt-BR.md)

A full-stack movie catalog with user accounts, an admin panel and filters, built by **Anseris Den** as a project at ETEC Vasco Antonio Venchiarutti, class 1C2.

Live site: [aureaden.felipebsa.com.br](https://aureaden.felipebsa.com.br)

## What it does

- Two kinds of account: **client**, who browses, searches and filters, and **admin**, who creates, edits and deletes movies in a panel called Dev Tools.
- Live search by name, multi-select genre filter, sort by rating and a home carousel with the five best rated movies.
- Light and dark theme, remembered between visits.
- Sign up and login with JWT. At most 6 admin accounts at the same time.
- Each movie can have several genres, a cover and a separate banner.

## Technologies

| Layer | Used |
|---|---|
| Back end | Python, FastAPI, SQLAlchemy |
| Database | PostgreSQL |
| Authentication | JWT (python-jose) and bcrypt (passlib) |
| Front end | Plain HTML, CSS and JavaScript |
| Deploy | Railway (API and database) and Netlify (front end) |

## How to run

You need Python 3.10 or newer and a PostgreSQL database.

```bash
git clone https://github.com/etecvav26-1C2-03/aurea-den.git
cd aurea-den/backend
cp .env.example .env      # then edit .env with your data
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API runs at `http://127.0.0.1:8000` and its docs at `/docs`. Then open `frontend/index.html` in a browser or with the VS Code Live Server extension.

The `.env` file needs `DATABASE_URL` and `SECRET_KEY`. Set your own `SECRET_KEY` in production.

## Team

| Name | Role |
|---|---|
| Felipe Barbosa Santos | Back end, JavaScript and project lead |
| Guilherme Miguel Rodrigues Pereira Lakonski | Footer and credits section |
| Richard Murilo Araujo Freire | Navbar and header |
| Gabriel Fernandes Barbarini | CSS |
| Cauan Machado de Souza | Tests |
| Eduardo Antonio de Oliveira Bargueiras | Content (movie registration) |

The full documentation, with the project structure, database and deploy notes, is in the [Portuguese README](README.pt-BR.md).
