# Release

A release of Igata is a GitHub release, which creates its tag.

1. Choose the version. While Igata is at 0.x, the minor number rises
   when a requirement is added, removed or renumbered, and the patch
   number for any other change.
2. In a change merged to main, complete the changelog's record of the
   changes since the last release, then put them under the release's
   version and date, with their links pointed at the release's tag, so
   that they hold if a practice later moves.
3. Create the release from main. Its notes are the release's section of
   the changelog, saved as `notes.md`, followed by the list of pull
   requests that GitHub generates:

   ```sh
   gh release create vX.Y.Z --target main --title "Igata X.Y.Z" --notes-file notes.md --generate-notes
   ```
