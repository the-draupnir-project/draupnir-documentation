---
sidebar_label: Releasing Draupnir
---

<!-- cspell:ignore TWIM worktree -->

# Releasing Draupnir

Releasing Draupnir has a number of manual steps, most of which are assisted with
tooling:

- Generating the Changelogs.

- Editing, reviewing, and fixing the changelogs.

- Bumping version numbers of packages, the Draupnir application, and the
  monorepo.

- Checking the consistency of the bumped versions in each package.

- Creating and tagging the release commit.

- Publishing packages to npm.

- Pushing the release commit.

- Creating the release in GitHub UI.

## Using changesets to generate CHANGELOG and package.json changes

Draupnir uses [changesets](https://github.com/changesets/changesets) to track
the changes that have been made by contributors between releases. This tooling
automates the creation of CHANGELOG entries before releases, and also automates
appropriate versioning by tracking the severity (ie whether it is breaking) of
each change. You can do this by running `npx changeset version`.

If you now run `git status`, the worktree should have been updated so that
several `CHANGELOG.md` files within the `packages` directory have been modified.
Along with the respective `package.json` of each package and `app`.

## Reviewing CHANGELOG entries

If you open each of the `CHANGELOG.md` files for editing, you will notice that
content has been inserted into the header of each. You need to manually copy
these into an appropriate entry with a version consistent with the one found in
`package.json` for the package or app. For Draupnir's CHANGELOG, the entries
MUST be copied to the CHANGELOG found at the root of the monorepo, and
`apps/draupnir/CHANGELOG.md` MUST be deleted afterwards.

Double check the commits and closed issues since the last release and make sure
that nothing notable has been missed. Try to match up PRs to reported issues and
explicitly thank contributors with their GitHub username. You should see plenty
of examples to copy from of this in the CHANGELOG.

## Reviewing dependency bumps

Double check peer dependencies in each app and package to make sure that they
have all been consistently updated. For example, if `matrix-protection-suite`
has been bumped to `7.3.0`, you should check the `package.json` of both
`matrix-protection-suite-for-matrix-bot-sdk` and `draupnir` to make sure they
show `7.3.0` in all occurrences (dev, peer, and direct). If they are
inconsistent manually edit them.

Refresh the package-lock.json by running `npm install` when satisfied.

## Bumping the monorepo package version

Make sure again your worktree has everything that you expect to be there and not
garbage. Run `npm version <patch/minor/major> --force` to create a tagged
commit.

## Publishing packages

Login to npm with `npm login`. Then run `npm changeset publish`.

## Releasing for GitHub

Now push the commit to GitHub with `git push --atomic origin main v2.3.0`

Go to the releases section on GitHub and copy in the CHANGELOG.

Publishing a release causes the docker images do be built.

You can wait for those GitHub actions to complete before announcing the release
in other channels such as TWIM.
