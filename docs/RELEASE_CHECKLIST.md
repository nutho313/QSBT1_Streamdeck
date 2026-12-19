# Release checklist

Use this checklist before publishing a new QSBT1 Stream Deck release.

## Source and version
- [ ] Integrate only the tested source changes into the repository.
- [ ] Keep experimental or rejected changes out of the release branch.
- [ ] Update the `Version` in `manifest.json`.
- [ ] Keep the project/package version metadata aligned where applicable.
- [ ] Update `CHANGELOG.md` and the GitHub release notes.

## Build and package
- [ ] Open a pull request and wait for the Windows GitHub Actions build.
- [ ] Confirm the build job succeeds.
- [ ] Download the `.streamDeckPlugin` workflow artifact.
- [ ] Install the artifact in Stream Deck on the target PC.
- [ ] Confirm settings, connection test, tune selection, dial/button rendering and parameter updates.

## Publish
- [ ] Merge the tested pull request into `main`.
- [ ] Create and push an annotated version tag (for example, `v1.09.2.1`).
- [ ] Create a GitHub Release from that tag.
- [ ] Attach the tested `ch.nutho313.qsbt1.streamDeckPlugin` package.
- [ ] Verify the release download and installation from a clean Stream Deck setup.

## Local Git commands

Run these from the repository folder after the source and documentation changes are ready:

```powershell
git status
git add .
git commit -m "Prepare QSBT1 Stream Deck release"
git push origin HEAD
```

Do not commit `bin/`, `obj/`, or `releases/`; these generated folders are ignored by `.gitignore`.
