# Fontes de Dados e Metadados Técnicos (`FONTES.md`)

Este documento descreve a proveniência, os parâmetros geodésicos, o recorte temporal e o dicionário de variáveis das bases primárias utilizadas no **Projeto_IPTU_SP**, bem como a estrutura dos produtos derivados publicados no Open Science Framework (OSF).

---

## 1. Bases Primárias Utilizadas

### 1.1 Cadastro Imobiliário Fiscal (IPTU)
* **Órgão Produtor:** Secretaria Municipal da Fazenda (SF) — Prefeitura do Município de São Paulo (PMSP).
* **Portal de Acesso:** Portal GeoSampa / Portal de Dados Abertos da Prefeitura de São Paulo (`dados.prefeitura.sp.gov.br`).
* **Exercícios Fiscais Processados:** `1996`, `2002`, `2006`, `2013`, `2019` e `2026` (totalizando 17.531.568 registros edificados válidos após higienização).
* **Formato e Codificação Originais:** Arquivos tabulares `.csv` separados por ponto e vírgula (`;`), codificação `ISO-8859-1` (`latin1`).
* **Campos Primários Extraídos:**
  * `NUMERO DO CONTRIBUINTE` (SQL de 11 dígitos, dos quais os 3 primeiros identificam o **Setor Fiscal** e os dígitos 4 a 6 identificam a **Quadra Fiscal**);
  * `ANO DE CONSTRUCAO CORRIGIDO` (utilizado para o cálculo da idade cronológica e corte pré-1960);
  * `AREA CONSTRUIDA` (utilizada como fator de ponderação física em $\text{m}^2$);
  * `NOME DE LOGRADOURO DO IMOVEL`, `TIPO DE USO DO IMOVEL` e `TIPO DE PADRAO DA CONSTRUCAO` (extraídos para o exercício de `2026` nas quadras prioritárias e enclaves).
* **Critérios de Higienização:** Exclusão de terrenos vagos (`AREA CONSTRUIDA <= 0`) e registros com ano de construção inconsistente (`ANO DE CONSTRUCAO <= 1700` ou superior ao ano do exercício fiscal).

### 1.2 Malhas Territoriais e Administrativas
* **Órgão Produtor:** Secretaria Municipal de Urbanismo e Licenciamento (SMUL) — Prefeitura de São Paulo.
* **Portal de Acesso:** Portal GeoSampa (`geosampa.prefeitura.sp.gov.br` — seção *Downloads → Cadastro / Limites Administrativos*).
* **Sistema de Referência de Coordenadas (SRC):** `SIRGAS 2000 / UTM zone 23S` (`EPSG:31983`).
* **Camadas Utilizadas:**
  * `geoportal_quadra_fiscal_gsc.gpkg` (malha oficial com 62.222 quadras fiscais georreferenciadas);
  * `geoportal_distrito_municipal_v2.gpkg` (limites oficiais dos 96 distritos administrativos);
  * `geoportal_subprefeitura_v2.gpkg` (limites das 32 subprefeituras).

### 1.3 Camadas Regulatórias e de Patrimônio Cultural
* **Órgãos Produtores:** SMUL / Secretaria Municipal de Cultura (SMC) / Departamento do Patrimônio Histórico (DPH).
* **Portal de Acesso:** Portal GeoSampa (`geosampa.prefeitura.sp.gov.br` — seções *Legislação Urbana* e *Patrimônio Cultural*).
* **Camadas Utilizadas:**
  1. **Zoneamento Vigente (Lei nº 18.177/2024):** `perimetro_zona_lei_18177_24.gpkg` — filtrados os perímetros das Zonas Eixo de Estruturação da Transformação Urbana (`ZEU`, `ZEUa`, `ZEUP`, `ZEUPa`).
  2. **Bens Tombados:** `patrimonio_cultural_bem_tombado.gpkg` (tombamentos nas esferas municipal — CONPRESP, estadual — CONDEPHAAT e federal — IPHAN).
  3. **Zonas Especiais de Preservação Cultural:** `zona_especial_preservacao_cultural_apc.gpkg` (`ZEPEC-APC` — Área de Proteção Cultural).
  4. **Áreas Envoltórias de Bens Tombados:** `patrimonio_cultural_area_envoltoria_CONPRESP.gpkg`, `patrimonio_cultural_area_envoltoria_CONDEPHAAT.gpkg` e `patrimonio_cultural_area_envoltoria_IPHAN.gpkg`.
  5. **Tutela Ambiental e Paisagística:** `patrimonio_cultural_bairro_ambiental.gpkg` e `patrimonio_cultural_lugar_paisagistico_ambiental.gpkg`.

---

## 2. Dicionário de Variáveis dos Produtos Derivados

### 2.1 Painel Distrital (`painel_final_estatistico_distritos_sp.csv`)
| Variável | Descrição | Unidade |
| :--- | :--- | :--- |
| `DISTRITO` | Nome oficial do distrito municipal (96 unidades) | Texto |
| `MEDIA_POND_1996` / `MEDIA_POND_2026` | Idade média dos imóveis ponderada pela área construída | Anos |
| `DELTA_MEDIA_POND` | Variação absoluta da idade média ponderada entre 1996 e 2026 | Anos ($\Delta$) |
| `DP_POND_1996` / `DP_POND_2026` | Desvio padrão ponderado pela área construída | Anos |
| `MEDIANA_1996` / `MEDIANA_2026` | Mediana ($Q_2$) da idade cronológica dos imóveis | Anos |
| `Q1_2026` / `Q3_2026` / `IQR_2026` | Primeiro quartil, terceiro quartil e amplitude interquartil ($Q_3 - Q_1$) | Anos |
| `MODA_IDADE_2026` / `ANO_MODAL_2026` | Idade mais frequente e respectivo ano modal de construção | Anos / Ano |
| `ASSIMETRIA_1996` / `ASSIMETRIA_2026` | Coeficiente de assimetria de Fisher-Pearson da distribuição etária | Adimensional |
| `TIPOLOGIA_URBANA` | Classificação nos 4 quadrantes morfológicos (Idade 2026 $\times$ $\Delta$ 1996–2026) | Categoria |

### 2.2 Camadas de Quadras Fiscais (`.gpkg`)
| Variável | Descrição | Unidade / Domínio |
| :--- | :--- | :--- |
| `SETOR` / `QUADRA` | Códigos fiscais padronizados (3 dígitos cada) | Texto (`001`–`999`) |
| `AREA_1996` / `AREA_2026` | Área construída total cadastrada na quadra | $\text{m}^2$ |
| `AREA_HIST_1996` / `AREA_HIST_2026` | Área construída de edificações anteriores a 1960 | $\text{m}^2$ |
| `PCT_HIST_2026` | Participação percentual do acervo pré-1960 sobre a área total da quadra | `%` (0 a 100) |
| `VAR_HIST_PRE60_PCT` | Variação percentual do estoque pré-1960 entre 1996 e 2026 | `%` |
| `VIZINHOS_RENOVACAO` | Contagem de quadras contíguas (`touches`) em renovação ativa | Contagem inteira |
| `TEM_ZEU` / `TIPOS_ZEU` | Incidência de zonas de eixo da Lei nº 18.177/2024 (com recuo topológico de 2 m) | Booleano / Texto |
| `PROTECAO_DIRETA` | Incidência de bem tombado (CONPRESP/CONDEPHAAT/IPHAN) ou `ZEPEC-APC` | Booleano |
| `PROTECAO_AMBIENCIA` | Incidência de área envoltória, bairro ambiental ou lugar paisagístico | Booleano |
| `MATRIZ_VULNERABILIDADE` | Classificação operacional de risco patrimonial (Classes 1 a 6) | Categoria |
| `LISA_HIST_CLASSE` / `LISA_HIST_P` | Quadrante LISA (`HH`, `HL`, `LH`, `LL`) e p-valor (999 permutações, KNN $k=8$) para `PCT_HIST_2026` | Categoria / $p$-valor |