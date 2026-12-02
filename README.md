# 📊 Análise Comercial, Margem Real & Perdas — Operação de Sobremesas e Refeições

Projeto end-to-end de **Business Intelligence e Análise de Dados** desenvolvido para diagnosticar a rentabilidade líquida, o desempenho por canal de venda e o impacto financeiro das sobras (perdas operacionais) em uma operação real de alimentação artesanal (bolos, sobremesas, saladas e refeições saudáveis).

---

## 🎯 Problema de Negócio

Em operações de alimentos perecíveis, acompanhar apenas o **faturamento bruto** mascara prejuízos causados por produtos não vendidos ao final do dia (sobras) e diferenças de margem entre canais. Este projeto responde a quatro perguntas críticas de gestão:

1. Qual é o **Lucro Líquido Real** após descontar tanto o custo dos itens vendidos quanto o custo integral da produção perdida?
2. Quais **canais de venda** (feiras de rua, hospital ou B2B) entregam maior volume e maior conversão em lucro?
3. Quais **produtos** sustentam o lucro da operação e quais estão corroendo a margem por excesso de produção?
4. Como a **sazonalidade e o mix de categorias** impactam o ticket médio?

---

## 🖥️ Dashboard Executivo (V2 — Power BI)

![Dashboard Executivo](02_dashboard_executivo.png)

### Principais KPIs Monitorados
* **Faturamento Total:** `$2,729.00`
* **Lucro Líquido Real:** `$1,801.61` *(Receita Total − Custo Total Produzido, incluindo perdas)*
* **Margem Líquida Real:** `66.02%`
* **Ticket Médio:** `$113.71`
* **Prejuízo por Sobra:** `$43.63`

---

## 💡 Principais Insights de Negócio

* **Concentração de Receita em Feiras:** O canal **Feira Domingo Bolos** lidera com `$1,225.00` em faturamento e `$874.02` em lucro líquido (`71.3%` de margem), seguido por **Feira Sábado Calçadão** (`$750.00` de receita).
* **Gargalo de Desperdício Concentrado em 2 Itens:** Apenas dois produtos perecíveis — **Salada Proteica Frango (500ml)** (`$17.28`) e **Salada de Frutas Gourmet (300ml)** (`$16.02`) — concentram **`76.3%` de todo o prejuízo por sobra** (`$33.30` de `$43.63`), indicando necessidade de ajuste no lote de produção diária para o canal Hospital.
* **Produtos Campeões de Margem:** **Salada de Frutas Gourmet (300ml)** (`$213.78` de lucro líquido), **Rabanada Recheada** (`$191.55`) e **Fatia Bolo Ouro Branco** (`$161.60`) lideram a geração de caixa.

---

## 🏗️ Modelagem Dimensional & Arquitetura (Star Schema)

![Modelagem Star Schema](01_modelagem_star_schema.png)

* **Tabela Fato (`fProducao_perdas`):** Registro granular de produção, vendas, custos unitários e sobras por operação.
* **Tabelas Dimensão (`dProdutos`, `dCanais`, `dCalendario`):** Separação entre atributos descritivos e métricas para evitar duplicação e garantir performance nas filtragens.
* **DAX (Data Analysis Expressions):** Medidas explícitas com `SUMX` para cálculo preciso de receita, custo de produção total, lucro líquido real após perdas, margem percentual e ticket médio.
* **Evolução do Projeto (V1 $\rightarrow$ V2):** A versão inicial (`Tabela de venda de doces (projeto).xlsx`) estruturava o controle básico de custos e fiados em Excel (`SOMASES`, `CONT.SES`, `PROCV`); na V2, a base foi remodelada em Star Schema e migrada para um painel executivo interativo no Power BI.

---

## 🛠️ Tecnologias Utilizadas

* **Power BI** (Power Query, Modelagem Star Schema, DAX, Data Visualization `1920x1080px`)
* **Microsoft Excel** (Base operacional e protótipo V1)
* **Git & GitHub** (Versionamento de arquivos `.pbix`, `.xlsx` e documentação técnica)

---

## 👤 Autor

**Gabriel Ramos** — Analista de Dados & BI  
[LinkedIn](https://www.linkedin.com/in/gabriel-ramos-dados) | [GitHub](https://github.com/gabriel-ramos-dados)