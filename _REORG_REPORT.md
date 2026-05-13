# Reorganization Report

Repository initialized in `c:\Users\iurim\Desktop\GEO\ARTIGO_CERRADO\00 dados` on 2026-05-13. There was no existing `.git` directory, so historical commits could not be preserved; all organization changes are captured in the first repository commit.

## Moves

| Before | After |
|---|---|
| `formatacao.ipynb` | `notebooks/01_formatacao.ipynb` |
| `Regrssão_Testes_de_corelação_Variaveis_MES.ipynb` | `notebooks/02_regressoes_correlacao.ipynb` |
| `KNeighborsRegressor_IURI.ipynb` | `notebooks/03_knn_regressor.ipynb` |
| `Extra_tree.ipynb` | `notebooks/archive/Extra_tree.ipynb` |
| `pycaret.ipynb` | `notebooks/archive/pycaret.ipynb` |
| `random_forest.ipynb` | `notebooks/archive/random_forest.ipynb` |
| `lst/LST_bruto.csv` | `data/raw/lst/LST_bruto.csv` |
| `temp_precp/temp_precp_bruto.csv` | `data/raw/temp_precp/temp_precp_bruto.csv` |
| `queimadas_mapbiomas/queima_mapbiomas.csv` | `data/raw/mapbiomas/queima_mapbiomas.csv` |
| `ndvi/satveg_planilha.xlsx` | `data/raw/satveg/satveg_planilha.xlsx` |
| `ndvi/satveg_planilha (1).xlsx` | `data/raw/satveg/satveg_planilha (1).xlsx` |
| `ndvi/satveg_planilha (2).xlsx` | `data/raw/satveg/satveg_planilha (2).xlsx` |
| `ndvi/satveg_planilha (3).xlsx` | `data/raw/satveg/satveg_planilha (3).xlsx` |
| `ndvi/satveg_planilha (4).xlsx` | `data/raw/satveg/satveg_planilha (4).xlsx` |
| `ndvi/satveg_planilha (5).xlsx` | `data/raw/satveg/satveg_planilha (5).xlsx` |
| `ndvi/satveg_planilha (6).xlsx` | `data/raw/satveg/satveg_planilha (6).xlsx` |
| `ndvi/satveg_planilha (7).xlsx` | `data/raw/satveg/satveg_planilha (7).xlsx` |
| `ndvi/satveg_planilha (8).xlsx` | `data/raw/satveg/satveg_planilha (8).xlsx` |
| `ndvi/satveg_planilha (9).xlsx` | `data/raw/satveg/satveg_planilha (9).xlsx` |
| `ndvi/satveg_planilha (10).xlsx` | `data/raw/satveg/satveg_planilha (10).xlsx` |
| `ndvi/satveg_planilha (11).xlsx` | `data/raw/satveg/satveg_planilha (11).xlsx` |
| `ndvi/satveg_planilha (12).xlsx` | `data/raw/satveg/satveg_planilha (12).xlsx` |
| `ndvi/satveg_planilha (13).xlsx` | `data/raw/satveg/satveg_planilha (13).xlsx` |
| `ndvi/satveg_planilha (14).xlsx` | `data/raw/satveg/satveg_planilha (14).xlsx` |
| `ndvi/satveg_planilha (15).xlsx` | `data/raw/satveg/satveg_planilha (15).xlsx` |
| `ndvi/satveg_planilha (16).xlsx` | `data/raw/satveg/satveg_planilha (16).xlsx` |
| `ndvi/satveg_planilha (17).xlsx` | `data/raw/satveg/satveg_planilha (17).xlsx` |
| `ndvi/satveg_planilha (18).xlsx` | `data/raw/satveg/satveg_planilha (18).xlsx` |
| `ndvi/satveg_planilha (19).xlsx` | `data/raw/satveg/satveg_planilha (19).xlsx` |
| `ndvi/satveg_planilha (4).zip` | `data/raw/satveg/satveg_planilha (4).zip` |
| `formatado/DADOS_FINAL.csv` | `data/processed/DADOS_FINAL.csv` |
| `formatado/DADOS_FINAL_normalizado.csv` | `data/processed/DADOS_FINAL_normalizado.csv` |
| `formatado/LST_media_mensal.csv` | `data/processed/LST_media_mensal.csv` |
| `formatado/ndvi.csv` | `data/processed/ndvi.csv` |
| `formatado/queima.csv` | `data/processed/queima.csv` |
| `formatado/temp_precp_media_mensal.csv` | `data/processed/temp_precp_media_mensal.csv` |
| `meu_dataframe.csv` | `data/processed/meu_dataframe.csv` |
| `df_regressao_multipla_WETLAND_ndvi_ANO.csv` | `outputs/tables/df_regressao_multipla_WETLAND_ndvi_ANO.csv` |
| `resultados_RLMultipla.csv` | `outputs/tables/resultados_RLMultipla.csv` |
| `NDVI_Queima.png` | `outputs/figures/NDVI_Queima.png` |
| `logs.log` | `archive/logs.log` |

## Added Files

| File | Purpose |
|---|---|
| `.gitignore` | Ignore Python/cache/env artifacts. |
| `README.md` | Project overview and reproduction guide. |
| `requirements.txt` | Dependencies inferred from notebook imports. |
| `data/README.md` | Data dictionary and provenance notes. |
| `docs/artigo_final.pdf` | Final article supplied by the user. |
| `docs/metodologia.md` | Methodology summary extracted from the article. |
| `_INVENTORY.md` | Pre-reorganization file inventory. |
| `_PATHS_TO_REFACTOR.md` | Hardcoded paths requiring future refactor. |
| `_REORG_REPORT.md` | This report. |

## Archived or Experimental Files

| File | Reason |
|---|---|
| `notebooks/archive/Extra_tree.ipynb` | Empty or experimental notebook. |
| `notebooks/archive/pycaret.ipynb` | Experimental AutoML notebook. |
| `notebooks/archive/random_forest.ipynb` | Experimental model notebook. |
| `archive/logs.log` | Runtime log, retained for traceability. |

## Integrity Notes

- `DADOS_FINAL_normalizado.csv` has 287 rows covering February/2000 to December/2023.
- The KNN notebook contains `data = df.dropna()` but continues using `df`; this logic was intentionally not changed.
- Several notebooks contain hardcoded pre-reorganization paths; see `_PATHS_TO_REFACTOR.md`.

## Suggested Next Steps

1. Refactor notebook paths to use `pathlib.Path` and the new `data/` and `outputs/` directories.
2. Re-run notebooks in order after path refactor.
3. Re-evaluate the temporal cutoff if adding 2024+ data.
4. Consider converting notebooks into reusable scripts under `src/` for a reproducible pipeline.
