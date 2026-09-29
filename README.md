# Forti-Word-to-Markdown
Small windows app that convert popular documents files to markdown.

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
2. Run the executable file:
   word_to_markdown1.2.1.exe

## 📦 Dependencies
If you prefer to install dependencies manually beforehand, run:
```bash
pip install mammoth markdownify pdfplumber odfpy striprtf
```

## 📝 Changelog

### [1.2.1]
- **Fix:** Removed base64 image extraction from Word (`.docx`) conversions to prevent the creation of unmanageably large markdown files. Ensures consistency with other format converters which also extract text only.

### [1.2.0]
- Initial stable release featuring the GUI, multi-format support, and automatic dependency installation.
