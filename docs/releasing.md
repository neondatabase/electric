# Releasing packages

The `Changesets release` workflow runs when changes are pushed to `main`. It
creates or updates the release pull request and publishes packages when that
pull request is merged.

## Configure Hex credentials

The release job publishes the `electric` and `electric_client` packages to
Hex.pm. For these publishes, it requires a Hex API key:

1. Sign in to the Hex.pm account authorized to publish the packages and create
   an API key with package publishing access.
2. In the GitHub repository, open **Settings → Secrets and variables →
   Actions**.
3. Select **New repository secret** and create a secret named exactly
   `HEX_API_KEY`. Paste the key into the secret value field. Do not commit the
   key or paste it into an issue, pull request, workflow log, or chat.
4. Confirm the workflow's `Create Release Pull Request or Publish` step passes
   `secrets.HEX_API_KEY` to the publish command.

The release workflow also has `id-token: write` permission for other release
jobs. That does not configure Hex trusted publishing; the Hex packages use
`HEX_API_KEY` in this workflow. An error such as `No matching workload
identity` means Hex did not accept the available identity. Set or rotate the
repository secret rather than exposing credentials in logs.

## Run or retry a release

1. Add a Changeset for the package changes and merge it to `main`.
2. Review and merge the generated `chore: publish new package versions` pull
   request.
3. If the workflow failed because `HEX_API_KEY` was missing or invalid, add or
   update the secret first, then open **Actions → Changesets release**, select
   the failed run, and choose **Re-run failed jobs**. The Hex publish script
   skips versions already on Hex.pm, so retrying does not republish an existing
   version.

Do not create a new Changeset or bump a package version solely to retry a
failed publish. Check the workflow run and the package registry first.
