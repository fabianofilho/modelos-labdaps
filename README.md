# Modelos de LaTeX do LABDAPS

O que aparece no grupo LABDAPS de "Novo projeto", no editor [IA.med TeX](https://tex.iamed.cc). O LABDAPS é o Laboratório de Big Data e Análise Preditiva em Saúde, da Faculdade de Saúde Pública da USP.

| Modelo | Para quê |
|---|---|
| [`artigo-predicao`](modelos/artigo-predicao) | Artigo em inglês que desenvolve ou avalia um modelo de predição em saúde, para desfecho binário, com o TRIPOD+AI seção por seção |

Também funciona fora do editor: baixe a pasta, troque os marcadores `{{PROJECT_NAME}}` e `{{AUTHOR}}` e compile o `main.tex` com pdfLaTeX.

## Mudar ou acrescentar um modelo

Cada pasta de `modelos/` com um `template.json` é um modelo. O editor lê este repositório de novo a cada 10 minutos, ou na hora, pelo botão "Atualizar modelos". Projeto que já existe não muda.

- Marcadores que o editor troca ao criar o projeto: `{{PROJECT_NAME}}`, `{{AUTHOR}}`, `{{DATE}}` e `{{YEAR}}`.
- O que a pessoa preenche fica em `\falta{...}`, e a frase pronta que ela precisa confirmar, em `\confira{...}`. Nada que afirme algo sobre um estudo entra sem uma das duas marcas.
- Este repositório é público: nada de dado de paciente, texto de artigo inédito ou senha.

## Fontes

As orientações em português resumem, com palavras nossas, os itens do TRIPOD+AI (Collins GS et al., BMJ 2024;385:e078378, [doi.org/10.1136/bmj-2023-078378](https://doi.org/10.1136/bmj-2023-078378), CC BY 4.0). Não são uma tradução oficial. As frases de financiamento são as que pedem a [FAPESP](https://fapesp.br/11789/referencia-ao-apoio-da-fapesp-em-todas-as-formas-de-divulgacao) e a CAPES (Portaria 206/2018).

Licença: [MIT](LICENSE).
