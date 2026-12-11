# ExampleRBAC

A role-based access control example: an Express REST API with JWT authentication and SQLite, and an Angular frontend. Each API route is protected by a permission (such as `update:articles`), and roles are sets of permissions.

## Getting started

Prerequisites: Node.js 22 or newer.

```bash
npm install
npm start
```

The frontend runs on `http://localhost:4200` and the backend on `http://localhost:3000`. The backend reads `.env` and falls back to the committed `.env.example`. To change a setting, copy the file and edit it:

```bash
cp .env.example .env
```

The database starts empty. To load users, roles and articles, set `SEED_DATA_PATH` to a JSON file in the `seed.data` format from `charts/example-rbac/values.yaml`. For example, `packages/frontend-e2e/seed/e2e-seed.json` creates `admin`, `moderator` and an inactive `user`, all with the password `test`.

### Tests

```bash
npm test       # unit tests (Jest for the backend, Karma for the frontend)
npm run e2e    # Cypress, against a seeded in-memory backend
```

`npm run e2e` loads `.env.e2e.example`, which sets short token lifetimes for the refresh-token specs. It starts both servers and waits for them to respond before running Cypress.

## Configuration

| Variable                                      | Default                 | Purpose                                                           |
| --------------------------------------------- | ----------------------- | ----------------------------------------------------------------- |
| `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET` | none, required          | JWT signing secrets                                               |
| `ACCESS_TOKEN_TTL`                            | `15m`                   | Access token lifetime ([ms](https://github.com/vercel/ms) format) |
| `REFRESH_TOKEN_TTL`                           | `7d`                    | Refresh token lifetime                                            |
| `LOGIN_SESSION_TTL`                           | `30d`                   | Absolute session limit across refreshes                           |
| `HOST`, `PORT`                                | `0.0.0.0`, `3000`       | Backend bind address                                              |
| `FRONTEND_ADDRESS`                            | `http://localhost:4200` | Allowed CORS origin                                               |
| `DB_STORAGE`                                  | `:memory:`              | SQLite file path, or `:memory:`                                   |
| `SEED_DATA_PATH`                              | empty                   | Seed JSON, applied only to an empty database                      |

## API

All routes are under `/api`. Errors are returned as `{ "reason": "..." }`.

| Method                    | Route                        | Access                                                                |
| ------------------------- | ---------------------------- | --------------------------------------------------------------------- |
| POST                      | `/auth/login`                | public; returns `{ accessToken }` and sets the `refresh_token` cookie |
| POST                      | `/auth/refresh`              | `refresh_token` cookie; rotates the refresh token                     |
| POST                      | `/auth/logout`               | revokes the refresh token                                             |
| HEAD                      | `/auth/status`               | valid access token                                                    |
| GET                       | `/me`                        | valid access token                                                    |
| GET                       | `/articles`                  | public                                                                |
| GET / POST / PUT / DELETE | `/articles/:id`, `/articles` | `view:`, `create:`, `update:`, `delete:articles`                      |
| GET / POST / PUT / DELETE | `/users/:id`, `/users`       | `view:`, `create:`, `update:`, `delete:users`                         |
| GET / POST / PUT / DELETE | `/roles/:id`, `/roles`       | `view:`, `create:`, `update:`, `delete:roles`                         |
| GET                       | `/permissions/:roleId`       | `view:roles`                                                          |
| GET                       | `/healthz`                   | public                                                                |

The access token is sent as a Bearer token. Its payload:

```json
{
  "sub": 1,
  "name": "admin",
  "permissions": ["view:articles", "view:users"],
  "iat": 1718123456,
  "exp": 1718124356
}
```

On every protected request, the backend checks that the user still exists and is activated, and checks the required permission. The frontend uses the same permissions to hide routes and buttons. A user with `view:users` can open the admin panel.

### Default roles (seed)

| Role        | Permissions                               |
| ----------- | ----------------------------------------- |
| `admin`     | all articles, users and roles permissions |
| `moderator` | all articles permissions                  |
| `user`      | `view:articles`                           |

## Deployment

### Container images

Images are published to GHCR on every release:

- `ghcr.io/arkadiuszpabian/rbac-backend:<version>`
- `ghcr.io/arkadiuszpabian/rbac-frontend:<version>`

To build them locally, use the repository root as the build context:

```bash
docker build -f packages/backend/Dockerfile  -t rbac-backend  .
docker build -f packages/frontend/Dockerfile -t rbac-frontend .
```

### Kubernetes (Helm)

The chart in `charts/example-rbac/` deploys both services behind Gateway API, with TLS terminated at the gateway by cert-manager.

Cluster prerequisites (once per cluster): the Gateway API CRDs, a Gateway controller (the chart defaults to the `nginx` GatewayClass of NGINX Gateway Fabric), and cert-manager.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.0/standard-install.yaml
helm install ngf oci://ghcr.io/nginxinc/charts/nginx-gateway-fabric --namespace nginx-gateway --create-namespace
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --set crds.enabled=true
```

Install from the published Helm repository:

```bash
helm repo add example-rbac https://arkadiuszpabian.github.io/ExampleRBAC/
helm install rbac example-rbac/example-rbac \
  --set secrets.accessTokenSecret=$(openssl rand -hex 32) \
  --set secrets.refreshTokenSecret=$(openssl rand -hex 32)
```

With `hostname` left empty, the chart creates a self-signed issuer and routes `localhost`. For a public hostname, add `--set hostname=rbac.example.com --set certManager.issuer.name=letsencrypt-prod --set db.persistence.enabled=true`; this expects that `ClusterIssuer` to exist.

| Value                        | Default | Purpose                                                 |
| ---------------------------- | ------- | ------------------------------------------------------- |
| `hostname`                   | `""`    | Empty: `localhost` with a self-signed cert              |
| `gateway.className`          | `nginx` | Gateway controller, e.g. for istio or kgateway          |
| `ingress.enabled`            | `false` | Use Ingress instead of Gateway API                      |
| `db.persistence.enabled`     | `false` | `false`: in-memory SQLite; `true`: SQLite file on a PVC |
| `seed.enabled` / `seed.data` | `true`  | Initial roles, permissions, users and articles          |
| `*.autoscaling.enabled`      | `false` | HPA per service                                         |

See `charts/example-rbac/values.yaml` for every option.

## Releases

Releases are automated with release-please and driven by [Conventional Commits](https://www.conventionalcommits.org/): `feat:` bumps the minor version, `fix:` the patch version, and `feat!:` the major version.

1. After each `feat:` or `fix:` merge into `dev`, release-please opens a release PR that updates `CHANGELOG.md`, `package.json` and `Chart.yaml`, and enables auto-merge on it.
2. Once the CI checks pass, the release PR merges itself, and release-please creates the `example-rbac-<version>` tag and a GitHub Release.
3. The tag triggers `publish.yml`, which pushes both images to GHCR and publishes the chart to GitHub Pages, all with the same version.

release-please runs with a GitHub App token rather than `GITHUB_TOKEN`, because events created with `GITHUB_TOKEN` do not trigger other workflows.

One-time repository setup:

- Create a GitHub App with read and write access to Contents, Pull requests and Issues, and install it on this repository. Store its Client ID as the Actions variable `RELEASE_APP_CLIENT_ID` and its private key as the Actions secret `RELEASE_APP_PRIVATE_KEY`.
- Enable "Allow auto-merge" in the repository settings.
- Set GitHub Pages to deploy from the `gh-pages` branch, give Actions read and write permissions, and make the GHCR packages public after the first publish.

## Continuous integration

Every pull request into `dev` runs `ci.yml`: the `unit` job (`npm test`), the `e2e` job (`npm run e2e`) and the `audit` job, which fails on high or critical advisories in the production dependencies of the backend or the frontend. All three must pass before the pull request can be merged. The Docker builds run the same audit.

## Stack

- Backend: Node.js, Express, Sequelize with SQLite, jsonwebtoken, argon2
- Frontend: Angular
- Tests: Jest and Supertest, Karma and Jasmine, Cypress
