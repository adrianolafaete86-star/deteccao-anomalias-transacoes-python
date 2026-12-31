# Detecção de Fraudes em Transações de Cartão de Crédito

Projeto de Machine Learning para identificar transações fraudulentas em uma base pública. O foco está na classe rara (fraude), usando recall, precisão e F1 como métricas centrais.

## Problema

A base possui uma proporção muito pequena de fraudes em comparação com transações normais. A acurácia pode ser enganosa: prever quase tudo como normal pode gerar uma pontuação alta sem detectar fraudes relevantes.

## Dados

O notebook carrega os dados diretamente de:
`https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`

O CSV não deve ser versionado no GitHub. `V1` a `V28` são componentes transformados por PCA; `Time` representa o tempo, `Amount` o valor e `Class` indica 1 para fraude e 0 para normal.

## Preparação

- Carregamento e exploração com pandas.
- Transformação `np.log1p` em `Amount`.
- Separação treino/teste estratificada.
- Padronização com `StandardScaler` dentro de pipelines para evitar vazamento.

## Modelos e avaliação

O notebook compara Regressão Logística, Random Forest e XGBoost. Também usa `GridSearchCV` com recall como critério. São apresentados precisão, recall e F1 da classe fraude, ROC-AUC, Average Precision, matrizes de confusão e curvas ROC e Precisão-Recall.

## Limiar e explicabilidade

Compara os limiares 0,50 e 0,30. Investiga importância por permutação e usa SHAP para explicações globais e locais do Random Forest.

## Como executar

1. Abra [Google Colab](https://colab.research.google.com/).
2. Envie `deteccao_fraudes_cartao_credito.ipynb`.
3. Execute as células em ordem.
4. Aguarde o carregamento dos dados e o treinamento.
5. Salve o notebook com as saídas, tabelas e gráficos.
6. Atualize a tabela abaixo com os resultados efetivos.

## Resultados

Preencha após executar o notebook; nenhum resultado foi inventado.

| Modelo | Precisão fraude | Recall fraude | F1 fraude |
|---|---:|---:|---:|
| Regressão Logística | preencher | preencher | preencher |
| Random Forest | preencher | preencher | preencher |
| XGBoost | preencher | preencher | preencher |
| Regressão Logística otimizada | preencher | preencher | preencher |

## O que foi acrescentado

- Average Precision na comparação.
- Importância por permutação.
- Comparação explícita do limiar 0,50 com 0,30.
- Busca de hiperparâmetros com validação estratificada.
- Explicação SHAP global e local.

## Estrutura

- `deteccao_fraudes_cartao_credito.ipynb`
- `README.md`
- `requirements.txt`

## Dependências

Consulte `requirements.txt`. O notebook também instala XGBoost e SHAP no Google Colab.
