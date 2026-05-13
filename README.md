# Campos Alagados e Áreas Pantanosas como Bioindicadores de Perigo de Incêndio no Cerrado

**Repositório:** `cerrado-wetlands-fire-ml`

Machine learning pipeline using NDVI, LST and burned-area data to evaluate wetland formations as fire-danger bioindicators in the Brazilian Cerrado.

Este projeto organiza o pipeline de dados e modelos do estudo de Iuri Gabriel Meris, Heloisa Cristine Hahn e Celso Voos Viera sobre campos alagados e áreas pantanosas como bioindicadores de perigo de incêndio no Cerrado. O estudo utiliza NDVI e Temperatura da Superfície Terrestre (LST) como variáveis-chave, com dados mensais de 20 pontos amostrais em Formação Pantanosa entre fevereiro de 2000 e dezembro de 2023. Foram avaliados modelos de Regressão Linear Simples, Regressão Linear Múltipla e K-Nearest Neighbors Regressor (KNN), com destaque para o KNN (k = 9), que atingiu R² = 0,8135 no conjunto de teste.

## Disponibilidade

O código, notebooks e dados processados estão disponíveis em:

https://github.com/iurimeris/cerrado-wetlands-fire-ml

## Estrutura

```text
.
|-- README.md
|-- requirements.txt
|-- .gitignore
|-- _INVENTORY.md
|-- _PATHS_TO_REFACTOR.md
|-- _REORG_REPORT.md
|-- data/
|   |-- raw/
|   |   |-- lst/
|   |   |-- mapbiomas/
|   |   |-- satveg/
|   |   `-- temp_precp/
|   |-- processed/
|   `-- README.md
|-- docs/
|   |-- artigo_final.pdf
|   `-- metodologia.md
|-- notebooks/
|   |-- 01_formatacao.ipynb
|   |-- 02_regressoes_correlacao.ipynb
|   |-- 03_knn_regressor.ipynb
|   `-- archive/
|-- outputs/
|   |-- figures/
|   `-- tables/
|-- src/
|   |-- controller/
|   |-- service/
|   `-- utils/
`-- archive/
```

## Como reproduzir

1. Criar e ativar um ambiente virtual:

```bash
python -m venv .venv
.venv\Scripts\activate
```

2. Instalar dependências:

```bash
pip install -r requirements.txt
```

3. Rodar os notebooks em ordem:

```text
notebooks/01_formatacao.ipynb
notebooks/02_regressoes_correlacao.ipynb
notebooks/03_knn_regressor.ipynb
```

Nota: a reorganização preservou a lógica original. Alguns notebooks ainda contêm caminhos hardcoded antigos, como `formatado\DADOS_FINAL_normalizado.csv`; esses pontos estão listados em `_PATHS_TO_REFACTOR.md` e devem ser ajustados em uma refatoração posterior.

## Como estender com dados recentes

Coloque novos CSVs brutos em `data/raw/`, mantendo a separação por fonte: `satveg/` para NDVI, `lst/` para LST, `mapbiomas/` para área queimada e `temp_precp/` para temperatura/precipitação. Depois, rode `notebooks/01_formatacao.ipynb` para reprocessar os dados e gerar os arquivos em `data/processed/`.

Ao incluir 2024 ou anos posteriores, reavalie o split temporal. O cutoff atual usado no KNN e descrito no artigo é `2016-10-01`, resultando em 200 observações de treino e 87 de teste para o período fevereiro/2000 a dezembro/2023. Com novos meses, o tamanho do teste mudará e pode ser necessário redefinir a estratégia de validação.

## Variáveis-chave

- `ndvi`: Índice de Vegetação por Diferença Normalizada, derivado do SATVeg/MOD13Q1.
- `lst`: Temperatura da Superfície Terrestre, derivada do MODIS MOD11A2 via Google Earth Engine.
- `area_queima_cerrado`: área queimada mensal agregada, baseada no MapBiomas Fogo Coleção 3.

## Modelos e resultados principais

- Regressão Linear Simples com NDVI: R² = 0,575.
- Regressão Linear Simples com LST: R² = 0,667.
- Regressão Linear Múltipla com NDVI + LST: R² = 0,696 no conjunto completo; R² = 0,7437 no teste cronológico.
- KNN Regressor com NDVI + LST, k = 9: R² = 0,8135 no teste cronológico.

## Citação

MERIS, Iuri Gabriel; HAHN, Heloisa Cristine; VIERA, Celso Voos. Campos Alagados e Áreas Pantanosas como bioindicadores de Perigo de Incêndio no Cerrado: Uma Abordagem de Machine Learning. 2026.
