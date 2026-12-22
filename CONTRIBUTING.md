# Contributing

## Development

To work on the SDK, use Node.js 22.18+ on 22.x, 24.11+ on 24.x, or 26+. That is the range our build tool, `tsup` 9, supports, while the published package itself runs on Node 22.12 or newer. On another version `npm ci` prints an `EBADENGINE` warning for `tsup`, and the build is not supported there even if it happens to work.

```bash
npm ci
npm run lint
npm test        # basic tests, no API key needed
npm run build
```

`npm run test:all` also runs the integration tests, which need a ZenRows API key.

## Releasing

Releases are published to npm by the [Release workflow](.github/workflows/release.yml) when a version tag is pushed. Nobody publishes from their own machine.

1. Open a PR that bumps `version` in `package.json` (and `package-lock.json`), for example with `npm version 2.1.0 --no-git-tag-version`. Merge it to `main`.
2. Tag the merge commit on `main` and push the tag:

   ```bash
   git checkout main && git pull
   git tag v2.1.0
   git push origin v2.1.0
   ```

3. The workflow checks that the tag is on `main` and matches `package.json`, then lints, tests, builds and publishes with npm provenance.

A version with a prerelease suffix, such as `2.1.0-beta.1`, is published under the `next` dist-tag. Every other version becomes `latest`.

### How the workflow authenticates

It uses [npm trusted publishing](https://docs.npmjs.com/trusted-publishers) (GitHub OIDC), so the repository holds no npm token. On npmjs.com, the `@zenrows/browser-sdk` package settings list this repository, the `release.yml` workflow and the `npm` environment as a trusted publisher. If you rename the workflow file or the environment, update that setting too.
