# Troubleshooting

- **`Native\reference_decoder.c` not found:** Re-extract the complete source kit; confirm the `Native` directory is present next to the build script.
- **CS0104 ambiguous MessageBox:** Use the corrected Best 3 GitHub build kit, which qualifies WPF `System.Windows.MessageBox` references.
- **Missing `github-update.json`:** Place the JSON beside the executable, or use a build that publishes it automatically.
- **Repository not configured:** Set `Repository` to `mohamedsiam2-ai/STOP-DJVU-Repair-Files` and set `CurrentVersion` to the installed version.
- **No update found:** Confirm a newer, non-draft GitHub Release exists and contains a downloadable setup EXE or ZIP.
- **`cannot-decode(custom-huffman-or-unknown-layout)`:** The JPEG data could not be decoded using available tables/layouts. This is not fixed merely by installing a new header; keep the original and diagnostics.

Report bugs without publishing private source files or personal photos.
