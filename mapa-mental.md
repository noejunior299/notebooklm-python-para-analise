# Mapa Mental — Python para Análise de Dados

Formato textual do mapa mental gerado no Estúdio do NotebookLM.

```
Python para Análise de Dados
├── 1. Fundamentos da linguagem
│   ├── Estruturas condicionais e de repetição
│   ├── Strings: métodos úteis (strip, split, capitalize)
│   ├── Listas, tuplas, conjuntos e dicionários
│   └── Funções reutilizáveis + tratamento de exceções (try/except)
├── 2. NumPy
│   ├── Arrays homogêneos e vetorização
│   ├── Operações matemáticas em bloco
│   └── Broadcasting e shapes
├── 3. Pandas (manipulação tabular)
│   ├── Series e DataFrame
│   ├── Leitura de arquivos (CSV, JSON, Excel)
│   ├── Limpeza: NaN, duplicados, tipos
│   │   ├── isnull().sum() — identificar
│   │   ├── fillna() — imputar (média/mediana/moda)
│   │   └── dropna() — remover (com cautela)
│   ├── Normalização Min-Max (0–1) e transformações com apply()
│   └── Agrupamento: groupby().mean() / .count() / .sum()
├── 4. Visualização
│   ├── Matplotlib — base, controle total (plt.show())
│   ├── Seaborn — estatística bonita com pouco código
│   ├── Plotly — interatividade (zoom, filtros, hover)
│   ├── Gráficos: barras, histograma, dispersão, boxplot, heatmap
│   └── Storytelling: contexto → padrão → interpretação
├── 5. Automação e pipelines
│   ├── Coleta (arquivos, APIs, bancos SQLite)
│   ├── Agendamento (cron) e módulo datetime
│   ├── Logs (níveis DEBUG/INFO/WARNING/ERROR) e monitoramento
│   └── Dashboards dinâmicos
├── 6. Qualidade de código
│   ├── Clean Code: nomes claros, funções pequenas
│   ├── Estrutura de projeto: src/, data/, tests/, requirements.txt
│   └── Testes com pytest (test_*, assert)
└── 7. Machine Learning
    ├── Classificação, regressão e clustering
    ├── Métricas: acurácia, precision, recall, F1, MAE/RMSE, R²
    ├── Bases desbalanceadas: recall e AUC-PR importam
    └── Explicabilidade: coeficientes, importância de variáveis, SHAP
```

## Conexões-chave (ideias que ligam os ramos)

- **Limpeza → Modelagem:** `NaN` não tratado distorce médias e quebra modelos.
- **Groupby → Gráfico:** o resumo por categoria é o insumo do gráfico de barras.
- **Normalização → Algoritmos:** escalas compatíveis melhoram modelos sensíveis à magnitude.
- **Pipeline → Qualidade:** código modular + testes + logs = automação confiável.
