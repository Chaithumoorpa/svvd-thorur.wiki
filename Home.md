# SVVD Thorur

Temple management platform for **Sri Varasidhi Vinayaka Swamy Devasthanam**, Thorur, Andhra Pradesh — a public site (darshan timings, poojas, festivals, gallery, online seva booking, donations) plus an admin panel for temple staff (donors & donations, finance ledger, seva tickets, members, content management).

**Live site:** [svvdthorur.org](https://svvdthorur.org)

## Tech stack

- **Backend:** FastAPI (Python), SQLAlchemy + Alembic, PostgreSQL
- **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS, [next-intl](https://next-intl.dev) for i18n (English, Telugu, Tamil, Kannada, Hindi)
- **Infra:** Docker Compose on a single AWS EC2 instance, S3 for file storage, SES for email
- **CI/CD:** GitHub Actions — tests gate every PR into `development`, then auto-deploy on merge

## Where to start

| I want to... | Go to |
|---|---|
| Get the big picture and run it locally | [README.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/README.md) |
| Understand how backend/frontend fit together | [docs/ARCHITECTURE.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/docs/ARCHITECTURE.md) |
| Learn the roles/permissions model | [docs/RBAC_AND_PERMISSIONS.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/docs/RBAC_AND_PERMISSIONS.md) |
| Add a new admin CRUD resource | [docs/API_CONVENTIONS.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/docs/API_CONVENTIONS.md) |
| See how a release ships | [docs/RELEASE_PROCESS.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/docs/RELEASE_PROCESS.md) |
| Understand the branch model | [BRANCHING_STRATEGY.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/BRANCHING_STRATEGY.md) |
| See the production setup | [DEPLOY_AWS.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/DEPLOY_AWS.md) |
| Report a vulnerability | [SECURITY.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/SECURITY.md) |

Full index: [docs/README.md](https://github.com/Chaithumoorpa/svvd-thorur/blob/development/docs/README.md).

## Quick local setup

Requires Docker.

```bash
git clone https://github.com/Chaithumoorpa/svvd-thorur.git
cd svvd-thorur
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build