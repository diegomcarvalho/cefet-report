# cefet-report

![Quarto](https://quarto.org)
![License: MIT](LICENSE)

**cefet-report** é uma extensão do Quarto para a geração de relatórios técnicos e institucionais no padrão visual do **Cefet/RJ**. O formato é baseado em uma classe LaTeX compilada com LuaLaTeX, e suporta saída em **PDF** e **HTML**, com layout otimizado para relatórios de atividades, pareceres técnicos e documentação institucional.

---

## Pré-requisitos

| Ferramenta | Versão mínima |
|---|---|
| Quarto | ≥ 1.7.24 |
| LuaLaTeX | TexLive 2023+ ou MiKTeX |
| Fontes: Sofia Sans Condensed, Roboto, Roboto Mono | Instaladas no sistema |

---

## Instalação

### Novo documento (recomendado)

Use o template diretamente para criar um novo projeto:

```bash
quarto use template diegomcarvalho/cefet-report
```

Isso instala a extensão e cria os arquivos `template.qmd` e `references.bib` como ponto de partida.

### Projeto existente

Para adicionar o formato a um projeto Quarto já existente:

```bash
quarto add diegomcarvalho/cefet-report
```

---

## Uso rápido

Após a instalação, renderize o documento com:

```bash
# Gerar PDF (padrão)
quarto render meu-relatorio.qmd --to report-pdf

# Gerar HTML
quarto render meu-relatorio.qmd --to report-html

# Gerar ambos
quarto render meu-relatorio.qmd
```

---

## Estrutura do YAML (cabeçalho do `.qmd`)

O cabeçalho YAML controla todos os metadados e as opções de formatação do documento. Abaixo está a referência completa de cada parâmetro:

### Metadados do documento

```yaml
title: "Título do Relatório"
organization: Cefet/RJ                    # Instituição/organização responsável
phone: (21) 0000-0000                     # Telefone de contato institucional
email: contato@cefet-rj.br                # E-mail de contato institucional
bibliography: references.bib              # Arquivo de referências BibTeX
format: report-pdf                         # Formato de saída
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `title` | string | ✅ | Título principal do documento |
| `organization` | string | ✅ | Nome da instituição/unidade responsável |
| `phone` | string | ⬜ | Telefone de contato exibido na capa |
| `email` | string | ⬜ | E-mail de contato institucional |
| `bibliography` | string | ⬜ | Arquivo `.bib` com as referências citadas |
| `format` | string | ✅ | Formato de renderização (`report-pdf`, `report-html`) |

### Autores

```yaml
author:
  - name: Nome Completo
    degrees: PhD, MSc               # Titulação(ões) exibida(s) ao lado do nome
    email: autor@cefet-rj.br        # E-mail individual do autor (opcional)
  - name: Segundo Autor
    degrees: MSc
```

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | string | ✅ | Nome completo do autor |
| `degrees` | string | ⬜ | Titulações separadas por vírgula |
| `email` | string | ⬜ | E-mail individual (sobrescreve o e-mail institucional na entrada do autor) |

---

## Exemplo mínimo de cabeçalho

```yaml
***
title: "Expert advice from experts"
author:
  - name: Professor Marie Curie
    degrees: Nobel Prize, PhD
    email: mcurie.notreal@gmail.com
  - name: Dr Pierre Curie
    degrees: Nobel Prize, PhD
phone: (03) 9905 2478
email: BusEco-Econometrics@monash.edu
organization: Acme Corporation
bibliography: references.bib
format: report-pdf
***
```

Este exemplo está disponível no arquivo `template.qmd` gerado pela extensão [file:16].

---

## Recursos do Markdown suportados

O template suporta toda a sintaxe Markdown padrão do Quarto, incluindo:

- **Negrito**, *itálico*, `código inline`
- Listas ordenadas e não ordenadas
- Tabelas GFM
- Blocos de código executável (`{r}`, `{python}`) com saída de figuras e resultados computados
- Citações bibliográficas `[@chave]`
- Figuras com legenda e referência cruzada (`#fig-id`, `@fig-id`)
- Equações LaTeX numeradas com referência cruzada (`{#eq-id}`, `@eq-id`)
- Callouts Quarto: `:::{.callout-note}` etc.

---

## Bugs conhecidos

- Layout em **coluna única** apresenta comportamento irregular no posicionamento do título — correção em andamento.

---

## Licença

Distribuído sob a licença [MIT](LICENSE). © 2026 Diego Carvalho — CEFET/RJ.

# Referência

Esse formato foi baseado no *Monash Report Format Template* da Universidade de Monash e o original por ser usado da seguinte forma:

``` bash
quarto use template quarto-monash/report
```
