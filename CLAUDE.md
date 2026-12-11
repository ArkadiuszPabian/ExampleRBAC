# ExampleRBAC: repository rules

## Commits

- Use [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): description`.
- release-please reads commit types to version the app, the Docker images and the Helm chart:
  - `feat:` bumps the minor version, `fix:` bumps the patch version, and `feat!:` or a `BREAKING CHANGE:` footer bumps the major version.
  - `docs:`, `test:`, `build:`, `ci:` and `chore:` do not trigger a release. Use them for changes that do not affect users of the app.
- Keep commits atomic: one logical change per commit.

## Branches

- `dev` is the default branch. Do not commit to it directly; use a branch such as `fix/...`, `feat/...`, `build/...` or `ci/...`.
- Changes reach `dev` through pull requests, which must pass the `unit`, `e2e` and `audit` checks from `ci.yml`.
- Release PRs from release-please merge themselves once the checks pass.

## Commands

- `npm start`: frontend on `:4200` and backend on `:3000`
- `npm test`: unit tests of every workspace
- `npm run e2e`: Cypress suite, with the backend loaded from `.env.e2e.example`
