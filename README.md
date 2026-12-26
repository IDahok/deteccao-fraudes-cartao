# Detecção de fraudes em cartões de crédito

Das 284.807 transações da [base pública](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv), apenas 492 são fraudes (0,1727%). Classificar todas as compras como normais daria 99,8273% de acurácia e deixaria passar todas as fraudes.

Por isso, a comparação prioriza o **recall** da classe 1, a fração de fraudes detectadas. A **precisão** indica que fração dos alertas corresponde a fraudes reais. O **F1** combina as duas medidas pela média harmônica.

## Como executar no Google Colab

1. Baixe o [notebook fraudes.ipynb](./fraudes.ipynb).
2. No [Google Colab](https://colab.research.google.com/), abra **Arquivo → Fazer upload de notebook** e selecione o arquivo.
3. Selecione **Ambiente de execução → Executar tudo**. O pandas lê o CSV diretamente pela URL.

O notebook inclui as saídas da execução local em Python 3.12.10, com NumPy 2.5.5, pandas 3.1.2, scikit-learn 1.10.0, Matplotlib 3.11.2, XGBoost 3.5.0 e SHAP 0.54.1. Outras versões podem produzir pequenas diferenças.

## Preparação e comparação

A transformação `np.log1p` reduz a influência de valores extremos de `Amount` e preserva o zero. A divisão estratificada reservou 80% das linhas para treino e 20% para teste, com semente 42. O `StandardScaler` foi ajustado no treino para a regressão logística. Os modelos de árvores usaram os atributos sem padronização. O Random Forest recebeu `class_weight="balanced"` para dar mais peso à classe rara.

No teste, com 56.962 transações, 98 fraudes e limiar de 0,5, os três modelos apresentaram os seguintes resultados para a classe de fraude.

| Modelo | Recall | Precisão | F1 | Fraudes detectadas | Alertas falsos |
|---|---:|---:|---:|---:|---:|
| Regressão logística | 65,31% | 83,12% | 73,14% | 64 | 13 |
| Random Forest | 79,59% | 89,66% | 84,32% | 78 | 9 |
| XGBoost | 79,59% | 89,66% | 84,32% | 78 | 9 |

Os dois modelos de árvores empataram nesse limiar. Cada um deixou passar 20 fraudes. O notebook apresenta os relatórios de classificação e as curvas ROC e de precisão e recall. Esta última mostra como a proporção de alertas corretos varia com a detecção da classe rara.

## Escolha do limiar da regressão logística

O `GridSearchCV` comparou três intensidades de regularização em cinco divisões estratificadas do treino. O `Pipeline` ajustou a padronização dentro de cada divisão. A configuração escolhida pelo recall médio foi `C=1` (equivalente a `alpha=1`).

Para medir o efeito do limiar, usei previsões de validação cruzada sobre as 394 fraudes do treino. Cada previsão veio de um ajuste que excluiu a divisão daquela transação.

| Limiar | Recall | Precisão | F1 | Fraudes detectadas | Alertas falsos |
|---|---:|---:|---:|---:|---:|
| 0,5 | 63,96% | 87,50% | 73,90% | 252 | 36 |
| **0,3** | **68,27%** | 83,80% | **75,24%** | **269** | 52 |

Escolhi **0,3 para a regressão logística** por priorizar a detecção. Dos 33 alertas adicionais, 17 eram fraudes e 16 eram compras normais. Como as tabelas usam conjuntos diferentes, a comparação entre limiares vale apenas dentro desta segunda tabela.

## Explicação com SHAP

Na regressão logística ajustada, V4, V10 e V14 tiveram as maiores contribuições absolutas médias no teste. Na transação de índice 77348, V14, V10 e V16 elevaram a pontuação de fraude, enquanto Amount e V13 a reduziram. A probabilidade estimada chegou a **59,41%**. Essa fraude confirmada geraria alerta em ambos os limiares.

As variáveis V1 a V28 foram transformadas por PCA. O SHAP explica como o modelo usou essas componentes, mas não permite identificar comportamentos específicos do titular.

## Decisões próprias e limitações

Na adaptação do roteiro da DIO, quantifiquei o custo da mudança de limiar em alertas falsos com previsões de validação cruzada. Também conferi se a soma das contribuições SHAP com o valor de referência, convertida em probabilidade, reproduzia a previsão do pipeline.

A divisão por linha pode distribuir registros duplicados entre treino e teste. A escolha do limiar reutilizou as divisões da busca, o que pode favorecer os resultados de validação. Como o teste já foi consultado na comparação inicial, não há uma avaliação independente adicional do limiar escolhido.
