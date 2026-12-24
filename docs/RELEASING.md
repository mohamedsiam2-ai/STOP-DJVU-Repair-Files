# Release checklist

1. Confirm the exact version in the application, `github-update.json`, setup filename, and release tag.
2. Compile on Windows using `BUILD-SETUP.bat`.
3. Run regression tests on a separate installation; preserve the known-good version.
4. Generate a SHA-256 checksum: `Get-FileHash .\installer-output\Your-Setup.exe -Algorithm SHA256`.
5. Commit documentation to the repository (do not commit installer binaries into Git history).
6. Create a GitHub Release tagged `vX.Y.Z`, attach the tested installer and checksum, and publish it.
7. Test **Check Updates** from an older installed version.

The updater compares published release versions; a GitHub source-code commit alone does not publish an update.
