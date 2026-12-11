1. Use `pnpm check` to ensure the app is free of errors.

## Release process

1. On the release branch (or PR branch), commit `chore: bump version to X.Y.Z` that updates `version` in `package.json` and renames `## [Unreleased]` in `CHANGELOG.md` to `## [X.Y.Z] - YYYY-MM-DD`.
2. Wait for CI to pass, then merge the PR into `main` with a merge commit (not squash or rebase).
3. Tag the merge commit `vX.Y.Z` and push the tag. This triggers `.github/workflows/build.yml`, which builds the Linux, macOS and Windows installers and publishes a GitHub release with auto-generated notes.
4. When the build finishes, edit the release:
   - Title: `vX.Y.Z: <short headline>`
   - Notes, in this format:

     ```markdown
     ## What's New

     - **<Feature or fix>** - <what changed for users>
     - Updated dependencies

     See the [changelog](https://github.com/kkomelin/n8n-ollama-desktop/blob/main/CHANGELOG.md) for the full list.

     ## Installation

     Download the installer for your OS from the assets below.

     > Docker is required - see [official installation docs](https://docs.docker.com/engine/install/) for platform-specific instructions.

     Learn more at [lonelynathan.app](https://lonelynathan.app/?utm_source=github-release).
     ```
