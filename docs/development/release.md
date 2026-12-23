# Release

A release of Igata is a GitHub release, which creates its tag.

1. Choose the version. While Igata is at 0.x, raise the minor number
   when the release adds, removes, renumbers or changes the meaning of a
   requirement, recommendation or technique. Raise the patch number for
   any other change.
2. In one change, complete the changelog's record of the changes since
   the last release, then put them under the release's version and date.
   Merging this change is the decision to make the release.
3. As soon as that change is merged, create the release from main. Its
   notes are the release's section of the changelog, saved as
   `notes.md`, followed by the list of pull requests that GitHub
   generates:

   ```sh
   gh release create vX.Y.Z --target main --title "Igata X.Y.Z" --notes-file notes.md --generate-notes
   ```

Publishing the release publishes the documentation site.
