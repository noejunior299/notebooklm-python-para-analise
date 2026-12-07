# Segundo Cérebro com NotebookLM — Python para Análise de Dados

Desafio de projeto do bootcamp **Accenture — Python para Análise e Automação
de Dados** (DIO): _Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM_.

## Objetivo

Montar, com IA, um “segundo cérebro” sobre um tema de estudo que responda
**com base nas fontes escolhidas** e mostre de onde tirou cada resposta.

- **Tema escolhido:** Python para Análise de Dados
- **Objetivo de aprendizagem:** dominar o fluxo completo — carregar e limpar
  dados com pandas, analisar com NumPy, visualizar com Matplotlib/Seaborn e
  avaliar modelos com scikit-learn — conectando esse tema aos módulos da trilha.

Este repositório documenta as **fontes confiáveis selecionadas**, as
**perguntas feitas ao notebook**, os **materiais gerados no Estúdio**
(mapa mental, slides e roteiro de resumo em áudio) e as respostas-síntese
fundamentadas nessas fontes, prontas para importação/complemento no
NotebookLM (Gemini Notebook).

## Fontes selecionadas (curadoria)

| # | Fonte | Tipo | Por que foi escolhida |
|---|---|---|---|
| 1 | [Python Tutorial — docs.python.org](https://docs.python.org/3/tutorial/) | Documentação oficial | Referência da linguagem: estruturas, funções, exceções e módulos. |
| 2 | [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html) | Documentação oficial | Manipulação tabular: `Series`/`DataFrame`, limpeza, agrupamento. |
| 3 | [NumPy User Guide](https://numpy.org/doc/stable/user_guide/index.html) | Documentação oficial | Arrays, broadcasting e operações vetorizadas. |
| 4 | [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) | Documentação oficial | Modelos, métricas de avaliação e boas práticas de ML. |
| 5 | [Bootcamp Accenture Python (DIO)](https://web.dio.me/track/accenture-python-analise-automacao-de-dados) | Trilha do bootcamp | Currículo, ordem dos módulos e projetos da jornada. |
| 6 | [Matplotlib Tutorials](https://matplotlib.org/stable/tutorials/index.html) | Documentação oficial | Visualização: tipos de gráficos e personalização. |

Critérios de curadoria: fonte primária/oficial, cobertura do tema,
estabilidade do link e linguagem acessível para consulta rápida.

## Perguntas feitas ao notebook

Ver [`perguntas-e-respostas.md`](perguntas-e-respostas.md) — 10 perguntas
direcionadas, cada uma com resposta fundamentada e indicação da fonte.

## Materiais do Estúdio

- **Mapa mental:** [`mapa-mental.md`](mapa-mental.md) — árvore de tópicos do tema.
- **Slides:** [`slides.md`](slides.md) — roteiro de 8 slides (título + bullets) para gerar a apresentação no Estúdio.
- **Resumo em áudio (roteiro):** [`resumo-em-audio.md`](resumo-em-audio.md) — script de ~2 minutos nos formatos de podcast/resumo falado do Estúdio.

## Como reproduzir no NotebookLM

1. Crie um notebook vazio no NotebookLM (Gemini Notebook).
2. Adicione as 6 fontes acima (URLs ou texto colado).
3. Faça as perguntas de `perguntas-e-respostas.md` e confira as citações.
4. No Estúdio, gere mapa mental, slides e resumo em áudio a partir dos
   roteiros em `mapa-mental.md`, `slides.md` e `resumo-em-audio.md`.

## Estrutura do repositório

```
README.md                 este documento (objetivo, fontes, como reproduzir)
perguntas-e-respostas.md  10 perguntas + respostas fundamentadas nas fontes
mapa-mental.md            mapa mental textual do tema
slides.md                 roteiro da apresentação gerada no Estúdio
resumo-em-audio.md        roteiro do resumo em áudio (Estúdio)
```

## Créditos

Desafio do bootcamp Accenture — Python para Análise e Automação de Dados
(DIO). Fontes primárias citadas pertencem aos respectivos projetos
(Python Software Foundation, pandas/NumPy/Matplotlib/scikit-learn e DIO).
