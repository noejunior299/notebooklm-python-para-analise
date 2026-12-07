# Resumo em Áudio — Roteiro (≈2 minutos)

Script para o formato de resumo falado/podcast do Estúdio do NotebookLM.
Duas vozes (Apresentador/a e Analista), tom didático e direto.

---

**Apresentador/a:** Bem-vindo/a ao resumo do nosso segundo cérebro sobre
Python para Análise de Dados. A ideia central é simples: dados brutos não
respondem perguntas — quem responde é o fluxo que você constrói sobre eles.

**Analista:** Começa pela limpeza. Com pandas, você identifica os buracos
com `isnull().sum()`, decide entre imputar com `fillna` ou remover com
`dropna`, e normaliza variáveis para a mesma escala. Sem isso, qualquer
média ou modelo nasce torto.

**Apresentador/a:** Depois vem o cálculo em volume. O NumPy vetoriza as
operações em arrays homogêneos, e o `groupby` do pandas resume tudo por
categoria — o insumo perfeito para os gráficos.

**Analista:** E gráfico bom é argumento visual: barras para categorias,
histograma para distribuição, dispersão para relação entre variáveis e o
Plotly quando a audiência precisa explorar, dar zoom e filtrar.

**Apresentador/a:** Por fim, automação e qualidade: pipelines com logs por
nível de severidade, funções pequenas e testadas com pytest — e, em machine
learning, métricas certas para bases desbalanceadas, como recall e AUC-PR.

**Analista:** Resumo em uma frase: limpar bem, resumir por grupo,
visualizar com intenção e avaliar com a métrica certa. É esse o fluxo que o
nosso notebook documenta — com as fontes de cada afirmação.

---



Dica de geração: cole este roteiro como instrução de estilo no Estúdio
(formato podcast/resumo em áudio, ~2 minutos, em português brasileiro).
