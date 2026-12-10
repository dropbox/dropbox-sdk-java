# Releasing

Repository administrators publish stable Java and Android SDK releases from the
GitHub Actions UI. Pushes to `main` continue to publish `-SNAPSHOT` builds only.

## Prepare the release

1. Merge the changes to release into `main`, including updates to `CHANGELOG.md`
   and the dependency versions shown in `README.md`.
2. Choose a stable semantic version `X.Y.Z`, without a `v` prefix. It must be
   greater than the latest stable version tag, and `vX.Y.Z` must not exist.
3. Keep `VERSION_NAME` in `gradle.properties` at the development `-SNAPSHOT`
   version. The workflow overrides it for all release checks and publications;
   there is no separate stable-version commit or post-release snapshot reset.
   Bump the development snapshot in a normal pull request when appropriate.

## Run the release

1. Open **Actions → Release → Run workflow**.
2. Select **main** and enter the version, for example `8.1.0`.
3. Run the workflow.

The workflow requires a repository administrator, the upstream repository, and
its latest `main` commit. Both the original actor and the actor requesting a
re-run must have administrator access. Permission lookup failures stop the run.
The API endpoint requires only `Metadata: read`, which is implicit in
`GITHUB_TOKEN`; CI exercises that lookup with its read-only token. No additional
GitHub App token or environment approval is needed. Releases are serialized.
Before creating the tag, it runs the existing CI build, generated-code check,
binary API checks, dependency
guard, unit tests, Javadoc generation, and integration tests for all three HTTP
requestors and the examples. It checks that `main` has not advanced, then creates
an annotated `vX.Y.Z` tag at the tested commit. Tags are never moved.

The publishing job checks out that tag and verifies its commit. It signs and
publishes both `com.dropbox.core:dropbox-core-sdk` and
`com.dropbox.core:dropbox-android-sdk` to Maven Central, using the existing AWS
OIDC role and Secrets Manager credentials. The workflow itself runs on `main`,
including when publishing a tag checkout, to retain the branch-scoped OIDC
identity. Release-event and tag-push triggers are intentionally not used.

After Maven Central publication succeeds, the workflow creates a GitHub Release
with generated notes and attaches the core JAR, Android AAR, and their source
and Javadoc JARs. It calls the Documentation workflow directly, since a release
created with `GITHUB_TOKEN` does not trigger another workflow automatically.

Documentation preserves existing versions on `gh-pages`. Core Javadoc is
published at `api-docs/vX.Y.Z/`, Android Javadoc at
`api-docs/vX.Y.Z/android/`, and the root index gains a link to the version. The
Javadoc comes from the release artifacts rather than a rebuild of `main`.

## Recover from a failure

- Before a tag is created, fix the issue and start a new Release run from the
  latest `main` commit.
- After a tag is created, preserve it and use **Re-run failed jobs** on the
  original run. Re-running all jobs or starting a new run with the same version
  is rejected by the existing-tag check.
- If Maven publication fails, inspect its deployment in the Sonatype Central
  Portal before retrying. A deployment may have succeeded despite a lost
  response. Maven Central versions are immutable; do not try to overwrite a
  published version. If it has already published, recover the subsequent
  GitHub Release/artifact steps from that published version rather than
  republishing it.
- If GitHub Release creation succeeded despite an error response, inspect the
  existing release and its assets before retrying that job.
- If only documentation fails, run **Actions → Documentation → Run workflow**
  from `main` with the same version. This downloads the existing GitHub Release
  Javadoc assets and updates the documentation without publishing packages.
