# Paths to Refactor

Esta reorganizacao preservou a logica dos notebooks. Portanto, caminhos hardcoded antigos foram mantidos e devem ser ajustados em uma refatoracao posterior.

## `notebooks/01_formatacao.ipynb`

| Linha aproximada | Caminho atual | Destino novo sugerido |
|---:|---|---|
| 189 | `formatado/ndvi.csv` | `data/processed/ndvi.csv` |
| 246 | `formatado/LST_media_mensal.csv` | `data/processed/LST_media_mensal.csv` |
| 304 | `C:\Users\iurim\Desktop\ARTIGO_CERRADO\00 dados\temp_precp\temp_precp_bruto.csv` | `data/raw/temp_precp/temp_precp_bruto.csv` |
| 307 | `formatado/temp_precp_media_mensal.csv` | `data/processed/temp_precp_media_mensal.csv` |
| 340 | `queimadas_mapbiomas\queima_mapbiomas.csv` | `data/raw/mapbiomas/queima_mapbiomas.csv` |
| 363 | `formatado\queima.csv` | `data/processed/queima.csv` |
| 414 | `...\formatado\LST_media_mensal.csv` | `data/processed/LST_media_mensal.csv` |
| 415 | `...\formatado\ndvi.csv` | `data/processed/ndvi.csv` |
| 416 | `...\formatado\temp_precp_media_mensal.csv` | `data/processed/temp_precp_media_mensal.csv` |
| 417 | `...\formatado\queima.csv` | `data/processed/queima.csv` |
| 708 | `formatado\DADOS_FINAL.csv` | `data/processed/DADOS_FINAL.csv` |
| 754 | `formatado\DADOS_FINAL_normalizado.csv` | `data/processed/DADOS_FINAL_normalizado.csv` |

## `notebooks/02_regressoes_correlacao.ipynb`

| Linha aproximada | Caminho atual | Destino novo sugerido |
|---:|---|---|
| 310 | `formatado\DADOS_FINAL_normalizado.csv` | `data/processed/DADOS_FINAL_normalizado.csv` |
| 1454 | `meu_dataframe.csv` | `data/processed/meu_dataframe.csv` |
| 1858 | `df_regressao_simples_ndvi_mes.csv` | `outputs/tables/df_regressao_simples_ndvi_mes.csv` |
| 2636 | `resultados_RLMultipla.csv` | `outputs/tables/resultados_RLMultipla.csv` |
| 2851 | `resultados_RLMultipla.csv` | `outputs/tables/resultados_RLMultipla.csv` |
| 3417 | `/content/P1-QUEIMA.csv` | mover para `data/raw/` se esse experimento for mantido |

## `notebooks/03_knn_regressor.ipynb`

| Linha aproximada | Caminho atual | Destino novo sugerido |
|---:|---|---|
| 140 | `formatado\DADOS_FINAL_normalizado.csv` | `data/processed/DADOS_FINAL_normalizado.csv` |
| 1023 | `predicoes_com_data.csv` | `outputs/tables/predicoes_com_data.csv` |
| 2300 | `/content/predicoes_com_data.csv` | `outputs/tables/predicoes_com_data.csv` |

## `notebooks/archive/*.ipynb`

| Arquivo | Caminho atual | Destino novo sugerido |
|---|---|---|
| `random_forest.ipynb` | `formatado\DADOS_FINAL.csv` | `data/processed/DADOS_FINAL.csv` |
| `pycaret.ipynb` | `formatado\DADOS_FINAL_normalizado.csv` | `data/processed/DADOS_FINAL_normalizado.csv` |
