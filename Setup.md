# Setup

## Node toolbox

Install Node 24.22.3+, npm and Git. Clone the repository, run `node scripts/setup.mjs`, then `npm run cli`. To register both aliases, run `npm install --global . --foreground-scripts`. Use `pmdconverter doctor` to check the installation.

Windows users can run `install.cmd` from a checkout or use `install.ps1`. macOS/Linux users can use `install.sh`. Installers show progress and stop on errors. Existing non-Git install destinations are preserved.

## Native Python

Create a virtual environment and run `python -m pip install ./python` from a source checkout, or install the wheel from Releases. Pillow decodes images; pypdfium2 renders PDFs. This path does not require Node, npm or a JS subprocess. Platform wheels are required for PDFium; Android support is not assumed.

## Offline workspace

After installation, run `pmdconverter web --no-open`. Open its printed loopback URL in a modern browser. PDF, image, Word and Studio assets are bundled; no Astro installation is needed on the user's machine. Keep the server/port stable to retain the same draft origin. The hosted PWA separately requires online verification for conversion/export.

[Installation details](https://github.com/gulshanhex/pmdconverter/blob/main/docs/installation.md) · [Termux notes](https://github.com/gulshanhex/pmdconverter/blob/main/docs/termux.md) · [[Usage]]
