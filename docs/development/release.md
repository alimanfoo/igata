# Release

A release of Igata is a GitHub release, which creates its tag.

1. Choose the version. While Igata is at 0.x, the minor number rises
   when a requirement is added, removed or renumbered, and the patch
   number for any other change.
2. Create the release from main, with notes that GitHub generates from
   the titles of the pull requests merged since the last release. Each
   title names the practices that its pull request changes, so that the
   notes say which practices changed.

   ```sh
   gh release create vX.Y.Z --target main --title "Igata X.Y.Z" --generate-notes
   ```
