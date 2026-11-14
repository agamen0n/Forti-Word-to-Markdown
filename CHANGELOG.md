# Changelog — Word to Markdown Converter

Todas as mudanças relevantes deste projeto serão documentadas aqui.
Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/).
Este projeto segue [Versionamento Semântico](https://semver.org/lang/pt-BR/) — `MAJOR.MINOR.PATCH`.

---

## [1.4.2] — 2026-11-14

### Corrigido
- **O `.md` vazio não vinha do código atual: vinha de um binário antigo.** Ao converter `Decreto nº 12.651-2025.pdf` (11 páginas, 3.998.552 bytes, só imagem, sem `/Font`), a janela ficava ~53 s ocupada e depois anunciava conversão concluída gravando um `.md` de **0 byte**. Isso é exatamente o comportamento da 1.4.0, que não tem a verificação de camada de texto introduzida na 1.4.1. Confirmei extraindo o script embutido em cada `.exe`: o `word_to_markdown1.4.0.exe` (88.092 bytes) não contém `_pdf_has_text_layer`, `PdfWithoutTextError` nem a mensagem de OCR; os binários 1.4.1 e 1.4.2 (92.486 e 92.629 bytes) contêm as três.
- Para que essa confusão não se repita, o **título da janela passou a mostrar a versão**: `Documento → Markdown Converter v1.4.2` e `Documento → JATS XML Converter v1.4.2` (antes nada identificava qual binário estava aberto).

### Verificado
- GUI real (`mainloop`) contra o Decreto, em Markdown e JATS: arquivo marcado ❌ em **0,98 s** e **0,19 s**, diálogo "Concluído com erros" com a mensagem de OCR e **nenhum arquivo criado** no destino.
- Regressão nos formatos que funcionam: `1120.docx` → Markdown **byte a byte idêntico** à referência (71.330 B); `.odt`, `.pdf` e `.rtf` convertidos nas duas saídas, com XML **idêntico entre aplicativo e `jats_converter.py`** (4/4) e bem formado.
- PDF com camada de texto (fixture com `/Font`) continua convertendo — a checagem estrutural não recusa PDF válido.

### Distribuição
- `dist/word_to_markdown1.4.2.exe` — **55,4 MB** (55.390.742 bytes), onefile, com `.spec` versionado.
- `dist/word_to_markdown1.4.2_onedir/` — **101,9 MB** (101.898.493 bytes, 907 arquivos), publicada como `word_to_markdown1.4.2_onedir.rar` (**47,6 MB** / 47.555.579 bytes), com `.spec` próprio.
- Ambos com `--windowed --icon icone.ico` e `--exclude-module scipy numpy psutil yaml`; abrem com o título terminando em `v1.4.2`, e o script congelado contém a verificação de camada de texto.

---

## [1.4.1] — 2026-10-28

### Corrigido
- **PDF digitalizado travava o aplicativo.** `Decreto nº 12.651-2025.pdf` (10 páginas, só imagem, sem camada de texto) ficava ~87 s em CPU no `pdfminer` — a janela parava de responder — e terminava com um documento praticamente vazio. Agora a camada de texto é verificada **antes** de extrair, pelos recursos das páginas (`/Font`, incluindo herança do nó `/Pages` e formulários `Form XObject` desenhados pela página): o arquivo é recusado em ~0,01 s com o motivo e a sugestão de OCR.
- O mesmo tratamento vale para as duas saídas (Markdown e JATS) e para o módulo independente `jats_converter.py`.
- Um PDF que declare fontes em `Form XObject` (sem `/Font` nos recursos da página) continua convertendo — a checagem desce nos formulários, em vez de recusá-lo por engano.

### Distribuição
- Executável Windows `word_to_markdown1.4.1.exe` recompilado com **PyInstaller** (`--onefile --windowed --icon icone.ico`), com todas as dependências embutidas; `.spec` versionado junto.
- Tamanho **55,4 MB** (55.389.644 bytes) — menor que os **61,7 MB** (61.742.253 bytes) da 1.4.0. A primeira compilação desta versão saiu com **95,4 MB** (95.406.990 bytes) porque o PyInstaller embutiu o `scipy` (~50 MB) e o `numpy` instalados na máquina de build, embora o aplicativo não os importe em nenhum caminho (nem na conversão, nem na GUI). O build agora usa `--exclude-module scipy --exclude-module numpy --exclude-module psutil --exclude-module yaml` (registrado no `.spec`) e o binário resultante foi verificado nos quatro formatos, nos dois formatos de saída, e no PDF digitalizado.
- Versão do módulo independente `jats_converter.py` alinhada com a do aplicativo (1.4.1), para a saída continuar idêntica byte a byte entre os dois.
- Nova variante de distribuição em **onedir** (`--onedir --windowed --icon icone.ico`, mesmas exclusões): pasta `word_to_markdown1.4.1_onedir/` com `word_to_markdown1.4.1_onedir.exe` + `_internal`, **101,9 MB** (101.898.415 bytes, 907 arquivos), publicada como `word_to_markdown1.4.1_onedir.rar` (**47,6 MB** / 47.556.102 bytes). O `.spec` correspondente (`word_to_markdown1.4.1_onedir.spec`) também fica versionado.
- Ganho medido com a variante onedir: a janela abre em **1,9–3,3 s**, contra **9,0–19,7 s** do onefile (3 aberturas de cada, nesta máquina) — o onefile descompacta o conteúdo no `%TEMP%` a cada execução.
- Verificado no bundle onedir: binário congelado gerado com o mesmo `Analysis` recusou o PDF digitalizado em 0,04–0,36 s e converteu os quatro formatos nos dois formatos de saída, com o Markdown do `1120.docx` byte a byte idêntico (71.330 B); a pasta extraída do `.rar` abre a janela normalmente a partir de outro diretório.

---

## [1.4.0] — 2026-10-15

### Adicionado
- **Conversão para XML JATS** (Journal Article Tag Suite — ANSI/NISO **Z39.96**), usando a DTD *JATS Journal Archiving and Interchange 1.4*, a partir dos mesmos formatos de entrada já suportados (`.docx`, `.doc`, `.docm`, `.pdf`, `.odt`, `.ods`, `.odp`, `.rtf`).
- Seletor **Formato de saída: Markdown / JATS XML** na interface `CustomTkinter`: fila de arquivos, barra de progresso, diretório de destino, ícones de status e resumo final passam a valer para o formato escolhido (`.md` ou `.xml`). Trocar de formato rearma a fila, permitindo converter os mesmos documentos nos dois formatos sem reiniciar o aplicativo.
- Estrutura JATS gerada:
  - `<front>` com `<title-group>/<article-title>`, `<abstract>`/`<trans-abstract>` (idioma deduzido do título) e `<kwd-group>` com um `<kwd>` por palavra-chave;
  - `<body>` com seções `<sec>` aninhadas, parágrafos `<p>`, listas (`<list list-type="bullet|order">`, inclusive aninhadas) e tabelas (`<table-wrap>`, `<label>`, `<table>`, `<thead>`/`<tbody>`, `<tr>`, `<th>`/`<td>`);
  - `<back>` com `<ref-list>` e uma referência `<ref>/<mixed-citation>` por entrada.
- Detecção automática de título do artigo, resumo, palavras-chave e referências, inclusive em documentos Word que **não** usam estilos de título: parágrafos inteiramente em negrito, numeração de seção (`3.1 ...`) e rótulos como "Artigo Original" são reconhecidos.
- Formatação inline preservada: `<bold>`, `<italic>`, `<sup>`, `<sub>`, `<monospace>`, `<underline>` e links como `<ext-link>` (com `xlink:href`).
- Metadados de conversão em `<custom-meta-group>`: arquivo de origem, ferramenta e versão, versão da DTD e data da conversão.
- Quebras de parágrafo em PDF deduzidas do espaçamento vertical entre linhas (o `pdfplumber` não preserva linhas em branco).
- Nenhuma dependência nova: o XML JATS é gerado pelas mesmas bibliotecas já exigidas pelo Markdown.
- O motor JATS também está disponível como módulo independente **`jats_converter.py`** (sem Tkinter/CustomTkinter e sem depender deste aplicativo), pronto para ser copiado para outros projetos: saída comprovadamente idêntica à do aplicativo.

### Distribuição
- Executável Windows `word_to_markdown1.4.0.exe` recompilado com **PyInstaller 6.22.3** em modo `--onefile`, sem console (`--windowed`) e com o ícone `icone.ico`. Todas as dependências (mammoth, markdownify, pdfplumber/pdfminer.six, odfpy, striprtf, beautifulsoup4, customtkinter, Pillow, cryptography) ficam embutidas — não é preciso ter Python instalado no destino.
- Verificado no binário congelado: conversão de `.docx`, `.odt`, `.pdf` e `.rtf` para Markdown e para JATS, saída `.md` idêntica byte a byte à do interpretador e XML validado contra a DTD *JATS 1.4*.

### Alterado
- `convert_to_markdown()` e todo o fluxo de conversão em Markdown **permanecem inalterados** — a saída `.md` é idêntica à da v1.3.0.
- Janela ligeiramente mais alta (740×620) para acomodar o seletor de formato.
- Saída JATS validada contra a DTD oficial *JATS Journal Archiving 1.4* (`JATS-archivearticle1-4.dtd`).

### Observações
- O `contrib-group`, o `journal-meta` e as figuras não são gerados: os documentos de origem não trazem autores/afiliações estruturados e as imagens são ignoradas (mesmo critério do Markdown).
- As referências são preservadas como texto em `<mixed-citation>`, sem desmembramento em `<element-citation>`.

---

## [1.0.0] — 2026-09-27

### Adicionado
- Interface gráfica com Tkinter e tema escuro (paleta Catppuccin Mocha)
- Seleção múltipla de documentos Word (.docx, .doc, .docm) via askopenfilenames()
- Conversão sequencial arquivo a arquivo usando mammoth (.docx → HTML) + markdownify (HTML → Markdown)
- Compatibilidade com Python 3.14+ (substituiu aspose-words que não suporta Python 3.14)
- Lista visual com status individual por arquivo (⏳ Aguardando · ⚙️ Convertendo · ✅ Concluído · ❌ Erro)
- Barra de progresso determinística (avança 1 passo por arquivo)
- Botão 'Limpar lista' para reiniciar a seleção sem fechar o app
- Contador de arquivos na fila exibido no cabeçalho
- Instalação automática de dependências (mammoth, markdownify, python-docx) na primeira execução
- Arquivo .md salvo automaticamente no mesmo diretório e com o mesmo nome do Word original
- Conversão em thread separada para não travar a interface durante o processamento
- Resumo final com contagem de sucessos e lista de erros, se houver
- Constante __version__ no código-fonte para rastreamento de versão

---

<!-- Versões futuras serão adicionadas acima desta linha -->

## [1.3.0] — 2026-10-07

### Adicionado
- Nova interface gráfica moderna, escura e minimalista utilizando a biblioteca `CustomTkinter`.

---

## [1.2.2] — 2026-09-30

### Melhorado
- Remoção de imagens base64 agora ocorre **diretamente no HTML** (via **BeautifulSoup**), antes do `markdownify` processar o conteúdo — garantindo que imagens embutidas nunca cheguem ao Markdown, independente da versão da biblioteca.
- Regex de pós-processamento mantida como segunda linha de defesa.
- `beautifulsoup4` adicionado à lista de dependências automáticas (`ALL_DEPS`) e verificado no `check_deps()`.

---

## [1.2.1] — 2026-09-29

### Corrigido
- Remoção de imagens base64 na conversão de Word (`.docx`) via regex de pós-processamento, evitando arquivos Markdown de tamanho excessivo.

---

## [1.2.0] — 2026-09-28

### Adicionado
- Suporte a múltiplos formatos: PDF (`.pdf`), OpenDocument (`.odt`, `.ods`, `.odp`) e RTF (`.rtf`).
- Botão **"Salvar em..."** para escolha de diretório de saída personalizado.
- Indicador visual do diretório de saída ativo na interface.
- Instalação automática de todas as dependências na primeira execução.

