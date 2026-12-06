# Contributing to FinSight AI

Thank you for contributing to **FinSight AI** (`Aditthan-07/Investor_App`)!

## Local Setup

### Backend (`backend/`)
```bash
cd backend
python -m venv .venv
# Activate .venv, then:
pip install -r requirements.txt
cp .env.example .env
python -m pytest tests/test_backend.py -v
```

### Web Portal (`apps/web/`)
```bash
cd apps/web
npm install
npm run dev
```

### Mobile Client (`apps/mobile/`)
```bash
cd apps/mobile
npm install
npm start
```

## Pull Request Checklist
1. Branch from `main` using descriptive prefixes (`feat/`, `fix/`, `chore/`, `docs/`).
2. Keep commits focused and formatted with [Conventional Commits](https://www.conventionalcommits.org/).
3. Ensure `pytest` passes without new warnings or unused imports (`ruff check --select E9,F app tests`).
4. Never commit `.env`, SQLite `.db` files, `node_modules/`, or build outputs.
