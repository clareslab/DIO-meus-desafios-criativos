# Detecção de Fraudes em Transações de Cartão de Crédito

## 1. Objetivo

Desenvolver modelos de Machine Learning para identificar transações fraudulentas com cartão de crédito.

O principal desafio é o forte desbalanceamento entre as classes. As fraudes representam uma pequena parcela das transações. Por isso, a avaliação considera principalmente Precision, Recall, F1-score e Average Precision.

## 2. Base de dados

Dataset: [Credit Card Fraud Detection](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

- 284.807 registros originais.
- 31 colunas.
- 492 fraudes.
- 284.315 transações legítimas.
- Proporção original de fraudes: aproximadamente 0,173%.
- Nenhum valor nulo identificado.

Foram encontradas 1.081 duplicatas excedentes. Elas foram removidas antes da divisão entre treino e teste.

Após a remoção:

- 283.726 registros.
- 473 fraudes.
- 283.253 transações legítimas.

A remoção de duplicatas foi adotada como decisão de preparação. Entretanto, registros idênticos podem representar eventos reais. Essa decisão deve ser considerada uma limitação da análise.

## 3. Preparação dos dados

As principais etapas foram:

1. Análise exploratória dos dados.
2. Remoção de duplicatas exatas.
3. Aplicação de `np.log1p` sobre a variável `Amount`, criando `Amount_log`.
4. Remoção da variável original `Amount`.
5. Separação entre variáveis preditoras e variável-alvo (`Class`).
6. Divisão entre treino e teste, com 80% e 20%, respectivamente.
7. Uso de `stratify` para preservar a proporção das classes.

O conjunto de teste ficou com 56.746 registros, incluindo 95 fraudes.

A padronização com `StandardScaler` foi incorporada ao Pipeline da Regressão Logística, evitando o ajuste do scaler sobre os dados de teste.

## 4. Modelos utilizados

Foram avaliados três algoritmos:

- Regressão Logística: modelo baseline.
- Random Forest: utilizando `class_weight='balanced'`.
- XGBoost: utilizando `scale_pos_weight` para compensar o desbalanceamento.

Também foi aplicado GridSearchCV ao XGBoost, com validação cruzada estratificada e otimização pelo Recall.

Parâmetros selecionados:

- `n_estimators`: 200
- `max_depth`: 3
- `learning_rate`: 0.05

Recall médio na validação cruzada: 0,8677.

## 5. Comparação dos resultados

Resultados no conjunto de teste, utilizando o threshold padrão de 0,5:

| Modelo | Precision | Recall | F1-score | ROC AUC | Average Precision |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0,8485 | 0,5895 | 0,6957 | 0,9532 | 0,7010 |
| Random Forest | 0,9710 | 0,7053 | 0,8171 | 0,9246 | 0,7958 |
| XGBoost original | 0,6063 | 0,8105 | 0,6937 | 0,9698 | 0,8064 |
| XGBoost ajustado | 0,2025 | 0,8526 | 0,3333 | 0,9757 | 0,7032 |

O Random Forest apresentou o maior F1-score e a maior Precision.

O XGBoost original apresentou o maior Average Precision e um Recall superior ao Random Forest.

O XGBoost ajustado apresentou o maior Recall, mas também gerou mais falsos positivos.

## 6. Ajuste do threshold

Foi testada a redução do threshold do XGBoost original de 0,5 para 0,3.

Resultados:

| Indicador | Threshold 0,5 | Threshold 0,3 |
|---|---:|---:|
| Precision | 0,6063 | 0,4202 |
| Recall | 0,8105 | 0,8316 |
| F1-score | 0,6937 | 0,5621 |
| Falsos positivos | 50 | 109 |
| Fraudes não identificadas | 18 | 16 |

A redução do threshold aumentou o Recall de forma limitada, mas elevou os falsos positivos.

Portanto, a alteração não trouxe um ganho geral de desempenho. Ela representa uma escolha operacional que depende do custo associado aos falsos alertas e às fraudes não identificadas.

## 7. Explicabilidade com Feature Importance e SHAP

A análise de Feature Importance do XGBoost destacou principalmente:

- V14
- V10
- V4
- V8
- V12

A análise global SHAP também destacou V14, seguida de V4, V12, V10 e V11.

Na análise individual de uma transação fraudulenta, V14, V10 e V12 apresentaram as maiores contribuições positivas para a previsão de fraude.

A transação analisada tinha classe real igual a 1 e recebeu probabilidade estimada de fraude de 99,9608%.

As variáveis V1 a V28 são componentes anonimizados do dataset. Portanto, não é possível atribuir a elas interpretações de negócio específicas com as informações disponíveis.

## 8. Conclusão

O experimento demonstra que a avaliação de modelos para detecção de fraude exige mais do que observar a acurácia ou o ROC AUC.

O Random Forest apresentou o melhor F1-score, enquanto o XGBoost original apresentou o maior Average Precision e um Recall elevado.

O ajuste do XGBoost pelo Recall aumentou a identificação de fraudes, mas provocou um aumento expressivo de falsos positivos.

Assim, a seleção do modelo deve considerar o equilíbrio entre a detecção de fraudes e o custo operacional de investigar transações legítimas.

## 9. Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## 10. Execução

O projeto foi desenvolvido em notebook Python no Google Colab.



A base de dados é carregada diretamente pela URL pública do dataset. O arquivo CSV não precisa ser armazenado no repositório.

Para reproduzir o experimento, execute as células do notebook em sequência.
