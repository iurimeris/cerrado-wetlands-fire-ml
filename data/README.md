# Data

Este diretorio separa dados brutos (`data/raw/`) e dados processados (`data/processed/`) usados no estudo sobre campos alagados e areas pantanosas como bioindicadores de perigo de incendio no Cerrado.

## Fontes

- SATVeg/Embrapa, produto MODIS MOD13Q1: series temporais de NDVI, resolucao espacial de 250 m e composicao temporal de 16 dias.
- Google Earth Engine/MODIS MOD11A2: Temperatura da Superficie Terrestre (LST), resolucao espacial de 1 km e composicao de 8 dias.
- MapBiomas Fogo Colecao 3.0: cicatrizes de areas queimadas mensais no territorio brasileiro, a partir de imagens Landsat de 30 m.
- Dados climaticos complementares: temperatura e precipitacao mensais usadas no processamento inicial.

## Periodo

O dataset consolidado cobre fevereiro/2000 a dezembro/2023, totalizando 287 observacoes mensais unicas.

## Dados brutos

| Arquivo/diretorio | Fonte | Descricao |
|---|---|---|
| `raw/satveg/satveg_planilha*.xlsx` | SATVeg/MOD13Q1 | Planilhas de NDVI dos 20 pontos amostrais. |
| `raw/satveg/satveg_planilha (4).zip` | SATVeg/MOD13Q1 | Arquivo legado associado aos dados SATVeg. |
| `raw/lst/LST_bruto.csv` | MODIS MOD11A2 via Google Earth Engine | Serie bruta de LST. |
| `raw/mapbiomas/queima_mapbiomas.csv` | MapBiomas Fogo Colecao 3.0 | Area queimada mensal. |
| `raw/temp_precp/temp_precp_bruto.csv` | Dados climaticos | Temperatura e precipitacao brutas. |

## Dados processados

| Arquivo | Descricao |
|---|---|
| `processed/ndvi.csv` | Serie mensal processada de NDVI. |
| `processed/LST_media_mensal.csv` | Media mensal de LST. |
| `processed/temp_precp_media_mensal.csv` | Temperatura e precipitacao agregadas mensalmente. |
| `processed/queima.csv` | Area queimada mensal processada. |
| `processed/DADOS_FINAL.csv` | Dataset consolidado antes da normalizacao. |
| `processed/DADOS_FINAL_normalizado.csv` | Dataset consolidado com Min-Max Scaling aplicado. |
| `processed/meu_dataframe.csv` | Export legado do dataframe processado. |

## Colunas principais

- `ano`: ano da observacao.
- `mes`: mes da observacao.
- `ndvi`: Indice de Vegetacao por Diferenca Normalizada.
- `lst`: Temperatura da Superficie Terrestre.
- `area_queima_cerrado`: area queimada mensal agregada para o Cerrado nos pontos amostrais.
- `temperatura`: temperatura climatica agregada.
- `precipitacao`: precipitacao agregada.

## Tratamento aplicado

O arquivo `DADOS_FINAL_normalizado.csv` foi gerado com Min-Max Scaling para as colunas `lst`, `ndvi`, `temperatura`, `precipitacao` e `area_queima_cerrado`, mantendo `ano` e `mes` sem normalizacao. O ajuste do `MinMaxScaler` foi aplicado ao dataset completo no notebook original.

## Pontos amostrais

Foram usados 20 pontos em Formacao Pantanosa, selecionados com recorrencia superior a 20 queimadas entre 1985 e 2022. As coordenadas, estados, classe MapBiomas e recorrencia constam na Tabela 1 do artigo em `docs/artigo_final.pdf`.
