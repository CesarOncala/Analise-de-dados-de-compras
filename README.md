# Análise de Dados de Compras

Análise exploratória do comportamento de compra dos consumidores de uma loja online, feita em Python com pandas em um Jupyter Notebook. É um exercício de estudo em ciência de dados: o enunciado (a "missão") acompanha o notebook.

> 🇺🇸 English version below.

## Conteúdo

O notebook `missao5.ipynb` carrega `dados_compras.json` (780 compras com login, idade, sexo, item e valor) e responde, com tabelas:

- **Consumidores:** total de consumidores únicos (573).
- **Análise geral de compras:** número de itens únicos, número de compras, receita total e preço médio de compra.
- **Demografia por gênero:** contagem e percentual de compradores masculinos, femininos e "outro / não divulgado".
- **Compras por gênero:** valor total, preço médio e quantidade de compras por gênero, além do valor médio por comprador.
- **Top 5 consumidores:** número de compras, valor total e média por login.
- **Itens mais populares e mais lucrativos:** quantidade de compras, valor médio e valor total por item.

Técnicas usadas: `pd.read_json`, `drop_duplicates`, `value_counts`, `groupby` com `count`/`sum`/`mean`, montagem de `DataFrame` a partir de `Series`, `sort_values` + `head` para rankings e formatação de valores com `map`.

## Tecnologias

Python · pandas · NumPy · Jupyter Notebook

## Como rodar

```bash
pip install pandas numpy matplotlib seaborn notebook
jupyter notebook missao5.ipynb
```

O notebook foi executado com Python 3.9. Em versões recentes do pandas (2.x), chamadas como `groupby("Sexo").sum()` podem exigir `numeric_only=True` ou uma versão 1.x do pandas.

---

## 🇺🇸 English

A study project in data analysis: a Jupyter Notebook that uses pandas to analyse purchase data from an online store (`dados_compras.json`, 780 purchases). It reports the number of unique customers, overall sales figures, gender demographics, purchases by gender, the top 5 customers, and the most popular and most profitable items, using `groupby` aggregations, `value_counts` and DataFrame building.

**Run it:** `pip install pandas numpy matplotlib seaborn notebook`, then `jupyter notebook missao5.ipynb`. It was run with Python 3.9; on pandas 2.x some `groupby(...).sum()` calls may need `numeric_only=True`.
