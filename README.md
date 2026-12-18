# npm-publisher

Central publisher of the `@janiscommerce` packages. npm trusts only the `publish.yml` workflow of this repository (trusted publishing with OIDC, without tokens).

- Only the DevOps GitHub App dispatches it, after a publisher approves the publish request with their TOTP code.
- No team or person has write access. A change to `master` needs a pull request approved by an owner of the organization.
- The build job runs the package code without OIDC. The publish job mints the OIDC token and publishes the tarball with `--ignore-scripts`.
