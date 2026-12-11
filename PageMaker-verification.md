# Verify a PMD before submitting it

A structurally valid PMD is not the same as a file opened successfully in Adobe PageMaker 7. Use the same Windows/PageMaker setup that will receive the file.

1. Download the engine's [sample pack from Releases](https://github.com/gulshanhex/pmdconverter/releases/tag/v1.3.0), or generate a fresh PMD from a small, non-confidential input.
2. Copy the PMD to an empty local folder on Windows, without the original PDF or images. In PageMaker 7 use **File → Open**, not **Place**, and select the PMD.
3. Confirm the page opens, the artwork remains visible without the original assets, and **Document Setup** shows the intended page size. For a front/back design, check both files.
4. Record the exact converter version, Windows/PageMaker version, input type and any error code. Test a fresh export from the build you intend to use; passing a packaged sample does not certify every conversion.

Each exported PMD page contains flattened artwork. Open the Studio project backup—not the PMD—to edit individual layers.

## What the project has tested

Mac and Windows CLI conversion, CI, browser downloads and container checks have evidence; Android CLI coverage is from a Termux emulator. Physical Android installation and native opening in PageMaker 7 are not claimed. See the [verification record](https://github.com/gulshanhex/pmdconverter/blob/main/docs/verification.md) for exact scope.

[Report an engine issue](https://github.com/gulshanhex/pmdconverter/issues) with a synthetic sample and the exact error; do not attach private documents.
