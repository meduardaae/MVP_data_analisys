# MVP — Análise de Dados e Boas Práticas

## Anfitriões profissionais, avaliações e preço das diárias do Airbnb no Rio de Janeiro (setembro de 2026)

**Autor:** Maria Eduarda Alves Esteves

## Objetivo

Análise exploratória e pré-processamento dos 48.247 anúncios do Airbnb no Rio de Janeiro, para responder a duas perguntas:

- **H1:** Anfitriões com 5 ou mais anúncios cobram diárias diferentes das de anfitriões com um único anúncio, comparando imóveis inteiros com a mesma capacidade de hóspedes?
- **H2:** Anúncios com mais avaliações têm preço de diária diferente dos anúncios novos ou com poucas avaliações?

O trabalho é descritivo e termina na preparação dos dados e nenhum modelo é treinado.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `preparar_dados.py` | Script que foi utilizado para gerar o arquivo reduzido a partir do original do Inside Airbnb |
| `data/listings_rio_2026-09-22_reduzido.csv.gz` | Dados usados no notebook: todas as linhas do arquivo original, 23 de 90 colunas, sem dados pessoais |
| `MVP_Airbnb_Rio.ipynb` | Notebook com código, resultados, decisões e conclusões |


## Dados

- **Fonte:** Inside Airbnb — Rio de Janeiro, coleta de 22/09/2026 (licença CC BY 4.0).
  Arquivo original: https://data.insideairbnb.com/brazil/rj/rio-de-janeiro/2026-09-22/data/listings.csv.gz
- **Por que há uma cópia no repositório:** o Inside Airbnb retira coletas antigas do site. A cópia garante que a avaliação use exatamente os mesmos dados.
- **Proteção de dados:** a cópia exclui nomes de anfitriões, textos livres, fotos, links e coordenadas. Nenhum valor foi alterado.


## Estrutura do notebook

1. Problema e perguntas
2. Fonte e significado dos dados (proveniência e dicionário)
3. Ambiente e carregamento
4. Análise exploratória (qualidade, estatísticas, Figuras 1–5)
5. Pré-processamento e decisões (D1 a D4, cada uma com comparação de alternativas)
