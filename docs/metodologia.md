# Metodologia

Este documento resume as secoes metodologicas e de resultados do artigo `docs/artigo_final.pdf`.

## Area de estudo e pontos amostrais

O estudo foi conduzido no bioma Cerrado, com foco em Campos Alagados e Areas Pantanosas. Foram selecionados 20 pontos de amostragem localizados em areas classificadas como Formacao Pantanosa na Colecao 9 do MapBiomas. A selecao considerou pontos com alta frequencia de queimadas, com registros superiores a 20 eventos no periodo de 1985 a 2022, conforme a camada de frequencia da Colecao 3.0 do MapBiomas Fogo.

A maior parte dos pontos esta em Mato Grosso e Tocantins, com um ponto no Maranhao. O artigo referencia as coordenadas, estado, classe MapBiomas e recorrencia na Tabela 1, em sistema geodesico SIRGAS 2000.

## Fontes de dados

- NDVI: obtido pela plataforma SATVeg da Embrapa Agricultura Digital, a partir do produto MODIS MOD13Q1, com resolucao espacial de 250 m e composicao temporal de 16 dias.
- LST: extraida do produto MODIS MOD11A2 por meio do Google Earth Engine, com resolucao espacial de 1 km e composicao temporal de 8 dias.
- Area queimada: obtida da Colecao 3.0 do MapBiomas Fogo, baseada em cicatrizes de queimadas derivadas de imagens Landsat com 30 m de resolucao.

O periodo analisado e mensal, de fevereiro de 2000 a dezembro de 2023, totalizando 287 observacoes.

## Pre-processamento

O NDVI passou por pre-filtragem para remocao de inconsistencias associadas a nuvens e artefatos visuais, com apoio dos metadados de qualidade do SATVeg. A LST foi convertida de Kelvin para graus Celsius. As series foram agregadas para medias mensais por ponto de amostragem.

As variaveis foram normalizadas para o intervalo `[0, 1]` com Min-Max Scaling, usando `sklearn.preprocessing.MinMaxScaler`, para equilibrar escalas antes da modelagem.

## Modelagem

Foram avaliados tres grupos de modelos:

- Regressao Linear Simples (RLS), aplicada separadamente para NDVI e LST.
- Regressao Linear Multipla (RLM), combinando NDVI e LST.
- K-Nearest Neighbors Regressor (KNN), modelo nao parametrico para capturar relacoes nao lineares entre NDVI, LST e area queimada.

## Split temporal

O conjunto possui 287 observacoes mensais. Para validacao cronologica, foi usado cutoff em `01/10/2016`, resultando em:

| Conjunto | Periodo | n |
|---|---|---:|
| Treino | fev/2000 a set/2016 | 200 |
| Teste | out/2016 a dez/2023 | 87 |

A escolha por split temporal evita vazamento temporal que ocorreria com embaralhamento aleatorio em series temporais.

## Justificativa do k = 9

O artigo justifica `k = 9` por duas abordagens complementares:

- Heuristica baseada em `sqrt(n) / 2`, aproximando o valor para o impar mais proximo.
- Analise de sensibilidade para valores de `k` entre 3 e 15, com desempenho estavel no intervalo investigado.

Observacao de auditoria do codigo: na reproducao direta do notebook atual, a varredura de k entre 3 e 15 indicou valores muito proximos e estabilidade geral; o melhor valor numerico no arquivo atual pode variar conforme a metrica e o split considerado. A logica original nao foi alterada nesta reorganizacao.

## Metricas

As metricas usadas foram:

- R2: coeficiente de determinacao.
- MSE: erro medio quadratico.
- MAE: erro absoluto medio, reportado para o KNN validado.
- RMSE: raiz do erro medio quadratico, reportado para o KNN validado.

## Resultados principais reportados

| Modelo | n | R2 | MSE | Abordagem |
|---|---:|---:|---:|---|
| RLS - NDVI | 287 | 0,575 | 0,008 | Descritiva |
| RLS - LST | 287 | 0,667 | 0,006 | Descritiva |
| RLM - NDVI + LST | 287 | 0,696 | 0,005 | Descritiva |
| RLM validada | 87 | 0,7437 | 0,0031 | Validacao cronologica |
| KNN (k = 9) validado | 87 | 0,8135 | 0,0023 | Validacao cronologica |

Metricas adicionais reportadas para o KNN validado: MAE = 0,02709 e RMSE = 0,04784.
