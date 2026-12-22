# DocuText Converter

A small Python desktop app that extracts plain text from PDF, DOCX, RTF, HTML, XML, ODT, Apple Pages and image files, for anyone who needs the text without the formatting.

[![License](https://img.shields.io/github/license/kubaam/DocuText-Converter)](LICENSE)
[![Stars](https://img.shields.io/github/stars/kubaam/DocuText-Converter)](https://github.com/kubaam/DocuText-Converter/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/kubaam/DocuText-Converter)](https://github.com/kubaam/DocuText-Converter/commits/main)

## Quick start

You need [Python 3](https://www.python.org/downloads/) with `tkinter` (included in the python.org installers; on Debian/Ubuntu run `sudo apt-get install python3-tk`).

```bash
git clone https://github.com/kubaam/DocuText-Converter.git
cd DocuText-Converter
python gui_converter.py
```

On Windows you can double-click `run.bat` instead.

The first start takes longer: the script installs any missing Python packages with `pip` before the window opens. To install them yourself first, for example in a virtual environment:

```bash
pip install pdfminer.six docx2txt beautifulsoup4 lxml striprtf odfpy pytesseract Pillow
```

### Optional: Tesseract for images

Reading text from images (OCR) also needs the Tesseract program on your `PATH`. Everything else works without it.

| System | Install |
| --- | --- |
| Windows | [Installer from UB Mannheim](https://github.com/UB-Mannheim/tesseract/wiki), then add its folder to `PATH` |
| macOS | `brew install tesseract` |
| Debian/Ubuntu | `sudo apt-get install tesseract-ocr` |

## Usage

1. Click **Select File** and pick a document or image.
2. Read the extracted text in the window.
3. Click **Save Text** to write it to a UTF-8 `.txt` file.

## Supported formats

| Format | Extensions | Read with |
| --- | --- | --- |
| PDF | `.pdf` | pdfminer.six |
| Word | `.docx` | docx2txt |
| Rich Text | `.rtf` | striprtf |
| HTML | `.html`, `.htm` | BeautifulSoup |
| XML | `.xml` | BeautifulSoup |
| OpenDocument Text | `.odt` | odfpy |
| Apple Pages | `.pages` | embedded `index.xml` or preview PDF |
| Images | `.jpg`, `.jpeg`, `.png`, `.tif`, `.tiff`, `.bmp`, `.gif` | Tesseract OCR |

## How it works

The app picks a converter from the file extension or MIME type and extracts the text on your computer. It then tidies the result: tabs and repeated spaces become one space, runs of blank lines become one, and long lines wrap at 80 characters.

## Limits

- One file at a time. There is no batch mode or command line.
- The tidying step cannot be turned off, so column layouts and code indentation are lost.
- Scanned PDFs without a text layer give little or no text. OCR runs on image files only.
- OCR uses Tesseract's default language.
- `.odt` output covers paragraphs only. Headings and text inside styled spans can be missing.
- `.pages` support is best effort. Files with neither an `index.xml` nor a preview PDF cannot be read.
- The window does not respond while a large file is converting.

## Troubleshooting

**"Image OCR failed" or Tesseract not found**
Install Tesseract, make sure `tesseract --version` works in a new terminal, then restart the app.

**"not installed or failed to import"**
The automatic `pip` install failed. Run the `pip install` command above and read its error.

**How do I convert an old `.doc` file?**
The binary `.doc` format is not supported. Save it as `.docx` in Word or LibreOffice first.

**`No module named tkinter`**
Install your system's Tk package, for example `python3-tk` on Debian/Ubuntu.

## Contributing

[Issues](https://github.com/kubaam/DocuText-Converter/issues) and pull requests are welcome.

## License

[MIT](LICENSE)
