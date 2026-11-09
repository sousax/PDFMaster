# PDFMaster

Ferramentas de PDF no estilo iLovePDF que rodam inteiramente no navegador. Os arquivos não saem do seu computador: não há servidor nem upload.

**Demo:** https://sousax.github.io/PDFMaster/

## Funcionalidades

- **Organizar:** juntar PDFs, separar, extrair páginas, girar e reorganizar páginas arrastando as miniaturas
- **Converter:** imagem (JPG, PNG, WEBP) para PDF, Word (.docx) para PDF e PDF para PNG (baixado em .zip)
- **Editar:** marca d'água de texto (cor, opacidade, tamanho e posição), numeração de páginas e edição de metadados (título, autor, assunto etc.)
- **Comprimir:** reorganiza a estrutura interna do PDF e remove metadados. Não recomprime imagens, então o ganho depende do arquivo.

### Limitações

- **Proteger PDF não criptografa o arquivo.** O pdf-lib não tem suporte a criptografia, então essa ferramenta só grava uma marca nos metadados. Para proteger um PDF com senha de verdade, use outra ferramenta.
- A conversão de Word para PDF passa pelo HTML gerado pelo mammoth.js e mantém só texto e formatação básica.

## Tecnologias

- HTML, CSS e JavaScript puros, em um único `index.html`
- [pdf-lib](https://pdf-lib.js.org/) para criar e editar PDFs
- [PDF.js](https://mozilla.github.io/pdf.js/) para renderizar páginas (miniaturas e PDF para imagem)
- [mammoth.js](https://github.com/mwilliamson/mammoth.js) para ler .docx
- [JSZip](https://stuk.github.io/jszip/) para gerar o .zip das imagens

As bibliotecas são carregadas pelo cdnjs.

## Como rodar

Abra o `index.html` no navegador. Na primeira vez é preciso estar conectado à internet, porque as bibliotecas vêm do CDN.
