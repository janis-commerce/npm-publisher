# npm-publisher

Central publisher of the `@janiscommerce` packages. npm trusts only the `publish.yml` workflow of this repository (trusted publishing with OIDC, without tokens).

- Only the DevOps GitHub App dispatches it, after a publisher approves the publish request with their TOTP code.
- No team or person has write access. A change to `master` needs a pull request approved by an owner of the organization.
- The build job runs the package code without OIDC. The publish job mints the OIDC token and publishes the tarball with `--ignore-scripts`.

## Inputs

Besides the package data (`repository`, `sha`, `package-name`, `version`, `request-id`), DevOps passes two optional inputs:

- `checkout-token`: GitHub installation token that only reads the package repository. The first step masks it, the checkout uses it (without it, the checkout uses `github.token`) and the next step revokes it with `DELETE /installation/token`, before any package code runs. A failed revocation logs a warning and the publish continues.
- `npm-token`: read-only npm token to install private `@janiscommerce` dependencies. The first step masks it. If present, `npm install` runs with a temporary `.npmrc` outside the repository (mode 600), which is deleted when the install ends, even if it fails. `npm test` runs without the token.

The repository is private and only its owners manage it, so the inputs are only visible to them in the run history.

## Access of the package

The publish runs without `--access`, so a package keeps the access it has in npm: a private package stays private and a public one stays public.
