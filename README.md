# Bounty Board Backend

[![CI](https://github.com/engTasneemmaq/bounty_board_backend/actions/workflows/ci.yml/badge.svg)](https://github.com/engTasneemmaq/bounty_board_backend/actions/workflows/ci.yml)

NestJS + TypeScript REST API powering the Bounty Board milestone and contributor platform. Pairs with the React frontend at [bounty_board](https://github.com/engTasneemmaq/bounty_board).

## Core modules

- **Auth & Users (`auth`, `user`, `profile`):** JWT bearer authentication with Passport, bcrypt password hashing, email verification, and profile management with static upload handling.
- **Bounties & Workflows (`bounty`, `role`, `subtask`, `application`):** Project, role, milestone, subtask, and contributor application lifecycle backed by PostgreSQL and Sequelize.
- **Notifications & Metrics (`notification`, `metrics`):** Transactional email support (Nodemailer / SendGrid), scheduled jobs, and platform metrics endpoints.
- **API security & docs:** Global `ValidationPipe` (`whitelist` + `forbidNonWhitelisted`), `helmet`, IP rate limiting (`express-rate-limit`), custom HTTP exception filter, `/health` check, and OpenAPI Swagger docs at `/api`.

## Quick start with Docker Compose

```bash
git clone https://github.com/engTasneemmaq/bounty_board_backend.git
cd bounty_board_backend
cp .env.example .env
docker compose up -d --build
```

- API base URL: `http://localhost:3000`
- Swagger docs: `http://localhost:3000/api`
- Health check: `http://localhost:3000/health`

## Local development

```bash
npm install
docker compose up -d db
npm run start:dev
```

## Build, lint, and tests

```bash
npm run build
npm test
npm run test:e2e
```
