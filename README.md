# Campos Alagados e Areas Pantanosas como Bioindicadores de Perigo de Incendio no Cerrado

Este projeto organiza o pipeline de dados e modelos do estudo de Iuri Gabriel Meris, Heloisa Cristine Hahn e Celso Voos Viera sobre campos alagados e areas pantanosas como bioindicadores de perigo de incendio no Cerrado. O estudo utiliza NDVI e Temperatura da Superficie Terrestre (LST) como variaveis-chave, com dados mensais de 20 pontos amostrais em Formacao Pantanosa entre fevereiro de 2000 e dezembro de 2023. Foram avaliados modelos de Regressao Linear Simples, Regressao Linear Multipla e K-Nearest Neighbors Regressor (KNN), com destaque para o KNN (k = 9), que atingiu R2 = 0,8135 no conjunto de teste.

## Estrutura

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── _INVENTORY.md
├── _PATHS_TO_REFACTOR.md
├── _REORG_REPORT.md
├── data/
│   ├── raw/
│   │   ├── lst/
│   │   ├── mapbiomas/
│   │   ├── satveg/
│   │   └── temp_precp/
│   ├── processed/
│   └── README.md
├── docs/
│   ├── artigo_final.pdf
│   └── metodologia.md
├── notebooks/
│   ├── 01_formatacao.ipynb
│   ├── 02_regressoes_correlacao.ipynb
│   ├── 03_knn_regressor.ipynb
│   └── archive/
├── outputs/
│   ├── figures/
│   └── tables/
├── src/
│   ├── controller/
│   ├── service/
│   └── utils/
└── archive/
```

## Como reproduzir

1. Criar e ativar um ambiente virtual:

```bash
python -m venv .venv
.venv\Scripts\activate
```

2. Instalar dependencias:

```bash
pip install -r requirements.txt
```

3. Rodar os notebooks em ordem:

```text
notebooks/01_formatacao.ipynb
notebooks/02_regressoes_correlacao.ipynb
notebooks/03_knn_regressor.ipynb
```

Nota: a reorganizacao preservou a logica original. Alguns notebooks ainda contem caminhos hardcoded antigos, como `formatado\DADOS_FINAL_normalizado.csv`; esses pontos estao listados em `_PATHS_TO_REFACTOR.md` e devem ser ajustados em uma refatoracao posterior.

## Como estender com dados recentes

Coloque novos CSVs brutos em `data/raw/`, mantendo a separacao por fonte: `satveg/` para NDVI, `lst/` para LST, `mapbiomas/` para area queimada e `temp_precp/` para temperatura/precipitacao. Depois, rode `notebooks/01_formatacao.ipynb` para reprocessar os dados e gerar os arquivos em `data/processed/`.

Ao incluir 2024 ou anos posteriores, reavalie o split temporal. O cutoff atual usado no KNN e descrito no artigo e `2016-10-01`, resultando em 200 observacoes de treino e 87 de teste para o periodo fevereiro/2000 a dezembro/2023. Com novos meses, o tamanho do teste mudara e pode ser necessario redefinir a estrategia de validacao.

## Variaveis-chave

- `ndvi`: Indice de Vegetacao por Diferenca Normalizada, derivado do SATVeg/MOD13Q1.
- `lst`: Temperatura da Superficie Terrestre, derivada do MODIS MOD11A2 via Google Earth Engine.
- `area_queima_cerrado`: area queimada mensal agregada, baseada no MapBiomas Fogo Colecao 3.

## Modelos e resultados principais

- Regressao Linear Simples com NDVI: R2 = 0,575.
- Regressao Linear Simples com LST: R2 = 0,667.
- Regressao Linear Multipla com NDVI + LST: R2 = 0,696 no conjunto completo; R2 = 0,7437 no teste cronologico.
- KNN Regressor com NDVI + LST, k = 9: R2 = 0,8135 no teste cronologico.

## Citacao

MERIS, Iuri Gabriel; HAHN, Heloisa Cristine; VIERA, Celso Voos. Campos Alagados e Areas Pantanosas como bioindicadores de Perigo de Incendio no Cerrado: Uma Abordagem de Machine Learning. 2026.
