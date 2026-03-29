# Olympics Data Lake

Projeto de Data Lake local com dados olímpicos organizado nas camadas `raw`, `bronze` e `gold`.

## Estrutura

- `raw/`: arquivos CSV originais e seus metadados JSON.
- `bronze/`: arquivos convertidos para Parquet e datasets integrados, também com metadados JSON.
- `gold/analise_medalhas/`: dataset analítico, notebook e visualização final.

## Fontes
- `olympics_historico.csv`: base histórica de medalhas olímpicas.
- `olympics_paris2024.csv`: quadro de medalhas de Paris 2024.

## Processamento
1. Leitura dos CSVs na camada raw.
2. Conversão para Parquet na camada bronze.
3. Integração entre as fontes por país.
4. Geração do quadro de medalhas em `gold/analise_medalhas`.

## Arquivos principais
- `metadata_schema.json`: estrutura padrão usada nos metadados.
- `gold/analise_medalhas/notebook.ipynb`: notebook do processo.
- `gold/analise_medalhas/medalhas_plot.png`: visualização do top 10 países.
