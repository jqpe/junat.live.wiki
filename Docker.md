Junat.live uses Doppler to manage and share secrets, but using it is completely optional. Note that as of now, the build will fail if you haven't configured the secrets below. The Docker build command needs to be run from the monorepo root to have enough context.

```sh
doppler run -- docker build \   
  --secret id=SENTRY_AUTH_TOKEN,env=SENTRY_AUTH_TOKEN \
  --secret id=SENTRY_DSN,env=SENTRY_DSN \
  -t junat-live -f site/Dockerfile .
```

You can quickly build the required services with Docker compose:
```sh
doppler run -- docker compose up 
```