# Changelog — Word to Markdown Converter

Todas as mudanças relevantes deste projeto serão documentadas aqui.
Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/).
Este projeto segue [Versionamento Semântico](https://semver.org/lang/pt-BR/) — `MAJOR.MINOR.PATCH`.

---

## [1.6.2] — 2026-12-06

### Corrigido
- **A fila restaurada esquecia o que já havia sido convertido.** O `estado.json` guardava só os caminhos dos arquivos, o destino, o formato e a opção de sobrescrever; os estados por arquivo (`✅` convertido, `❌` erro) ficavam só em memória e voltavam todos como `⏳ aguardando` na abertura seguinte — parecia que a conversão não tinha acontecido. Agora o estado de cada arquivo é gravado junto com o formato em que foi obtido, e a fila restaurada volta com os mesmos ícones.
- O estado é gravado **ao fim de cada lote**, e não só ao fechar a janela, então a fila já abre marcada como convertida mesmo que o aplicativo seja encerrado de forma abrupta.
- O estado guardado vale para o formato de saída em que foi obtido: um arquivo convertido em Markdown continua `✅` ao reabrir em Markdown, mas trocar para JATS XML volta os arquivos para a fila (o `.xml` ainda precisa ser gerado).

### Verificado
- Teste de interface com `mainloop` real, em `%APPDATA%` isolado: sessão 1 converte `1120.docx`, grava `1120.md` e o `estado.json` com `"estado": "ok"` e `"formato": "Markdown"`; sessão 2 reabre com o arquivo `✅`, **nada pendente de reconversão**, e volta a `⏳ aguardando` ao trocar para JATS XML.

---

## [1.6.1] — 2026-12-04

### Corrigido
- **A CLI derrubava o `.exe` com `UnicodeEncodeError`.** No binário compilado com `--windowed` o `stdout` não é um console UTF-8 — no Windows sai como cp1252 — e o `print("✅ arquivo → destino")` estourava `'charmap' codec can't encode character '\u2705'` **depois** de o arquivo já ter sido gravado: a conversão acontecia, mas aparecia a janela “Unhandled exception in script” e o código de saída virava 1. A saída da linha de comando passou a ser ASCII (`OK arquivo -> destino`, `ERRO arquivo: motivo`), com `reconfigure(encoding="utf-8", errors="replace")` e queda para ASCII quando o code page não aceita o texto; sem `stdout` (executável sem console) nada é escrito e a conversão continua normalmente.
- A mesma proteção foi aplicada ao `jats_converter.py`.
- Versão **1.6.1** em `jats_converter.py`, que é a fonte única do número mostrado pelo aplicativo, pelo `--version` e pelo `conversion-tool` do XML.

### Verificado
- `PYTHONIOENCODING=cp1252 python word_to_markdown.py -t jats -o <pasta> 1120.docx` → `OK 1120.docx -> …\1120.xml`, saída `0` e arquivo criado; erro proposital (`nao_existe.docx`) → motivo no `stderr` e saída `1`; `--version` e `--list-formats` também em cp1252.
- `dist/word_to_markdown1.6.1.exe` — **56,9 MB** (56.857.994 bytes) e `dist/word_to_markdown1.6.1_onedir/` — **105,2 MB** (105.165.388 bytes, 1.039 arquivos, `word_to_markdown1.6.1_onedir.rar` com **49,0 MB** / 48.990.814 bytes): os dois convertem pela CLI e saem com `0`.

---

## [1.6.0] — 2026-12-04

### Adicionado
- **Linha de comando.** `python word_to_markdown.py` sem argumentos continua abrindo a interface; com arquivos, converte e sai. Opções: `-t/--to md|jats`, `-o/--out`, `--no-ocr`, `--no-overwrite`, `--date AAAA-MM-DD`, `--list-formats`, `-q/--quiet`, `--version`. O diretório de destino é criado quando não existe. Códigos de saída: `0` sucesso, `1` alguma falha (mensagem por arquivo no `stderr`), `2` erro de linha de comando (do `argparse`). O módulo `jats_converter.py` ganhou a mesma CLI, restrita ao JATS.
- **Arrastar e soltar** na janela (`tkinterdnd2`, dependência opcional: sem ela a interface abre normalmente, sem o recurso), aceitando os mesmos formatos do diálogo e ignorando arquivos inválidos sem duplicar entradas.
- **“Não sobrescrever arquivos existentes”** na interface: com a caixa marcada, o destino que já existe vira `nome (1).md` / `nome (1).xml` em vez de ser substituído. Vale também para a CLI (`--no-overwrite`) e para as funções públicas (`overwrite=False`).
- **Fila persistente:** arquivos selecionados, destino, formato e a opção de sobrescrever são gravados em `%APPDATA%\WordToMarkdown\estado.json` ao fechar a janela e restaurados na abertura seguinte (só os arquivos que ainda existem).
- **Caixa “Sobre”** com a versão do aplicativo e do motor, o estado do OCR, o estado do arrastar e soltar e a lista de formatos de entrada.
- **`.ods` e `.odp` com conversores próprios.** Planilha vira uma tabela Markdown por folha (e `table-wrap` no JATS); apresentação vira título e texto por slide. Antes, os dois reutilizavam o caminho do `.odt` e quebravam com `AttributeError: 'OpenDocument' object has no attribute 'text'`.
- **`.doc` antigo:** quando o LibreOffice está instalado, é usado em modo `headless` (`soffice --convert-to docx`); sem ele, o arquivo é recusado com uma explicação em português, em vez de estourar `BadZipFile: File is not a zip file` (o `mammoth` só lê `.docx`).

### Alterado
- **Um único motor.** As ~69 definições duplicadas saíram do aplicativo, que agora importa tudo de `jats_converter.py` — a paridade entre os dois deixou de depender de disciplina e passa a ser estrutural. `word_to_markdown.py` caiu de 2.012 para ~1.100 linhas.
- **Data de conversão determinística.** `convert_to_jats(..., conversion_date=...)` grava a data recebida no `conversion-date`; sem ela, vale `SOURCE_DATE_EPOCH` e, por último, o dia atual. Duas execuções com a mesma data produzem XML idêntico byte a byte.
- **PDF com tabela e com colunas.** Tabelas delimitadas por linhas viram tabela Markdown (`| a | b |`) e `table-wrap` no JATS, sem duplicar o texto das células; páginas em duas colunas são lidas coluna por coluna, em vez de intercalar as linhas. Páginas sem tabela nem coluna continuam pelo caminho antigo, para a saída não mudar.
- **Listas numeradas** em texto puro (PDF, OCR, `.txt` disfarçado) só são tratadas como lista com dois ou mais itens consecutivos que não pareçam títulos.
- **RTF** passou a respeitar o `\ansicpg` do cabeçalho (cp1252, UTF-8 e afins) em vez de sempre ler como latin-1.

### Corrigido
- **Saída vazia nunca é gravada.** A escrita do Markdown passa por uma única função que recusa texto vazio, apaga o arquivo se ele sair com 0 byte e traduz `OSError` em `FileAccessError`. O JATS já tinha a mesma guarda; agora as duas saídas se comportam igual.
- **Erro de destino enganoso.** Um diretório de destino inexistente dizia “feche o programa que mantém o arquivo aberto e verifique as permissões”; agora a mensagem aponta o diretório que falta, e a mensagem de permissão ficou restrita ao caso real (`PermissionError`).

### Verificado
- `1120.docx` → **71.330 B**, byte a byte igual à referência, nas duas saídas.
- `Decreto nº 12.651-2025.pdf` (11 páginas, só imagem) via OCR: **33.056 B** de Markdown e **36.819 B** de XML em ~9 s, XML bem formado com 19 `sec`; aplicativo e módulo produzem o mesmo arquivo.
- Fixtures geradas para esta versão: `.ods` com três linhas → tabela Markdown e um `table-wrap`; `.odp` com dois slides → títulos `##`; `.ods` sem células → `EmptyOutputError` e nenhum arquivo; `.doc` antigo → recusa explicada; PDF sintético com tabela → pipe table com o texto de fora preservado e sem célula duplicada; PDF em duas colunas → todas as linhas da esquerda antes das da direita; RTF cp1252 e RTF com `\ansicpg65001` → acentos corretos; `--date` repetido → bytes iguais; `SOURCE_DATE_EPOCH` respeitado.
- GUI real (`mainloop`): arrastar e soltar registrado, drop com caminho inválido ignorado, conversão pela thread, “não sobrescrever” gerando `1120 (1).md`, sobrescrever mantendo um arquivo, estado restaurado ao reabrir (fila, destino, formato e caixa).
- CLI: conversão com `-o` em diretório inexistente (criado), `--no-overwrite` com sufixo, arquivo inexistente com código de saída `1`, `--list-formats` e `--version`.

### Limitações
- O arrastar e soltar depende de `tkinterdnd2`; em instalações sem o pacote a interface funciona, mas sem o recurso (a caixa “Sobre” informa o estado).
- O `.doc` antigo continua dependendo do LibreOffice; sem ele não há conversão, só a recusa explicada.
- A fila persistente guarda caminhos absolutos: arquivos movidos ou apagados somem da fila na abertura seguinte.

---

## [1.5.0] — 2026-11-14

### Adicionado
- **OCR automático para PDFs digitalizados.** Quando o PDF não tem camada de texto, cada página é renderizada a ~200 dpi (`pypdfium2`, que já vem com o `pdfplumber`) e lida pelo motor **nativo do Windows** (`Windows.Media.Ocr`) — nada para instalar e nada acrescentado ao executável, ao contrário de empacotar o Tesseract ou um modelo ONNX. Tenta `pt-BR`, depois `en-US`, depois o idioma do perfil do usuário.
- Os parágrafos são reconstruídos a partir do espaçamento vertical das linhas reconhecidas; as páginas continuam separadas por `---` no Markdown, como nos PDFs com texto.
- Vale para as duas saídas e para o módulo independente: a paridade byte a byte entre aplicativo e `jats_converter.py` continua valendo também em PDF digitalizado.

### Alterado
- Um PDF sem camada de texto **não é mais recusado de imediato**: passa pelo OCR. A recusa com a mensagem do OCRmyPDF ficou restrita aos casos em que o OCR não pode ser aplicado (motor ausente, falha do script ou nenhum texto reconhecido) — e nesse caso, como antes, nenhum arquivo é criado.

### Verificado
- `Decreto nº 12.651-2025.pdf` (11 páginas, só imagem, sem `/Font`): **33.056 B** de Markdown em **11,8 s** e **36.895 B** de XML JATS em **12,2 s**, com 21 `sec`, 221 `p` e XML bem formado; a saída do aplicativo e a do módulo são **idênticas byte a byte**.
- PDF com camada de texto continua pelo caminho antigo (sem OCR), e `1120.docx` segue byte a byte idêntico (71.330 B).
- O OCR foi testado primeiro numa página isolada, conferindo o texto reconhecido, antes de entrar no fluxo.

### Limitações
- A qualidade depende da digitalização; o texto reconhecido mantém o cabeçalho/rodapé que a própria imagem traz (por exemplo o carimbo de impressão `14/11/2026, 15:55`), e por isso o `article-title` do JATS pode sair com esse conteúdo no topo.
- Disponível apenas no Windows (o motor é `Windows.Media.Ocr`).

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

