Only Unix-like operating systems are tested and you might have difficulties with using Windows out-of-the-box. Aside from environment variables setup, all other configuration is optional, but recommended.

## Environment variables

> [!IMPORTANT]
> The build environment does not support storing environment variables in a file, use a tool to inject secrets or `export SECRET=`

Required for development:

```
DIGITRANSIT_KEY=https://digitransit.fi/en/developers/api-registration/
NEXT_PUBLIC_DIGITRANSIT_KEY=https://digitransit.fi/en/developers/api-registration/
```

Required for production (dev-inclusive):

```
NEXT_PUBLIC_SENTRY_DSN=
```

## GraphQL extension setup

(save to workspace root) .graphqlrc: 

```yml
projects:
  digitraffic:
    schema:
      - https://rata.digitraffic.fi/api/v2/graphql/graphql:
          headers:
            accept-encoding: gzip
    documents: 'packages/graphql/src/digitraffic/**/*.ts'

  digitransit:
    schema:
      - https://api.digitransit.fi/routing/v2/finland/gtfs/v1:
          headers:
            digitransit-subscription-key: 🔑 https://digitransit.fi/en/developers/api-registration/
    documents: 'packages/graphql/src/digitransit/**/*.ts'
```

Worry not if after exiting the file it does not appear in the sidebar, it's gitignored and you might've configured git ignored files not to show up.

Install the recommended extensions: `GraphQL.vscode-graphql-syntax` and `GraphQL.vscode-graphql`
