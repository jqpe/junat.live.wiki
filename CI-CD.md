## Continuous integration

All pull requests run unit, integration and e2e tests. Currently end to end tests use a headless chromium to run Storybook tests. Static checks (linting and type validation) and aforementioned hard tests need to pass before merging to main is possible. The continuous integration may be bypassed by adding `skip-ci` label to a pull request, for example when updating README or other code that does not affect the code performance.

## Continuous delivery

Junat.live deploys to production on pushes to the `main` branch. This branch is protected and can only be merged to, no direct pushes are allowed, even for maintainers. Preview deployments currently require `vercel-deploy` to be included in a commit message; this is to reduce deployments and make them explicit over implicit. Note however that when the pull request is first opened no preview deployments are made (whether vercel-deploy is defined or not).

Turborepo is used to dramatically improve build times as builds can be smartly cached. For example, packages in the `packages/` directly often will be served from cache instead of being recompiled. Tests can be cached as well.

The Vercel build condition looks like below:
```sh
if [[ "$VERCEL_ENV" == "production" || "$(git log -1 --pretty=%B)" == "vercel-deploy" ]]; then npx turbo-ignore site; fi
```

Exit code 1 means a new deployment should be issued, while 0 means the build can be ignored. There are currently no preview builds for Storybook, instead a rebuild only occurs when deploying to production.`turbo-ignore` returns 0 if there are no changes and 1 if there are changes.

