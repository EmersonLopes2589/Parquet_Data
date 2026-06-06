# Processamento de Dados em Parquet

Sistema para processamento, análise e manipulação de dados em formato Parquet.

## Descrição

Este projeto oferece ferramentas para trabalhar com arquivos Parquet, convertendo entre diferentes formatos (XLSX, CSV, Parquet) e realizando análises de dados.

## Arquivos Principais

- `Juntar_Tabelas.py` - Script para juntar múltiplas tabelas
- `clientes.parquet` - Dados de clientes
- `produtos.parquet` - Dados de produtos  
- `vendas.parquet` - Dados de vendas
- `preco_competidores.parquet` - Preços de competidores

## Requisitos

- Python 3.x
- Pandas
- PyArrow (para suporte a Parquet)
- Openpyxl (para Excel)

## Uso

Para juntar tabelas:
```bash
python Juntar_Tabelas.py
```

## Formatos Suportados

- Parquet (.parquet)
- Excel (.xlsx)
- SQLite (.db)
- CSV (.csv)

## Dados Inclusos

- Dados de clientes
- Catálogo de produtos
- Histórico de vendas
- Preços de competidores
