---
status: accepted
---

# Releases are staged on npm by release-please

release-please keeps a standing release PR from the Conventional Commit PR titles. Merging it tags the version, and the `publish` job in the same workflow builds and tests the library, then runs `npm stage publish` through npm trusted publishing (OIDC). The version goes live once a maintainer approves it with 2FA. No npm token is stored in the repo, and a leaked CI run can at most stage a version that nobody approves.

The publish job lives in `release-please.yml` rather than in a workflow triggered by the GitHub release, because a release created with the workflow's `GITHUB_TOKEN` does not trigger other workflows.

## Considered options

- **An npm token in a repo secret**: works with any npm version, but a long-lived secret that can publish, which npm is phasing out.
- **Publish by hand from a laptop for every release**: no CI setup, but each release depends on one machine and nothing checks that the published build passed the gate.
- **`npm publish` instead of `npm stage publish`**: one step less, but a CI run alone would make a version live.

## Consequences

- On npmjs.com the package's trusted publisher must name this repo and `release-please.yml`, and allow stage publish. A new trusted publisher configuration that hasn't published within two days expires.
- The repo setting "Allow GitHub Actions to create and approve pull requests" must be on, so release-please can open its PR.
