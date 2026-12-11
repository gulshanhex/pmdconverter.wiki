# Native Python: PDF and image to PMD

Use this route when you want scripted conversion without Node.js or a browser. The distribution is `pmd-converter-bridge`; the Python import and CLI module are both `pmd_converter`. Pillow and PDFium handle the input locally.

## Install and run

Create a virtual environment, download the Python wheel attached to the [engine release](https://github.com/gulshanhex/pmdconverter/releases/tag/v1.3.0), and install from the folder containing the wheel:

```bash
python -m pip install ./pmd_converter_bridge-1.3.0-py3-none-any.whl
python -m pmd_converter --help
python -m pmd_converter photo.png --output photo.pmd
python -m pmd_converter book.pdf --output pages.zip
```

```python
from pmd_converter import convert_image, convert_pdf

convert_image("photo.png", "photo.pmd")
convert_pdf("book.pdf", "pages.zip", pages="1,3-5", dpi=120)
```

This package does not provide a Word renderer. Use [the browser Word tool](https://pmdconverter-site.joanyadams3.workers.dev/word-doc-and-docx-to-pagemaker-7-pmd-converter/) or export a PDF from Word first. Compatible Pillow/PDFium wheels are needed for your platform; native Android Python is not verified. Use [Termux instructions](https://github.com/gulshanhex/pmdconverter/blob/main/docs/termux.md) for the separate Node-based path.

[Full Python API and source tests](https://github.com/gulshanhex/pmdconverter/blob/main/python/README.md) · [Verify output](PageMaker-verification)
