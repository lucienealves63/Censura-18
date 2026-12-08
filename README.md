# Censura 18

Página estática da campanha **Sugestões de Presentes** da Censura 18.

## Conteúdo

- `index.html` — página inicial com as 27 páginas da campanha.
- `Encerramento do site C18.html` — cópia da página inicial, mantida para preservar a URL já divulgada.
- `assets/sugestao-presente/page-01.jpg` … `page-27.jpg` — páginas da campanha em JPEG, usadas localmente pelo site.
- O botão **“ACESSE JÁ O NOSSO LINK”**, ao final da página, abre o PDF da campanha no Google Drive:
  [Sugestão de Presente — Censura 18](https://drive.google.com/file/d/1UUJ_1rWcXiGO8yhk9AVQGx14UYlC_pdH/view?usp=drive_link).

## Características

- **Sem build:** HTML e imagens estáticos publicados pelo GitHub Pages.
- **Responsiva:** as imagens ocupam a largura disponível, inclusive em dispositivos móveis.
- **CTA acessível:** botão com texto visível, rótulo acessível e abertura do arquivo em nova aba.
- **Carregamento otimizado:** primeira página com prioridade alta e as demais carregadas sob demanda.

## Publicação

O workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) publica o conteúdo no GitHub Pages quando há atualização na branch `main`.

Links:

- Site principal (domínio próprio): https://censura18.com.br/
- Cópia no GitHub Pages: https://lucienealves63.github.io/Censura-18/
- URL legada: https://lucienealves63.github.io/Censura-18/Encerramento%20do%20site%20C18.html

> Os sites publicados em repositórios diferentes são independentes. Para atualizar o domínio próprio, sincronize os arquivos deste site também no repositório que o publica.

## Atualizar a campanha

1. Exporte as páginas do novo arquivo em JPEG e coloque-as numa pasta em `assets/`.
2. Atualize as referências, descrições e metadados em `index.html`.
3. Copie o conteúdo atualizado de `index.html` para `Encerramento do site C18.html`, para manter as duas URLs sincronizadas.
4. Atualize o destino e o rótulo do CTA se o arquivo da campanha mudar.
5. Sincronize os arquivos no repositório do domínio próprio, quando aplicável.
