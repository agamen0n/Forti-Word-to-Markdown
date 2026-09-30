# Changelog — Word to Markdown Converter

Todas as mudanças relevantes deste projeto serão documentadas aqui.
Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/).
Este projeto segue [Versionamento Semântico](https://semver.org/lang/pt-BR/) — `MAJOR.MINOR.PATCH`.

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

