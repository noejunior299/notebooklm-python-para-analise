# Slides — Python para Análise de Dados (roteiro do Estúdio)

8 slides, no formato título + bullets, para gerar a apresentação no Estúdio.

## Slide 1 — Título
- Python para Análise de Dados: do arquivo bruto ao insight
- Segundo cérebro no NotebookLM: fontes confiáveis, respostas citadas

## Slide 2 — Por que pandas é a ferramenta central?
- `Series` (1D) e `DataFrame` (tabela de colunas)
- Lê CSV/JSON/Excel e bancos direto para o `DataFrame`
- `head()`, `info()`, `describe()` abrem qualquer exploração

## Slide 3 — Limpeza vem antes da análise
- `isnull().sum()`: onde estão os buracos (`NaN`)
- `fillna()` imputa; `dropna()` remove — escolha com critério
- Normalização Min-Max coloca variáveis na mesma escala (0–1)

## Slide 4 — NumPy: velocidade nos números
- Arrays homogêneos + operações vetorizadas, sem loops
- Base sobre a qual pandas e scikit-learn se apoiam

## Slide 5 — Agrupar para comparar
- `groupby(categoria).mean()` gera o resumo por grupo
- Resumo consolidado alimenta gráficos de barras honestos

## Slide 6 — Visualizar é argumentar
- Barras: categorias · Histograma: distribuição · Dispersão: relação
- Boxplot: grupos e outliers · Heatmap: correlações
- Plotly interativo: zoom e exploração pela audiência

## Slide 7 — Automatizar com confiabilidade
- Pipeline: coleta → limpeza → análise → resultado
- Logs por nível (DEBUG→CRITICAL) e agendamento (cron)
- Funções pequenas + `pytest`: regressão detectada cedo

## Slide 8 — Avaliar modelos com a métrica certa
- Base desbalanceada: acurácia engana (prever “tudo normal” ≈ 99,8%)
- Recall, precision, F1 e AUC-PR contam a história real
- Explicabilidade: coeficientes e importância de variáveis
