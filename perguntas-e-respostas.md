# Perguntas ao NotebookLM e respostas fundamentadas

Cada resposta indica a fonte consultada (ver `README.md` › Fontes).

## 1. Qual é a diferença entre `Series` e `DataFrame` no pandas?

**Resposta:** uma `Series` é uma estrutura unidimensional (uma coluna, com
índice), enquanto um `DataFrame` é a tabela bidimensional formada por
colunas — cada coluna é uma `Series` compartilhando o mesmo índice.
Na prática: `df["idade"]` retorna uma `Series`; o `df` inteiro é o
`DataFrame`.
**Fonte:** Pandas User Guide — “Pandas data structures”.

## 2. Como identificar valores ausentes (`NaN`) em um DataFrame?

**Resposta:** `df.isna()` (alias `df.isnull()`) retorna um `DataFrame`
booleano, `True` onde há valor ausente; `df.isnull().sum()` totaliza os
ausentes por coluna. O `df.info()` também mostra, por coluna, quantos
valores não nulos existem — diferenças em relação ao total de linhas
revelam ausentes.
**Fontes:** Pandas User Guide; módulo de limpeza da trilha Accenture.

## 3. Qual a diferença entre `dropna()` e `fillna()`?

**Resposta:** `dropna()` remove linhas (ou colunas) contendo valores
ausentes — simples, mas pode descartar muita informação quando os
ausentes são numerosos. `fillna(valor)` substitui os ausentes por um
valor escolhido (constante, média, mediana, moda…), preservando as linhas.
A escolha depende da quantidade/proporção de ausentes e do objetivo.
**Fontes:** Pandas User Guide; scikit-learn (preprocessing).

## 4. Por que usar NumPy em vez de listas do Python para cálculo numérico?

**Resposta:** arrays NumPy são homogêneos e aplicam operações vetorizadas
a todos os elementos de uma vez, sem loops explícitos — muito mais
eficientes em memória e velocidade para grandes volumes numéricos.
**Fonte:** NumPy User Guide — “Why NumPy?”.

## 5. Como agrupar e agregar com pandas (`groupby`)?

**Resposta:** `df.groupby("categoria").mean()` divide o `DataFrame` em
grupos pela coluna indicada e aplica a agregação (`mean`, `sum`,
`count`…) a cada grupo, gerando uma tabela-resumo por categoria —
base para gráficos comparativos.
**Fonte:** Pandas User Guide — “Group by: split-apply-combine”.

## 6. Qual gráfico usar para comparar categorias? E para distribuição?

**Resposta:** **barras** para comparar categorias/valores agregados;
**histograma** para ver a distribuição de uma variável numérica;
**dispersão** para a relação entre duas variáveis quantitativas;
**boxplot** para comparar distribuições entre grupos e detectar outliers.
**Fontes:** Matplotlib Tutorials; módulo de visualização da trilha.

## 7. O que é um pipeline de dados em Python?

**Resposta:** uma sequência automatizada de etapas — carregar, limpar/
transformar, analisar e gerar resultados — executável de forma
reprodutível, sem intervenção manual a cada execução, com logs para
acompanhar falhas.
**Fontes:** documentação/padrões de engenharia de dados; módulo de
automação da trilha Accenture.

## 8. O que é `train_test_split` e por que separar treino e teste?

**Resposta:** é a função do scikit-learn que divide os dados em conjuntos
de treino e teste. Treinar em uma parte e avaliar em dados não vistos
evita o otimismo do modelo que só memorizou o treino e dá uma estimativa
realista da generalização.
**Fonte:** scikit-learn User Guide — “Cross-validation / train_test_split”.

## 9. Acurácia sozinha é uma boa métrica para bases desbalanceadas?

**Resposta:** não. Em bases com classe muito rara (ex.: fraude ≈ 0,17%),
um modelo que prevê “tudo normal” acerta ~99,8% sem detectar nenhuma
fraude. Para esses casos usam-se recall, precision, F1 e AUC-PR.
**Fontes:** scikit-learn User Guide (model evaluation); projeto de
detecção de anomalias desta trilha.

## 10. Como escrever funções reutilizáveis e testáveis em Python?

**Resposta:** funções pequenas, com responsabilidade única, nomes
descritivos e sem efeitos colaterais ocultos são mais fáceis de testar
e reaproveitar; testes com `pytest` (funções `test_*` + `assert`) rodam
automaticamente e regressões são detectadas cedo.
**Fontes:** Python Tutorial; pytest; módulo de boas práticas da trilha.
