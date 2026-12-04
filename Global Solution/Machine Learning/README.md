<div align="center">

# 📈 Análise Estatística das Ações FAANG

**Preços de fechamento e volume negociado de Amazon, Apple, Facebook, Google e Netflix**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-4c72b0)
![Registros](https://img.shields.io/badge/registros-26.565-success)
![FIAP](https://img.shields.io/badge/FIAP-Ci%C3%AAncia%20da%20Computa%C3%A7%C3%A3o-ED145B)

[📄 Relatório Estatístico completo](https://github.com/thvdora/fiap-labs-2026/blob/9f78c855ca5092472d7ac00f8878b4abcbc0e40c/Global%20Solution/Machine%20Learning/Relatorio%20Estatistico%20FAANG.pdf)

</div>

---

## 🎯 Objetivo

Registros isolados de bolsa não mostram o comportamento histórico das ações. Este projeto organiza **26.565 pregões** de cinco big techs e usa estatística descritiva para:

- 🔍 **Comparar** as empresas (nível de preço, dispersão e intensidade de negociação)
- 📌 **Identificar** concentrações e valores extremos
- 🧱 **Servir de base** para análises mais profundas (retornos, volatilidade)

**Fonte dos dados:** [FAANG Complete Stock Data (Kaggle)](https://www.kaggle.com/datasets/aayushmishra1512/faang-complete-stock-data)

---

## 🗂️ A base de dados

| Empresa | Início | Final | Registros |
|---|---|---|---:|
| 🟠 Amazon | 15/05/1997 | 14/08/2020 | 5.852 |
| 🍎 Apple | 12/12/1980 | 01/09/2020 | 10.015 |
| 🔵 Facebook | 18/05/2012 | 18/08/2020 | 2.076 |
| 🔴 Google | 19/08/2004 | 04/09/2020 | 4.041 |
| 🎬 Netflix | 23/05/2002 | 03/08/2020 | 4.581 |
| | | **Total** | **26.565** |

**Variáveis:** `Date`, `Open`, `High`, `Low`, `Close`, `Adj Close` (USD), `Volume` (nº de ações) e `Company` (criada no tratamento).

---

## 🧹 Pipeline

```mermaid
flowchart LR
    A["5 CSVs originais"] --> B["01 Inspeção<br/>e limpeza"]
    B --> C[("FAANG_consolidado.csv<br/>26.565 linhas")]
    C --> D["02 Distribuição<br/>de frequências"]
    C --> E["03 Gráfico e<br/>histograma"]
    C --> F["04 Análise<br/>univariada"]
    D --> G["📄 Relatório"]
    E --> G
    F --> G
```

**Tratamento realizado:** 6 valores ausentes (1 linha da Apple) removidos → coluna `Company` criada → 5 bases unificadas → `Date` convertida para data.
**Resultado:** 0 valores ausentes, 0 linhas duplicadas, 0 duplicidades de empresa + data.

---

## 📊 Resultados

### Preço de fechamento ao longo do tempo

![Preços de fechamento FAANG](https://github.com/thvdora/fiap-labs-2026/blob/e57d3e0d33a940767a3305f49dcac568fcc530de/Global%20Solution/Machine%20Learning/img/grafico_close.png)

### Distribuição do volume negociado

![Histograma do volume](https://github.com/thvdora/fiap-labs-2026/blob/e57d3e0d33a940767a3305f49dcac568fcc530de/Global%20Solution/Machine%20Learning/img/histograma_volume.png)

> 96,18% dos pregões ficaram abaixo de ~742 milhões de ações. Poucos pregões extremos (a maioria da Apple) formam a cauda longa à direita.

### Preço de fechamento (USD)

| | Amazon | Apple | Facebook | Google | Netflix |
|---|---:|---:|---:|---:|---:|
| Média | 377,50 | 9,02 | 117,41 | **534,00** | 78,07 |
| Mediana | 83,60 | 0,44 | 117,77 | 342,18 | 15,32 |
| Máximo | **3.225,00** | 134,18 | 268,44 | 1.717,39 | 548,73 |
| Desvio padrão | **596,24** | 16,87 | 61,58 | 383,28 | 118,42 |
| Coef. de variação | 157,94% | **187,02%** | **52,45%** | 71,78% | 151,68% |

### Volume negociado (ações)

| | Amazon | Apple | Facebook | Google | Netflix |
|---|---:|---:|---:|---:|---:|
| Média | 7,51 mi | **341,32 mi** | 32,66 mi | 6,91 mi | 17,61 mi |
| Mediana | 5,65 mi | 228,54 mi | 23,73 mi | 4,19 mi | 11,55 mi |
| Desvio padrão | 7,28 mi | **342,64 mi** | 29,06 mi | 7,90 mi | 19,71 mi |
| Coef. de variação | 96,87% | 100,39% | **88,98%** | **114,26%** | 111,95% |

---

## 💡 Principais conclusões

- 📉 **Média ≠ mediana** em Amazon, Apple e Netflix: valores altos puxam a média (assimetria positiva).
- ⚖️ **Facebook** é o mais regular: média e mediana próximas e menor coeficiente de variação nos preços (52,45%).
- 🍎 **Apple** tem a maior dispersão relativa nos preços (187,02%) e o maior volume médio (~341 mi de ações por pregão).
- 🔎 **Google** tem a maior dispersão relativa no volume (114,26%).
- 📏 **Desvio padrão depende da escala**: a Amazon tem o maior desvio absoluto, mas isso não significa maior risco.

---

## 🛠️ Scripts

| Arquivo | O que faz |
|---|---|
| [`01_inspecao_base.py`](./01_inspecao_base.py) | Inspeciona as 5 bases, trata ausentes, cria `Company` e gera o CSV consolidado |
| [`02_distribuicao_frequencias.py`](./02_distribuicao_frequencias.py) | Tabelas de frequência absoluta e relativa (10 classes) para `Volume` e `Close` |
| [`03_grafico.py`](./03_grafico.py) | Gráfico de linhas do preço de fechamento por empresa |
| [`03_histograma.py`](./03_histograma.py) | Histograma do volume negociado |
| [`04_analise_univariada.py`](./04_analise_univariada.py) | Média, mediana, moda, variância, desvio padrão, CV e quartis, **implementados manualmente** |

---

## ▶️ Como executar

**Requisitos:** Python 3 com `pandas`, `matplotlib` e `seaborn`.

```bash
pip install pandas matplotlib seaborn
```

Execute os scripts **dentro da pasta do projeto** (os caminhos dos CSVs são relativos), na ordem numérica:

```bash
python 01_inspecao_base.py
python 02_distribuicao_frequencias.py
python 03_grafico.py
python 03_histograma.py
python 04_analise_univariada.py   # pede o nome da empresa: Amazon, Apple, Facebook, Google ou Netflix
```

<details>
<summary>Exemplo de saída do <code>04_analise_univariada.py</code> (Apple, preço de fechamento)</summary>

```text
Empresa: Apple | Registros: 10015

--- Preços de fechamento ---
Média:         9.02
Mediana:       0.44
Moda:          [0.399554]
Máximo:        134.18
Mínimo:        0.05
Amplitude:     134.13
Variância:     284.51
Desvio padrão: 16.87
Coeficiente de variação: 187.02%
Q1 (25%): 0.27
Q2 (50%): 0.44
Q3 (75%): 10.10
```
</details>

---

## 📁 Estrutura do projeto

```text
Machine Learning/
├── Dados originais/
│   ├── Amazon.csv · Apple.csv · Facebook.csv · Google.csv · Netflix.csv
├── Dados tratados/
│   └── FAANG_consolidado.csv
├── img/                               # gráficos usados neste README
│   ├── grafico_close.png
│   └── histograma_volume.png
├── 01_inspecao_base.py
├── 02_distribuicao_frequencias.py
├── 03_grafico.py
├── 03_histograma.py
├── 04_analise_univariada.py
├── Relatorio Estatistico FAANG.pdf
└── README.md
```

---

## ⚠️ Limitações

- Foi usado o preço `Close` **sem ajuste** para desdobramentos de ações (*splits*).
- Os períodos das empresas **não foram padronizados**: cada uma usa todo o histórico disponível.
- Os preços estão em escalas diferentes, então a distribuição consolidada mistura as cinco séries.
- Os indicadores descrevem o passado e **não** indicam retorno futuro nem recomendação de investimento.

**Próximos passos:** detectar valores extremos, gráficos por empresa e análise de retornos percentuais e volatilidade.

---

## 👩‍💻 Autoria

| | |
|---|---|
| **Aluna** | Isadora Soares Couto — RM 576852 |
| **Curso** | Ciência da Computação — FIAP |
| **GitHub** | [@thvdora](https://github.com/thvdora) |
