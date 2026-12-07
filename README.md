# Document to Markdown / JATS XML Converter

A Python GUI application that converts multiple document formats into clean **Markdown** (`.md`) files or into **JATS XML** (`.xml`) journal articles following ANSI/NISO **Z39.96** (Journal Article Tag Suite). Designed with a modern user interface (CustomTkinter, dark theme) and built to handle batch conversions effortlessly.

## ✨ Features

- **Batch Conversion:** Select and convert multiple files simultaneously.
- **Two Output Formats:** Pick the output in the interface — **Markdown (`.md`)** or **JATS XML (`.xml`)**. The file queue, progress bar, destination folder and final summary all follow the selected format, and switching formats re-arms the queue so the same documents can be converted both ways.
- **Multi-Format Support:** Compatible with:
  - Microsoft Word (`.docx`, `.doc`, `.docm`)
  - PDF (`.pdf`)
  - OpenDocument (`.odt`, `.ods`, `.odp`)
  - Rich Text Format (`.rtf`)
- **Scanned PDFs (OCR):** PDFs without a text layer are read with the OCR engine built into Windows — no extra installation, nothing added to the executable.
- **Modern GUI:** Clean, dark-mode graphical user interface built with `CustomTkinter`, with **drag and drop**, a **"don't overwrite existing files"** switch, and a queue that survives closing the window (files, destination, format, the overwrite setting and which files were already converted all come back on the next run).
- **Command line:** when you pass files, the same script converts from the terminal and exits — for scripts and batch jobs.
- **Never an empty file:** if a document yields no text (or the destination cannot be written), the file is refused with an explanation and **nothing is created** — in both outputs.
- **Auto Dependency Management:** Automatically installs missing Python packages on the first run.
- **Custom Output Directory:** Choose to save the generated files in the same directory as the source files or a custom folder.

## 🧪 JATS XML output (ANSI/NISO Z39.96)

Choosing **JATS XML** produces a journal-article XML for the JATS *Journal Archiving and Interchange* DTD, version **1.4**, announced with the standard declaration:

```xml
<!DOCTYPE article PUBLIC "-//NLM//DTD JATS (Z39.96) Journal Archiving and Interchange DTD v1.4 20241031//EN"
  "https://jats.nlm.nih.gov/archiving/1.4/JATS-archivearticle1-4.dtd">
```

Document structure is mapped to JATS elements as follows:

| Document content | JATS output |
| --- | --- |
| Article title | `front/article-meta/title-group/article-title` |
| "Resumo" / "Abstract" / "Resumen" section | `abstract` (first one) and `trans-abstract` (the following ones), with `xml:lang` inferred from the heading |
| "Palavras-chave:" / "Keywords:" / "Palabras clave:" | `kwd-group` with one `kwd` per keyword, with `xml:lang` |
| Headings / subheadings | nested `sec` with `title` |
| Paragraphs | `p` |
| Bulleted and ordered lists | `list list-type="bullet|order"` with `list-item` (nested lists preserved) |
| Tables | `table-wrap` with `label`, `table`, `thead`/`tbody`, `tr`, `th`/`td` |
| "Referências" / "References" section | `back/ref-list/ref/mixed-citation` |
| Bold, italic, superscript, subscript, monospace, underline, hyperlinks | `bold`, `italic`, `sup`, `sub`, `monospace`, `underline`, `ext-link` |
| Conversion provenance | `custom-meta-group` (source file, tool/version, DTD version, date) |

The generated XML is well-formed and **validates against the official JATS Journal Archiving 1.4 DTD**. No extra dependency is required for JATS output — it is produced by the same libraries already used for Markdown.

### JATS limitations

- **No contributors:** authors, affiliations and funding are not parsed, so `contrib-group` and `journal-meta` are not generated. Add them manually if the target journal requires them.
- **No figures:** images are ignored, exactly as in the Markdown output.
- **References stay textual:** each reference becomes a `mixed-citation` holding the original text rather than a structured `element-citation`.
- **Tables:** header cells are only produced when the source marks a header row; otherwise all rows go into `tbody`.
- **Heuristics:** Word documents that use direct formatting instead of heading styles rely on paragraph heuristics (a whole paragraph in bold, section numbering, or well-known section names). In PDFs, paragraph breaks are inferred from the vertical spacing between lines; two-column pages are detected and read column by column, but layouts with no structural clue (text boxes, overlapping blocks) still fall back to plain reading order.
- **Article title:** when the first blocks look like section headings (for example `1. Introduction`, `Abstract`), the file name is used as `article-title` instead.
- **Scanned PDFs:** same behaviour as the Markdown output — a PDF without a text layer goes through OCR; if the engine is unavailable or the scan yields no text, the file is refused with an OCR hint and no `.xml` is written.

## 🔍 Scanned PDFs (automatic OCR)

When a PDF has no text layer (pages that are only images, or text converted to outlines), each page is rendered at ~200 dpi and read with the **OCR engine built into Windows** (`Windows.Media.Ocr`). There is nothing to install — the engine ships with Windows — and the executable does not grow, because no OCR binary or model is bundled.

- **Language:** tries `pt-BR` first, then `en-US`, then whatever language the Windows profile has.
- **Speed:** roughly 1 s per page (the 11-page decree takes ~12 s for the whole document).
- **Layout:** paragraph breaks are rebuilt from the vertical spacing of the recognised lines, and pages stay separated by `---` in Markdown, exactly as in text PDFs.
- **When OCR cannot run:** if the engine is missing (non-Windows) or the scan yields no text, the file is rejected with the OCR hint and **nothing is written** — never an empty file.

The recognised text keeps whatever the scan itself carries, including the page header/footer (for example a print timestamp), because that is part of the image.

## ⚠️ Limitations (Markdown)

- **No Image Extraction:** Images present in the original documents are ignored and will **not** be extracted or saved. This is an intentional design choice to prevent the generation of massive Markdown files bloated with inline base64 strings.
- **Complex Layouts:** PDF tables drawn with ruling lines come out as Markdown tables, and two-column pages are read column by column. Layouts with no structural clue at all (text boxes, overlapping blocks, tables without lines) still fall back to plain reading order.
- **Legacy `.doc`:** the old binary Word format is converted through LibreOffice (`soffice`) when it is installed; without it the file is refused with an explanation, because the reader used for `.docx` cannot open it.
- **Scanned PDFs (OCR):** a PDF without a text layer is converted by OCR (see the section above); the result depends on the scan quality. If the Windows OCR engine is unavailable or the scan is too poor to read, the file is rejected with a message pointing to OCRmyPDF and nothing is written for it. The structural check (page `/Font` resources) still decides the path first, in milliseconds.
- **Styling:** Advanced text stylings (fonts, colors, precise alignments) are stripped in favor of standard semantic Markdown headers and lists.

## 🚀 How to Run

1. Make sure you have **Python 3.14+** installed.
2. Run the script from the terminal:
   ```bash
   python word_to_markdown.py
   ```
3. Select the documents, choose the output format (**Markdown** or **JATS XML**) and press **Converter todos**.

*(Alternatively, you can rename the file to `word_to_markdown.pyw` on Windows to run it without the background terminal window).*

### Linha de comando (CLI)

Sem argumentos o script abre a interface; com arquivos, converte e sai:

```bash
# Markdown na mesma pasta dos originais
python word_to_markdown.py relatorio.docx

# JATS XML em outra pasta, com data fixa (saída reproduzível)
python word_to_markdown.py --to jats --out saida --date 2025-06-01 relatorio.docx

# Vários arquivos, sem sobrescrever o que já existe
python word_to_markdown.py --no-overwrite *.docx *.pdf
```

| Opção | Efeito |
| --- | --- |
| `-t, --to md\|jats` | formato de saída (padrão: `md`) |
| `-o, --out PASTA` | diretório de destino (criado se não existir) |
| `--no-ocr` | não aplica OCR em PDF digitalizado |
| `--no-overwrite` | grava `nome (1).md` quando o destino já existe |
| `--date AAAA-MM-DD` | data gravada no JATS; sem ela vale `SOURCE_DATE_EPOCH`, depois o dia atual |
| `--list-formats` | lista as extensões aceitas |
| `-q, --quiet` | não imprime o progresso |
| `--version` | mostra a versão |

Códigos de saída: `0` tudo convertido, `1` pelo menos um arquivo falhou (o motivo vai para o `stderr`) e `2` erro de uso. O módulo `jats_converter.py` tem a mesma CLI, restrita ao JATS:

```bash
python jats_converter.py --out saida --date 2025-06-01 relatorio.docx
```

### Executável (Windows)

Os executáveis de distribuição são gerados com **PyInstaller** a partir do mesmo código, sem console e com o ícone `icone.ico`, em duas variantes. Ambas rodam sem Python instalado e trazem todas as dependências embutidas. O título da janela mostra a versão em execução (`Documento → Markdown Converter v1.6.2`), para não haver dúvida sobre qual binário está aberto.

#### onefile — um único arquivo `.exe`

```bash
python -m PyInstaller --noconfirm --clean --onefile --windowed --icon icone.ico \
  --exclude-module scipy --exclude-module numpy \
  --exclude-module psutil --exclude-module yaml \
  --collect-all tkinterdnd2 \
  --name word_to_markdown1.6.2 word_to_markdown.py
```

Artefato: `dist/word_to_markdown1.6.2.exe` — **56,9 MB** (56.858.889 bytes), um arquivo só, fácil de copiar. A cada abertura ele descompacta o conteúdo no `%TEMP%`, o que custa tempo: com este mesmo empacotamento, **9,0–19,7 s** até a janela aparecer (3 aberturas medidas na 1.5.0). Os ~1,4 MB a mais em relação à 1.5.0 são o `tkinterdnd2` (arrastar e soltar), com os binários `tkdnd` de cada sistema.

#### onedir — pasta com `_internal`

```bash
python -m PyInstaller --noconfirm --clean --onedir --windowed --icon icone.ico \
  --exclude-module scipy --exclude-module numpy \
  --exclude-module psutil --exclude-module yaml \
  --collect-all tkinterdnd2 \
  --name word_to_markdown1.6.2_onedir word_to_markdown.py
```

Artefato: a pasta `dist/word_to_markdown1.6.2_onedir/` — **105,2 MB** (105.166.165 bytes, 1.039 arquivos), com `word_to_markdown1.6.2_onedir.exe` e a subpasta `_internal`. É distribuída comprimida como `dist/word_to_markdown1.6.2_onedir.rar` (**49,0 MB** / 48.989.177 bytes): extraia e execute o `.exe` **de dentro da pasta**, sem separá-lo do `_internal`. Como nada é descompactado na abertura, a janela aparece em **1,9–3,3 s** no mesmo teste.

O `.spec` de cada variante (`word_to_markdown1.6.2.spec` e `word_to_markdown1.6.2_onedir.spec`) fica versionado junto do código, para reproduzir exatamente o mesmo empacotamento.

Os `--exclude-module` não são cosméticos: se o Python onde o build roda tiver `scipy`/`numpy` instalados, o PyInstaller os arrasta para dentro do executável mesmo sem o aplicativo usá-los, e o binário quase dobra de tamanho (na 1.4.x, 55 MB viravam 95 MB). Os dois `.spec` já trazem esses `excludes`.

### Reusing the JATS engine in another project

The JATS engine also ships as a standalone module with no GUI and no dependency on the rest of this application: [`jats_converter.py`](jats_converter.py).

```python
from jats_converter import convert_to_jats

convert_to_jats("artigo.docx")                 # writes artigo.xml next to the original
convert_to_jats("artigo.docx", "saida")        # writes saida/artigo.xml
```

Copy that single file into the target project and install only the extraction libraries:

```bash
pip install mammoth markdownify beautifulsoup4 pdfplumber odfpy striprtf
```

The application imports **all** of its conversion code from this module (v1.6.2), so the two can no longer drift apart: for the same input they produce byte-identical XML. Useful options:

```python
convert_to_jats("arquivo.docx", out_dir, conversion_date="2025-06-01")  # data fixa = saída reproduzível
convert_to_jats("arquivo.docx", out_dir, overwrite=False)              # grava 'arquivo (1).xml'
convert_to_jats("escaneado.pdf", out_dir, ocr=False)                  # sem OCR
```

The `conversion-tool` entry in `<custom-meta-group>` keeps recording `word_to_markdown.py v1.6.2`; edit that one line of the module if you prefer your own tool name.

## 📦 Dependencies

If you prefer to install dependencies manually beforehand, run:
```bash
pip install mammoth markdownify pdfplumber odfpy striprtf beautifulsoup4 customtkinter tkinterdnd2
```

`tkinterdnd2` is optional: it only enables drag and drop in the window (the interface works without it). The JATS engine itself needs only `mammoth`, `markdownify`, `beautifulsoup4`, `pdfplumber` and `odfpy`.

## 📝 Changelog

### [1.6.2]
- **Fix:** a restored queue forgot what had already been converted. `estado.json` kept the paths, destination, format and overwrite setting, but the per-file states (`✅` done, `❌` error) lived only in memory, so every file came back as `⏳ waiting` on the next run and the list looked unconverted. Each file's state is now saved together with the output format it was obtained in, and the restored queue shows the same icons. The state is written **at the end of every batch** as well as on close, so the queue is already marked as converted even if the window is closed abruptly. Switching the output format still re-arms the whole queue, so the same documents can be produced as `.md` and `.xml`.
- **Verified** with a real GUI `mainloop` and an isolated `%APPDATA%`: session 1 converts `1120.docx` and saves `"estado": "ok"` / `"formato": "Markdown"`; session 2 reopens with the file `✅`, nothing pending, and back to `⏳` after switching to JATS XML.

### [1.6.1]
- **Fix:** running the compiled `.exe` from the command line crashed with `UnicodeEncodeError: 'charmap' codec can't encode character '\u2705'` **after** the file had already been written (a windowed build has no UTF-8 console, so `print("✅ … → …")` failed and the process exited with 1). CLI output is now plain ASCII (`OK arquivo -> destino`, `ERRO arquivo: motivo`) and falls back to ASCII when the code page cannot represent the text; when there is no console at all, nothing is printed and the conversion continues.
- **One engine.** The application now imports its conversion code from `jats_converter.py` instead of keeping a copy: ~69 duplicated definitions (~1,200 lines) were removed, so app and module can no longer produce different results.
- **Command line:** passing files converts and exits (`--to md|jats`, `--out`, `--no-ocr`, `--no-overwrite`, `--date`, `--list-formats`, `--version`, exit codes 0/1/2); no arguments still opens the window.
- **GUI:** drag and drop, a "don't overwrite existing files" switch (writes `nome (1).md`), a queue that is restored on the next run (`%APPDATA%\WordToMarkdown\estado.json`), and an "About" box showing versions and whether OCR and drag and drop are available.
- **`.ods` and `.odp` really convert:** a spreadsheet becomes a Markdown table per sheet (and `table-wrap` in JATS), a presentation becomes one heading and body per slide. Both used to crash with `AttributeError: 'OpenDocument' object has no attribute 'text'`.
- **Legacy `.doc`** goes through LibreOffice when installed; otherwise it is refused with an explanation instead of `BadZipFile`.
- **Empty output is never written:** a document that yields no text, or a destination that cannot be written, produces a clear message and no file (both outputs).
- **Reproducible JATS:** `conversion_date` / `--date` / `SOURCE_DATE_EPOCH` fix the `conversion-date`, so the same input gives the same bytes.
- **PDF fidelity:** tables drawn with ruling lines become real tables (no duplicated cell text) and two-column pages are read column by column; numbered lists in plain text are recognised.
- **Encoding:** RTF honours its `\ansicpg` (cp1252, UTF-8, …), and a missing destination folder now reports the folder instead of blaming a locked file.
- Verified: `1120.docx` still byte-identical (71,330 B); the scanned decree converts through OCR (33,056 B Markdown, 36,819 B XML); `.ods`, `.odp`, legacy `.doc`, empty spreadsheet, table/column PDFs, cp1252/UTF-8 RTF, `--date` and the real GUI were exercised.

### [1.5.0]
- **Scanned PDFs are converted instead of refused.** When a PDF has no text layer, each page is rendered at ~200 dpi (`pypdfium2`, already a `pdfplumber` dependency) and read with the OCR engine built into Windows (`Windows.Media.Ocr`): nothing to install, nothing added to the executable. The 11-page `Decreto nº 12.651-2025.pdf` now produces 33,056 bytes of Markdown in ~12 s, where the old binary wrote a 0-byte file.
- Paragraph breaks are rebuilt from the vertical spacing of the recognised lines, and the JATS output stays byte-identical between the application and `jats_converter.py`.
- If the OCR engine is unavailable or the scan yields no text, the file is refused with the OCR hint and **no file is written**.

### [1.4.2]
- **The empty `.md` came from an old binary, not from the current code.** `Decreto nº 12.651-2025.pdf` has 11 image-only pages (3,998,552 bytes, no `/Font` anywhere). The 1.4.0 executable spent ~53 s extracting it and then reported success while writing a **0-byte** `.md` — the text-layer check that refuses such files only exists since 1.4.1. Extracting the script embedded in each `.exe` proved it: `word_to_markdown1.4.0.exe` (88,092 bytes) contains neither `_pdf_has_text_layer` nor `PdfWithoutTextError`, while the 1.4.1/1.4.2 builds (92,486/92,629 bytes) contain both.
- **The window title now shows the running version** (`… v1.4.2`, and the same for JATS), so a stale executable can no longer go unnoticed.
- Verified in the real GUI: the scanned PDF is marked ❌ in 0.98 s (Markdown) and 0.19 s (JATS), the "Concluído com erros" dialog shows the OCR hint and **no output file is created**. Regression: `1120.docx` → Markdown byte-identical (71,330 B); `.odt`, `.pdf` and `.rtf` produce XML identical to `jats_converter.py` (4/4).

### [1.4.1]
- **Fix:** a PDF without a text layer (scanned pages, or text converted to outlines) used to keep the app busy for ~87 s and then produce an almost empty document. The text layer is now checked up front from the page `/Font` resources (including inheritance from the `/Pages` node and `Form XObject` forms), so the file is rejected in ~0.01 s with an OCR hint and no output file. Applies to Markdown, JATS and the standalone module.
- PDFs that declare fonts inside a `Form XObject` keep converting — the check descends into the forms instead of rejecting them.
- **Smaller executable:** the build no longer bundles `scipy`/`numpy` that PyInstaller picked up from the build machine (95.4 MB → 55.4 MB), and the `.spec` records those excludes.
- **Two executables:** the release now ships the onefile `.exe` (55.4 MB) and a **onedir** build (101.9 MB folder, distributed as a 47.6 MB `.rar`). The onedir window opens in ~2–3 s instead of ~9–20 s because nothing is unpacked into `%TEMP%` on launch.

### [1.4.0]
- **New output format:** documents can now be converted to **JATS XML 1.4** (Journal Article Tag Suite, ANSI/NISO Z39.96) besides Markdown.
- **Format selector** in the interface (Markdown / JATS XML): queue, progress, destination folder, status icons and final summary follow the chosen format; switching formats re-arms the queue.
- JATS structure generated: `front` with `article-title`, `abstract`/`trans-abstract` and `kwd-group`; `body` with nested `sec`, paragraphs, lists and tables; `back` with `ref-list`/`mixed-citation`; plus a `custom-meta-group` recording the conversion.
- Article title, abstract, keywords and references are detected automatically, including in Word files that use direct formatting (bold paragraphs, section numbering) instead of heading styles.
- Inline formatting (bold, italic, superscript, subscript, monospace, underline, links) is preserved.
- PDF paragraphs are inferred from the vertical spacing between lines.
- The Markdown output is unchanged and byte-for-byte identical to the previous release.

### [1.3.0]
- New modern, minimal and dark interface built with `CustomTkinter`.

### [1.2.2]
- **Improvement:** Base64 image removal now happens directly in the HTML (via **BeautifulSoup**) before `markdownify` processes it, ensuring images are stripped regardless of library version. The post-processing regex is kept as a second line of defense.
- `beautifulsoup4` added as a required dependency.

### [1.2.1]
- **Fix:** Removed base64 image extraction from Word (`.docx`) conversions to prevent the creation of unmanageably large markdown files. Ensures consistency with other format converters which also extract text only.

### [1.2.0]
- Initial stable release featuring the GUI, multi-format support, and automatic dependency installation.
