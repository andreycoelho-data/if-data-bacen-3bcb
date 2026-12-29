<div align="right">
  🌐 <strong>Idiomas:</strong> <a href="README.md">Português</a> | <a href="README_en.md">English</a>
</div>

# 🏦 Pipeline ETL IF.data (Banco Central do Brasil)

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Selenium](https://img.shields.io/badge/Selenium-Edge_WebDriver-43B02A?style=flat&logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Engineering-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM_%2F_Core-D71F00?style=flat&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)

Pipeline de Engenharia de Dados *end-to-end* para **extração automatizada (E)**, **normalização estrutural de cabeçalhos multinível (T)** e **carga/consolidação analítica (L)** dos relatórios públicos do **IF.data (Banco Central do Brasil)**.

---

## 📋 Sumário
- [🎯 Visão Geral](#-visão-geral)
- [🏗️ Arquitetura do Pipeline](#️-arquitetura-do-pipeline)
- [🧩 Detalhamento dos Módulos](#-detalhamento-dos-módulos)
  - [1. Extração Resiliente (Selenium / Edge)](#1-extração-resiliente-selenium--edge)
  - [2. Transformação, Modelagem e Carga (Pandas / SQLAlchemy)](#2-transformação-modelagem-e-carga-pandas--sqlalchemy)
- [📊 Relatórios Suportados](#-relatórios-suportados)
- [⚙️ Configuração e Execução](#️-configuração-e-execução)
- [🔐 Governança e Boas Práticas](#-governança-e-boas-práticas)

---

## 🎯 Visão Geral

Os dados regulatórios do **IF.data** são disponibilizados em múltiplos relatórios e datas-base com layouts heterogêneos — variando entre 1, 2 e 3 linhas de cabeçalho, células mescladas, encodings mistos (`utf-8` / `latin1`) e formatação numérica PT-BR.

Este repositório centraliza um serviço robusto dividido em duas etapas independentes e complementares que eliminam o trabalho manual e entregam:
* **Camada *Raw* organizada:** arquivos `.csv` baixados e padronizados por relatório e competência (`MM-AAAA.csv`).
* **Camada *Staging* e *Dimensão* no MySQL:** tabelas `stg_ifdata_*` e `dim_instituicao` prontas para consulta relacional.
* **Datasets consolidados em CSV (`utf-8-sig`):** prontos para ingestão em ferramentas de BI (Power BI / Dataflow), notebooks analíticos ou agentes de IA.

---

## 🏗️ Arquitetura do Pipeline

```mermaid
graph LR
    A[Portal IF.data / BCB] -->|1. Selenium + Edge<br/>Retry & Temp Dir| B[Camada Raw<br/>relatorio/MM-AAAA.csv]
    B -->|2. Pandas<br/>Cabeçalhos 1-3 níveis + Regras DRE| C[Transformação &<br/>Sanitização PT-BR]
    C -->|3a. SQLAlchemy| D[(MySQL<br/>stg_ifdata_* & dim_instituicao)]
    C -->|3b. Exportação utf-8-sig| E[CSVs Consolidados<br/>BI / SharePoint / IA]
```

---

## 🧩 Detalhamento dos Módulos

### 1. Extração Resiliente (Selenium / Edge)
Responsável pela coleta automatizada em lote de todos os relatórios configurados para uma lista de `datas_base` e `tipo_instituicao` (padrão: *Conglomerados Prudenciais e Instituições Independentes*).

**Destaques de engenharia:**
* **Isolamento de sessão e download:** utiliza `tempfile.mkdtemp()` por tentativa e monitora arquivos temporários (`.crdownload` / `.tmp`) garantindo que o `.csv` seja movido apenas após a conclusão integral e com tamanho `> 0`.
* **Resiliência:** implementa retentativas com *backoff* linear (`max_tentativas=3`), *scrollIntoView* antes dos cliques e *fallback* via JavaScript (`downloadCsv()`) caso o botão não esteja visível.
* **Padronização de diretórios e arquivos:** sanitiza nomes de pastas preservando compatibilidade com Windows e converte datas-base para `MM-AAAA.csv`.
* **Observabilidade:** logs estruturados via `logging` e retorno de dicionário consolidado `{"sucesso": [...], "falha": [...]}` ao final do lote.
* **Modo *headless* opcional:** permite execução em segundo plano após validação inicial.

### 2. Transformação, Modelagem e Carga (Pandas / SQLAlchemy)
Motor de processamento que lê a camada *Raw*, resolve a complexidade estrutural de cada relatório e persiste os dados no banco relacional e em arquivos analíticos.

**Destaques de engenharia:**
* **Mapeamento explícito de layouts (`LAYOUT_CONFIG`):** define a tabela de destino e a quantidade exata de linhas de cabeçalho (`1`, `2` ou `3`) para cada relatório, aceitando variantes com e sem acentuação.
* **Resolução de cabeçalhos multinível:** combina níveis superiores via `ffill` e elimina prefixos `Unnamed`.
* **Regra dedicada para Demonstração de Resultado (DRE):** aplica `ffill(axis=1)` em células mescladas, extrai e preserva marcadores de conta/linha (ex.: `(a)`, `(a1)`, `(b)`) e trunca/desempata nomes de colunas respeitando o limite de **64 caracteres do MySQL**.
* **Sanitização de domínio e tipagem:**
  * Padroniza `cnpj` com dígitos numéricos e preenchimento à esquerda (`zfill(14)`).
  * Converte valores numéricos e percentuais do padrão PT-BR (`.` milhar / `,` decimal) para `float`.
  * Injeta metadados de linhagem (`arquivo_origem` e `data_base`).
* **Modelagem da dimensão `dim_instituicao`:** consolida atributos de todas as tabelas *staging*, ordena pela `data_base` mais recente, deduplica estritamente por `codigo` e classifica as instituições em *Conglomerado*, *Cooperativa Singular / Independente* ou *Instituição Individual / Singular*.
* **Carga dupla (MySQL + CSV):** grava no MySQL via SQLAlchemy (`replace` na primeira carga da tabela e `append` para os demais arquivos da mesma pasta) e exporta os consolidados em `utf-8-sig`.

---

## 📊 Relatórios Suportados

| Relatório IF.data | Linhas de Cabeçalho | Tabela MySQL (`staging`) |
| :--- | :---: | :--- |
| Resumo | 1 | `stg_ifdata_resumo` |
| Ativo | 2 | `stg_ifdata_ativo` |
| Passivo | 3 | `stg_ifdata_passivo` |
| Demonstração de Resultado | 3 | `stg_ifdata_demonstracao_de_resultado` |
| Informações de Capital | 3 | `stg_ifdata_informacoes_de_capital` |
| Carteira de crédito ativa PF - modalidade e prazo de vencimento | 2 | `stg_ifdata_carteira_pf_modalidade_vencimento` |
| Carteira de crédito ativa PJ - modalidade e prazo de vencimento | 2 | `stg_ifdata_carteira_pj_modalidade_vencimento` |
| Carteira de crédito ativa PJ - por atividade econômica (CNAE) | 2 | `stg_ifdata_carteira_cnae` |
| Carteira de crédito ativa PJ - por porte do tomador | 1 | `stg_ifdata_carteira_porte` |
| Carteira de crédito ativa - quantidade de clientes e de operações | 1 | `stg_ifdata_carteira_clientes_operacoes` |
| Carteira de crédito ativa - por carteiras de instrumentos financeiros | 2 | `stg_ifdata_carteira_instrumentos` |
| Carteira de crédito ativa - por indexador | 1 | `stg_ifdata_carteira_indexador` |
| Carteira de crédito ativa - por região geográfica | 1 | `stg_ifdata_carteira_regiao` |
| Segmentação | 1 | `stg_ifdata_segmentacao` |

---

## ⚙️ Configuração e Execução

### Pré-requisitos
* Python 3.10+
* Microsoft Edge (e WebDriver compatível)
* MySQL Server 8.0+

### Instalação das dependências
```bash
pip install selenium pandas sqlalchemy pymysql
```

### Variáveis e caminhos
Antes de executar em seu ambiente, ajuste (preferencialmente via variáveis de ambiente / `.env`) os caminhos e credenciais:
* `PASTA_DESTINO`: diretório de saída da etapa de extração.
* `PASTA_RAIZ` / `PASTA_DESTINO_SHAREPOINT`: entrada e saída da etapa de transformação.
* `DB_USER`, `DB_PASS`, `DB_HOST`, `DB_PORT`, `DB_NAME`: conexão com o schema MySQL.

### Execução
```bash
# Etapa 1: Extração dos CSVs do portal IF.data
python extract_ifdata.py

# Etapa 2: Transformação, carga no MySQL e exportação dos consolidados
python transform_load_ifdata.py
```

---

## 🔐 Governança e Boas Práticas
* **Segurança de credenciais:** nunca versione senhas do banco de dados ou caminhos locais corporativos. Utilize arquivos `.env` adicionados ao `.gitignore`.
* **Dados públicos:** os dados extraídos são públicos e regulatórios, originados do portal oficial do Banco Central do Brasil (`www3.bcb.gov.br/ifdata`).

---

<div align="center">
  Desenvolvido com foco em Engenharia de Dados, Automação e Qualidade Analítica.
</div>
