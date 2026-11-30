# Publishing a release

The `Publish` GitHub Actions workflow automatically publishes unreleased package
versions when changes merge into `main`. It publishes to public npm using
[npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers/). It runs on
GitHub-hosted runners and authenticates through OIDC. No npm login or stored npm
write token is required in the workflow.

## One-time setup

An npm package maintainer must open the package's settings on npmjs.com and add a
GitHub Actions trusted publisher with these exact values:

| Setting | Value |
| --- | --- |
| Organisation or user | `square` |
| Repository | `svelte-store` |
| Workflow filename | `publish.yml` |
| Environment name | Leave empty |
| Allowed actions | Allow `npm publish` |

Enter only `publish.yml`, not the full path. The workflow uses no GitHub
environment. Current npm documentation requires the first successful publish
within two days of creating the trusted publisher configuration.

If the first workflow run happens before this setup is complete, configure the
trusted publisher and rerun the failed job from GitHub Actions.

## Release

1. Bump the stable version in `package.json`, update the release notes, and merge
   those changes along with the intended source and lockfile changes into `main`.
2. GitHub automatically runs the existing Svelte compatibility matrix, including
   build, lint, and tests. Publishing requires every matrix job to pass.
3. The publish job checks public npm for the version in `package.json`. If that
   version already exists, it skips publishing. Otherwise, it installs from the
   frozen Yarn lockfile, builds and prints the package contents with a dry run,
   and publishes to public npm with the `latest` dist-tag. A registry lookup
   failure stops the job rather than treating the version as unpublished.
4. Verify that the new version is visible on npmjs.com and through the registry
   used by consumers before updating their dependency and lockfile.

The workflow also handles an existing version that has not yet been published:
merging this workflow can release `1.0.20` without another version bump. Main
branch pushes run the test matrix through `Publish`; pull requests run it through
`Tests`, so there is only one matrix per event.

For a retry without another commit, use **Actions → Publish → Run workflow** on
`main`. The version always comes from `package.json`; it is not entered manually.
Publishing is limited to `main` in `square/svelte-store`. npm generates provenance
for this public repository automatically when using Trusted Publishing. A version
already published to npm cannot be overwritten.
