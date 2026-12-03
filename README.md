# Morfologia Diacrônica e Vulnerabilidade Patrimonial em São Paulo (1996–2026)
### Diachronic Urban Morphology and Built Heritage Vulnerability in São Paulo (1996–2026)
[![DOI](https://zenodo.org/badge/github/1482707924.svg)](https://doi.org/10.5281/zenodo.24801080)


**Autor / Author:** Marcos Virgílio da Silva (Arquiteto e Urbanista | Centro Universitário Belas Artes de São Paulo / Planta Consultoria e Assessoria)  
**Licença do Código / Code License:** MIT  
**Licença dos Dados Derivados / Dataset License (OSF):** Creative Commons Attribution 4.0 International (CC-BY 4.0)

---

## 1. Visão Geral / Overview

Este repositório contém o pipeline computacional completo (ETL, estatística descritiva ponderada, geoprocessamento topológico e econometria espacial) desenvolvido para mensurar três décadas de transformação do estoque edificado em São Paulo (1996–2026) e identificar conjuntos históricos não protegidos submetidos à pressão de renovação imobiliária.

A metodologia processa **17,53 milhões de registros cadastrais do IPTU** em seis exercícios fiscais (`1996`, `2002`, `2006`, `2013`, `2019` e `2026`), vinculando-os a **62.222 quadras fiscais** e **96 distritos administrativos** com cobertura espacial superior a **99,5%**.

### Principais Achados Empíricos
* **Autocorrelação Espacial:** O estoque edificado anterior a 1960 apresenta forte concentração territorial (**Índice de Moran Global $I = 0,4575$**, $z = 196,90$, $p = 0,001$), mais que o dobro da intensidade de aglomeração observada na variação da idade média entre 1996 e 2026 (**$I = 0,2116$**, $z = 87,73$, $p = 0,001$).
* **Passivo Patrimonial Descoberto:** Foram identificadas **56 quadras fiscais em Vulnerabilidade Crítica (Classe 1)** — com mais de 40% de área construída anterior a 1960, pressão direta de Zonas Eixo de Estruturação da Transformação Urbana (`ZEU`, Lei nº 18.177/2024) ou vizinhança em verticalização ativa, e ausência total de tombamento ou área envoltória.
* **Geografia do Risco:** **87,5% (49 de 56)** das quadras críticas integram clusters espaciais contínuos (`HH` no LISA), concentrando-se no distrito do **Ipiranga** (12 quadras / 45.495 m²) e no **arco ferroviário-industrial sudeste** composto por Brás, Cambuci, Mooca, Belém e Vila Prudente (17 quadras / 157.601 m²).
* **Enclaves Residuais:** O modelo LISA isolou **138 enclaves históricos (`4. HL`)** — quadras remanescentes encravadas no interior de corredores amplamente verticalizados.

---

## 2. Arquitetura do Pipeline (Seções 1 a 16)

| Etapa | Seções | Descrição Técnica | Principais Entregáveis |
| :--- | :--- | :--- | :--- |
| **1. Engenharia de Dados e Dicionário Espacial** | Seções 1–5 | Higienização dos CSVs brutos do IPTU, construção da chave composta `SETOR` + `QUADRA` sobre a malha do GeoSampa e conversão para formato colunar `.parquet` (compressão Snappy). | `lookup_setor_quadra_distrito.csv` e 6 arquivos `iptu_AAAA.parquet` |
| **2. Análise Macro e Ciclos Regulatórios** | Seções 6–10 | Cálculo de idade média ponderada pela área construída, desvio padrão ponderado, mediana, IQR, ano modal, assimetria, classificação em 4 quadrantes morfológicos, ritmo anualizado por ciclo e atlas decenal. | `painel_final_estatistico_distritos_sp.csv`, `curvas_quinquenais_tipologia.png`, `atlas_histogramas_96_distritos.pdf` |
| **3. Microescala e Matriz de Vulnerabilidade** | Seções 11–14 | Agregação por quadra fiscal, cálculo de erosão do estoque pré-1960, contiguidade com frentes de renovação (`touches`), cruzamento topológico (`buffer -2m`) com 8 camadas regulatórias e delimitação de manchas contínuas. | `quadras_matriz_risco_patrimonial.gpkg`, `manchas_prioritarias_inventario.gpkg`, `dossie_completo_campo_logradouros.csv`, `caderno_pranchas_top15_manchas.pdf` |
| **4. Econometria Espacial (Moran / LISA)** | Seções 15–16 | Matriz de pesos espaciais KNN ($k=8$), cálculo do Índice de Moran Global e Local (999 permutações de Monte Carlo, $p < 0,05$) e extração cadastral dos 138 enclaves históricos (`4. HL`). | `quadras_lisa_autocorrelacao.gpkg`, `enclaves_historicos_HL.gpkg`, `dossie_enclaves_historicos_HL.xlsx` |

---

## 3. Como Reproduzir

1. Instale as dependências listadas em `requirements.txt`:
   ```bash
   pip install -r requirements.txt
