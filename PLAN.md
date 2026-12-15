# PLAN.md — Team Planning and Task Distribution

Book Management System laboratory activity. One shared repository, feature-branch workflow, checked at the next laboratory session.

Repository: https://github.com/AlvaradoB-dev/book-management

## Task Distribution Plan

| Member name | Role | Assigned tasks / features | Branch name(s) | Target date |
|---|---|---|---|---|
| Alvarado, Benjamin III | Project Lead / Repo Maintainer | Create repo, invite collaborators and the instructor, protect main, set up the Projects board, review and merge all PRs, keep the board updated. Owns the search/filter feature: search by title or author, filter by category | feature/search-filter | Next lab session |
| Agase, Chyna | Database Engineer + DevOps | database/init.sql (categories and books tables, seed data), src/config/db.php, users table for the login bonus. Dockerfile, docker-compose.yml, .env.example, verify `docker compose up -d --build` runs with no manual setup on every member's machine | feature/db-schema, feature/docker-setup | Next lab session |
| Abiad, Loriel | Backend Developer | Edit book: load a book by id, prefill the form, update with a prepared statement. Delete book: remove with confirmation prompt. PHP logic under src/books/ | feature/edit-book, feature/delete-book | Next lab session |
| TBD (assigned in class) | Backend Developer | Add book: form handling and prepared-statement insert | feature/add-book | Next lab session |
| Alcaria, Lady Gabrielle | Frontend / UI Developer | List books table showing all rows from the database, page layout, CSS in src/assets/, form validation, navigation between pages | feature/list-books, feature/ui-polish | Next lab session |
| Adona, Hartley | QA / Documentation | Categories add and list pages (code contribution in src/categories/), test every feature and file bug issues, write the README setup steps, screenshots and member list | feature/categories, feature/readme-docs | Next lab session |

Every member owns at least one feature with code that gets merged. Minimums per member: 5 meaningful commits, 1 pull request opened, 1 review given to a teammate's PR.

## Required merge conflict exercise

Two members edit the same line (the page title) in src/index.php on separate branches. The first PR merges, the second PR conflicts, the second member resolves it locally, and both take screenshots for the README "Merge Conflict Log" section.

Planned pair: Alcaria and Abiad. File: src/index.php, page title line.

## GitHub Issues

One issue per task, created by the lead, with a clear title per the lab sheet. The issue body names the owner and the branch. Assignees are set on GitHub once every member's GitHub username is collected.

## Team agreements

- Branch naming: `feature/<short-name>`, `fix/<short-name>` (example: feature/add-book)
- Commit messages: short, verb-first (example: "Add search by author on book list")
- Review rule: every pull request needs at least 1 approval from another member before merging
- No one pushes directly to main
- Communication: group chat (name the channel in class), quick sync at the start of each lab session
