# Build on Windows

Prerequisites: Windows x64, .NET 8 SDK, MSYS2 UCRT64 GCC, and Inno Setup 6 or 7. Protected builds may additionally require Obfuscar as described by the source kit.

1. Extract the **Best 3 GitHub Setup Build Kit** into a fresh folder.
2. Configure `github-update.json` with repository `mohamedsiam2-ai/STOP-DJVU-Repair-Files` and the **actual** application version.
3. Run `BUILD-WINDOWS.bat` to compile the native and WPF components.
4. Run `BUILD-SETUP.bat` to create the installer under `installer-output/`.
5. Test on a separate Windows machine, including RAW, JPEG, video, batch, history, and updater checks.

Do not publish a release if compilation or regression tests fail. Keep the last known-good build as a rollback option.
