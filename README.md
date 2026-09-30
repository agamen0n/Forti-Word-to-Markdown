# Document to Markdown Converter

A Python GUI application that converts multiple document formats into clean Markdown (`.md`) files. Designed with a modern user interface (Catppuccin Mocha theme) and built to handle batch conversions effortlessly.

## ✨ Features

- **Batch Conversion:** Select and convert multiple files simultaneously.
- **Multi-Format Support:** Compatible with:
  - Microsoft Word (`.docx`, `.doc`, `.docm`)
  - PDF (`.pdf`)
  - OpenDocument (`.odt`, `.ods`, `.odp`)
  - Rich Text Format (`.rtf`)
- **Modern GUI:** Clean, dark-mode graphical user interface built with `tkinter`.
- **Auto Dependency Management:** Automatically installs missing Python packages on the first run.
- **Custom Output Directory:** Choose to save the generated `.md` files in the same directory as the source files or a custom folder.

## ⚠️ Limitations

- **No Image Extraction:** Images present in the original documents are ignored and will **not** be extracted or saved. This is an intentional design choice to prevent the generation of massive Markdown files bloated with inline base64 strings.
- **Complex Layouts:** Highly complex layouts (e.g., multi-column PDFs, advanced tables) may lose some of their structural formatting when converted to plain Markdown text.
- **Styling:** Advanced text stylings (fonts, colors, precise alignments) are stripped in favor of standard semantic Markdown headers and lists.

## 🚀 How to Run

1. Make sure you have **Python 3.14+** installed.
2. Run the script from the terminal:
   ```bash
   python word_to_markdown.py
   ```
*(Alternatively, you can rename the file to `word_to_markdown.pyw` on Windows to run it without the background terminal window, or compile it to an executable using PyInstaller).*

## 📦 Dependencies
If you prefer to install dependencies manually beforehand, run:
```bash
pip install mammoth markdownify pdfplumber odfpy striprtf beautifulsoup4
```

## 📝 Changelog

### [1.2.2]
- **Improvement:** Base64 image removal now happens directly in the HTML (via **BeautifulSoup**) before `markdownify` processes it, ensuring images are stripped regardless of library version. The post-processing regex is kept as a second line of defense.
- `beautifulsoup4` added as a required dependency.

### [1.2.1]
- **Fix:** Removed base64 image extraction from Word (`.docx`) conversions to prevent the creation of unmanageably large markdown files. Ensures consistency with other format converters which also extract text only.

### [1.2.0]
- Initial stable release featuring the GUI, multi-format support, and automatic dependency installation.
