# Book Management System

Laboratory activity: building a small book management system as one team in a single GitHub repository. PHP 8 + MySQL 8 + Docker Compose. The grade weighs Git and GitHub collaboration, so follow the workflow in [PLAN.md](PLAN.md).

## Members and roles

| Name | Role |
|---|---|
| Alvarado, Benjamin III | Project Lead / Repo Maintainer |
| Agase, Chyna | Database Engineer + DevOps |
| Abiad, Loriel | Backend Developer |
| Alcaria, Lady Gabrielle | Frontend / UI Developer |
| Adona, Hartley | QA / Documentation |

Task assignments and branch names live in [PLAN.md](PLAN.md).

## Setup

    cp .env.example .env
    docker compose up -d --build

Then open http://localhost:8080 (app) and http://localhost:8081 (phpMyAdmin).

The database host inside PHP code is `db`, the compose service name, never localhost.

## Workflow rules

- Branch names: `feature/<short-name>` or `fix/<short-name>`
- Commits: short verb-first messages, for example "Add search by author on book list"
- No pushes to main. Every change goes through a pull request with at least one approval
- All queries use PDO prepared statements

## Screenshots

To be added here as features land (each PR adds its own screenshot per the lab sheet).

## Merge Conflict Log

| Date | File | Members | How it was resolved |
|---|---|---|---|
| | | | |
