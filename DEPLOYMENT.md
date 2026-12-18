# Deployment

The GitHub Actions workflow builds an image for each commit to `main` and deploys
that exact SHA tag. The VPS logs in to GHCR before pulling it.

GitHub repository secrets: `SSH_PRIVATE_KEY`, `TELEGRAM_API`. The workflow uses
the built-in `GITHUB_TOKEN` for GHCR. Repository variables: `SSH_USER`,
`SSH_HOST`, `WORK_DIR`, `APP_NAME`, `APP_NETWORK`, `API_URL`. `LOG_URL` is optional.

On each deploy, the runner creates a private `.env` containing `TELEGRAM_API`,
`API_URL`, `DB_URL=/app/db/sqlite.db`, and optionally `LOG_URL`. It copies the file
to `$WORK_DIR/$APP_NAME/.env.next` and renames it to `.env`. The database stays
in `$WORK_DIR/$APP_NAME/db/sqlite.db` on the VPS.

The workflow does not print the contents of `.env`. If the old server file had a
`LOG_URL`, set the GitHub variable `LOG_URL` before deploying to retain it.
