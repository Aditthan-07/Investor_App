# Security Policy

## Reporting a Vulnerability

If you discover a security issue in FinSight AI (for example, in JWT authentication, configuration defaults, or API endpoints), please report it privately to the repository maintainer instead of disclosing exploit details in public issues.

## Deployment Security Notes
- Always override `SECRET_KEY` in `backend/.env` with a strong random value before deploying beyond local development.
- Restrict `CORS_ORIGINS` to trusted frontend origins in production environments.
- Never commit `.env`, `.keystore`, `.jks`, or local SQLite database files.
