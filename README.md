# Dashboard de Performance de E-commerce (Olist)

![Status do Projeto](https://img.shields.io/badge/Status-Concluído-green)
![Power BI](https://img.shields.io/badge/Power_BI-Pro-yellow)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14-blue)
![SQL](https://img.shields.io/badge/Language-SQL-orange)

> **Resumo:** Projeto de Análise de Dados, abrangendo desde a engenharia de dados (ETL e criação de Data Warehouse em SQL) até o storytelling de dados com Power BI.

---

## Visão Geral do Dashboard

![Capa do Dashboard](dashboard.png)

---

## O Desafio de Negócio

O objetivo deste projeto foi analisar dados reais do E-commerce brasileiro (Dataset público da **Olist**) para responder a perguntas estratégicas de negócio:

1.  **Sazonalidade:** Como as vendas evoluíram ao longo do tempo (identificação de Black Friday e tendências)?
2.  **Geografia:** Onde estão concentrados os melhores clientes?
3.  **Performance de Produto:** Quais categorias geram mais receita?
4.  **KPIs Financeiros:** Qual o Ticket Médio e o volume total transacionado?

---

## Arquitetura e Tecnologias

Diferente de projetos iniciantes que conectam o Power BI direto em CSVs, neste projeto optei por simular um ambiente corporativo robusto:

1.  **Banco de Dados (PostgreSQL):**
    * Criação de um banco de dados relacional local.
    * Scripts SQL para criação de tabelas (`DDL`) com tipagem correta de dados.
    * Importação e tratamento inicial dos dados brutos (9 tabelas CSV).

2.  **Modelagem de Dados (Power BI):**
    * Construção de um **Star Schema** (Esquema Estrela).
    * Definição de Tabela Fato (`order_items`) e Dimensões (`customers`, `products`, `sellers`, `dCalendario`).
    * Relacionamentos e Cardinalidade ajustados manualmente.

3.  **Análise e Visualização (DAX):**
    * Criação de medidas explícitas para KPIs (`Ticket Médio`, `Total Vendas`, `Qtd Pedidos`).
    * Uso de funções de inteligência de tempo e iteradores (`SUM`, `DISTINCTCOUNT`, `DIVIDE`, `CALENDAR`).

---
## Principais Insights

1.  **Picos de Venda:**
    *  Foi identificado um pico expressivo de vendas em Novembro/2017, correlacionado com a Black Friday.

2.	**Ticket Médio:**
    * O valor médio gasto por pedido gira em torno de R$ 137,00.

3.	**Top Categorias:**
    * As categorias "Beleza e saúde", "Relógios e presentes" e "Cama, mesa e banho" lideram o faturamento total.

4.	**Geografia:**
    * A concentração de pedidos segue fortemente a densidade populacional do Sudeste (SP, RJ, MG), sugerindo oportunidades de expansão logística para outras regiões.
---
Download do Dashboard: [Clique aqui para baixar o arquivo .pbix](https://drive.google.com/file/d/1fddsBnaQmWOivWj6lZhCDRxEXtEB7frg/view?usp=sharing)