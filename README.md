# Detecção de Anomalias em Transações Financeiras

Projeto de análise de dados e Machine Learning voltado à identificação de possíveis transações fraudulentas em operações com cartão de crédito. O trabalho utiliza um conjunto de dados rotulado, explora o desbalanceamento entre transações legítimas e fraudulentas e compara diferentes algoritmos de classificação.

## Objetivo

Desenvolver e avaliar modelos capazes de identificar transações potencialmente fraudulentas, com atenção especial à classe minoritária (fraudes). Em problemas desse tipo, a acurácia isolada pode ser enganosa; por isso, o projeto também considera métricas como precisão, recall, F1-score e curvas Precision-Recall.

## Notebook

O fluxo completo de análise está disponível em:

- [deteccao-anomalias-transacoes-financeiras.ipynb](./deteccao-anomalias-transacoes-financeiras.ipynb)

O notebook pode ser executado no **Google Colab** ou em um ambiente local com Jupyter Notebook.

## Dataset

O projeto utiliza o dataset público **Credit Card Fraud Detection**, disponibilizado pelo TensorFlow:

- [Download do dataset (CSV)](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

Características do conjunto de dados utilizado:

- **284.807 registros** e 31 colunas na leitura original.
- A variável-alvo é `Class`: `0` representa uma transação legítima e `1` representa uma fraude.
- As classes são altamente desbalanceadas: aproximadamente **99,83%** das operações são legítimas e **0,17%** são fraudulentas.
- As variáveis `V1` a `V28` são atributos anonimizados; o conjunto também contém `Time`, `Amount` e `Class`.

## Etapas desenvolvidas

1. **Importação das bibliotecas:** utilização de ferramentas para análise de dados, visualização e Machine Learning.
2. **Exploração dos dados:** leitura do CSV, inspeção das dimensões e análise da distribuição das classes.
3. **Preparação dos dados:** transformação logarítmica do valor da transação com `log1p`, separação entre atributos e variável-alvo e divisão estratificada em treino (80%) e teste (20%).
4. **Padronização:** aplicação de `StandardScaler` às variáveis `Time` e `Log_Amount`, ajustando o scaler somente com os dados de treino.
5. **Treinamento e comparação:** avaliação de três modelos:
   - Regressão Logística (baseline);
   - Random Forest com ponderação de classes (`class_weight='balanced'`);
   - XGBoost com ajuste de peso para a classe positiva (`scale_pos_weight`).
6. **Avaliação:** comparação por meio de matriz de confusão, relatório de classificação, ROC-AUC, PR-AUC, precisão, recall e F1-score, além das curvas ROC e Precision-Recall.

## Resultados

No conjunto de teste, que contém 56.962 transações e 98 fraudes, os resultados da classe fraude (`Class = 1`) foram:

| Modelo | Precisão | Recall | F1-score |
|---|---:|---:|---:|
| Regressão Logística | 0,8243 | 0,6224 | 0,7093 |
| Random Forest (balanceado) | 0,9605 | 0,7449 | 0,8391 |
| XGBoost | 0,8710 | **0,8265** | **0,8482** |

Entre os modelos avaliados, o **XGBoost apresentou o maior recall e F1-score para a classe fraude**, identificando a maior proporção de fraudes no conjunto de teste. O Random Forest apresentou a maior precisão, ou seja, uma proporção maior de acertos entre as transações sinalizadas como fraude.

Esses resultados refletem a execução registrada no notebook e não garantem o mesmo desempenho em outros conjuntos de dados ou em operações reais.

## Tecnologias e bibliotecas

- Python
- Jupyter Notebook / Google Colab
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- XGBoost
- SHAP (biblioteca importada no notebook)

## Como executar

### Opção 1 — Google Colab

1. Abra o [notebook no GitHub](./deteccao-anomalias-transacoes-financeiras.ipynb).
2. Faça o download do arquivo ou abra-o no Google Colab.
3. Execute as células em ordem.
4. A primeira etapa instala as dependências e o notebook carrega o dataset diretamente da URL pública.

### Opção 2 — Ambiente local

Clone o repositório:

```bash
git clone https://github.com/mateusfreitas9887-arch/detec-o-anomalias-transa-es.git
cd detec-o-anomalias-transa-es
```

Instale as dependências:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost shap jupyter
```

Inicie o Jupyter:

```bash
jupyter notebook
```

Abra `deteccao-anomalias-transacoes-financeiras.ipynb` e execute as células em sequência. É necessário ter conexão com a internet para baixar o dataset.

## Aprendizados

Este projeto explora conceitos e práticas de:

- Análise exploratória de dados (EDA);
- Tratamento de dados desbalanceados;
- Engenharia e transformação de atributos;
- Separação estratificada entre treino e teste;
- Padronização sem vazamento de dados;
- Treinamento e comparação de modelos de classificação;
- Avaliação de modelos com métricas adequadas à detecção de fraudes.

## Próximas melhorias

- Ajustar o limiar de decisão para equilibrar precisão e recall;
- Aplicar validação cruzada estratificada e busca sistemática de hiperparâmetros;
- Investigar técnicas adicionais para lidar com o desbalanceamento;
- Desenvolver uma etapa de explicabilidade das previsões com SHAP;
- Testar o modelo em dados novos para avaliar sua capacidade de generalização.

## Autor

**Mateus Gomes de Freitas**

- GitHub: [@mateusfreitas9887-arch](https://github.com/mateusfreitas9887-arch)

---

Projeto desenvolvido para fins educacionais e de portfólio em Ciência de Dados e Machine Learning. Os resultados não devem ser utilizados, isoladamente, para decisões financeiras ou de segurança em produção.
