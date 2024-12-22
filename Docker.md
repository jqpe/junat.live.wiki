Junat.live uses Doppler to manage and share secrets, but using it is completely optional. Note that as of now, the build will fail if you haven't configured the secrets below. The Docker build command needs to be run from the monorepo root to have enough context.

```sh
doppler run -- docker build \   
  --secret id=SENTRY_AUTH_TOKEN,env=SENTRY_AUTH_TOKEN \
  --secret id=SENTRY_DSN,env=SENTRY_DSN \
  --secret id=DIGITRANSIT_KEY,env=DIGITRANSIT_KEY \
  --secret id=NEXT_PUBLIC_DIGITRANSIT_KEY,env=NEXT_PUBLIC_DIGITRANSIT_KEY \
  -t junat-live -f site/Dockerfile .
```

```sh
docker compose up 
```