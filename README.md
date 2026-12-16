# workflow_library

Shared GitHub Actions and build/dev shims for the `dml_utils` and `ddl_utils`
projects.

## Reusable workflows

The `.github/workflows/` files are reusable workflows (`on: workflow_call`),
pinned by commit SHA from each consumer's own workflow file:

- `maven.yml` — builds the custom PostgreSQL image and runs the Maven build and
  tests against each PostgreSQL version in the matrix.
- `postgres-bleeding-edge.yml` — weekly/manual sweep against the newest published
  official PostgreSQL alpine tag. It resolves the tag from Docker Hub, so it picks
  up a future major as soon as a `20beta1-alpine`/`20rc1-alpine`/`20-alpine` tag
  exists. With `build-custom-image: true` it builds the shared image and passes
  the prefixed tag as `postgres.image`; set it to `false` for projects such as
  `liquibase_validation` that test the base image directly.
- `maven-release.yml` — tag-driven release: build, deploy to GitHub Packages,
  create the GitHub Release. With `bump-snapshot: true` (and a `release-token`
  secret) it also opens a follow-up PR that bumps the root POM's `<revision>`
  to the next patch snapshot, so local builds keep a current development
  version. The token must be a PAT or GitHub App token, because GitHub
  suppresses workflow runs for events created by the default `GITHUB_TOKEN`,
  which would leave the bump PR without checks.
- `liquibase-changelog-linter.yml`, `codeql.yml`, `secret-scan.yml`,
  `dependabot-automerge.yml`, `ocr-review.yml`.

Both Maven workflows take a `project` input (the repository basename, e.g.
`dml_utils`) and build the image from the shared `postgres/` context.

`maven.yml`, `maven-release.yml` and `postgres-bleeding-edge.yml` accept optional
`dockerhub-username` and `dockerhub-token` secrets to authenticate PostgreSQL
image pulls and avoid Docker Hub's anonymous rate limits. Create the repository
secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (a read-only Docker Hub access
token) and map them explicitly:

```yaml
    secrets:
      dockerhub-username: ${{ secrets.DOCKERHUB_USERNAME }}
      dockerhub-token: ${{ secrets.DOCKERHUB_TOKEN }}
```

If neither secret is provided, the workflows fall back to anonymous pulls;
setting only one is an error.

The bleeding-edge sweep is scheduled by each consumer, because GitHub schedules
only run on the default branch of the repository that owns the workflow:

```yaml
on:
  schedule:
    - cron: "17 3 * * 1"
  workflow_dispatch:

jobs:
  sweep:
    uses: eyupmiduck/workflow_library/.github/workflows/postgres-bleeding-edge.yml@<sha>
    with:
      project: dml_utils
      maven-command: ./.github/scripts/maven-verify-retry.sh
```

For `liquibase_validation`, pass `build-custom-image: false` and use its normal
`./mvnw --batch-mode --no-transfer-progress verify` command.

## Build and dev shims

The repository root is the shared shim directory. Each project mounts this
repository as a git submodule at `scripts/`, so the files appear as
`scripts/<name>` in the consumer:

- `postgres/Dockerfile`, `postgres/roles.sql.tmpl` — the custom PostgreSQL image (roles, `plpgsql_check`,
  `pg_background`), plus the sibling `ddl_utils_caller` role. The project name is rendered into
  `roles.sql` at build time from the `PROJECT` build arg.
- `build-postgres-image.sh` — builds `<project>-utils-postgres:<tag>` from the
  base image, deriving the tag and roles from the project name.
- `lib.sh` — `resolve_repo_root`, `project_name` and `compose_project_name`.
- `compose.yaml` + `postgres/migrate.sh` — the local stack, parameterized by
  `PROJECT`, `POSTGRES_IMAGE` and `HOST_PORT` (set by the scripts; `HOST_PORT`
  from a project `.env`). `migrate.sh` applies the unpacked `ddl_utils` changelog
  from the project build output first (when present), then the project
  changelog.
- `start-local-db.sh`, `stop-local-db.sh`, `refresh-local-db.sh` — run the local
  Docker Compose stack from `compose.yaml`.
- `sqlfluff-fix.sh` — SQLFluff auto-fix for the changelog module.
- `cut-release.sh` — tag the current `main` and push the release tag.
- `bump-snapshot.sh` — rewrite the root POM's `<revision>` to the next patch
  snapshot after a released version (used by `maven-release.yml`).
- `.sqlfluff` — the shared SQLFluff config (line length 120), consumed by a
  consumer through a repository-root `.sqlfluff` symlink to `scripts/.sqlfluff`.

### Project name

Every script derives the project name from the repository-root directory
basename (for example `dml_utils`), overridable with the `PROJECT` environment
variable (used by CI). Nothing hardcodes `dml`/`ddl`.

### Consuming the shims

In a consumer repository:

```sh
git submodule add https://github.com/eyupmiduck/workflow_library.git scripts
git submodule update --init
```

and check out with `submodules: true` in CI. Keep the submodule commit and the
reusable-workflow `uses:` SHA in step.

## Documentation

- [`docs/adr/0001-shared-build-dev-shims.md`](docs/adr/0001-shared-build-dev-shims.md)
  — why the shims live here and how they are consumed.
