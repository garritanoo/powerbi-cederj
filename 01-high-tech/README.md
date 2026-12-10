# Projeto: Análise Comercial & Performance Financeira — Power BI

![Preview do Dashboard](imagens/dashboard-high-tech.png)
![Power BI](https://img.shields.io/badge/Power_BI-181717?style=for-the-badge&logo=powerbi&logoColor=F2C811)
![Power Query](https://img.shields.io/badge/Power_Query_(ETL)-181717?style=for-the-badge&logo=microsoftexcel&logoColor=217346)
![DAX](https://img.shields.io/badge/DAX-181717?style=for-the-badge&logo=microsoft&logoColor=00A4EF)

---

## 1. Problema de Negócio

As áreas comercial e financeira precisavam consolidar os resultados operacionais em um painel executivo único para acompanhar a evolução de receita, custos e rentabilidade, identificando rapidamente gargalos de margem e oportunidades de crescimento por período, produto e região.

O objetivo deste projeto — desenvolvido como avaliação prática no curso de Power BI da **Fundação CEDERJ** — foi construir uma solução completa de Business Intelligence, desde o tratamento dos dados brutos até a entrega de um dashboard interativo com foco em clareza visual e tomada de decisão.

---

## 2. Premissas, ETL, Modelagem de Dados e Arquitetura Visual (UI/UX)

- **Extração e Limpeza (Power Query):** Padronização de tipos de dados, tratamento de valores nulos/inconsistentes, remoção de colunas desnecessárias e criação de colunas calculadas para granularidade temporal.
- **Modelagem Dimensional (Star Schema):** Estruturação das tabelas em modelo estrela (Fato Vendas conectada às dimensões de Calendário, Produtos, Clientes/Regiões) para garantir performance nas consultas e integridade nos filtros.

### 🎨 Identidade Visual & Paleta de Cores

A interface foi projetada em modo claro (*Light UI*) com foco em alto contraste, clareza tipográfica e destaque progressivo em tons de roxo para orientar a leitura executiva de receita, custos e rentabilidade:

| Cor | Hexadecimal | Aplicação no Dashboard |
| :--- | :--- | :--- |
| ![#FFFFFF](https://img.shields.io/badge/-%23FFFFFF-FFFFFF?style=for-the-badge) | `#FFFFFF` | Fundo principal do canvas e contêineres limpos |
| ![#3A2073](https://img.shields.io/badge/-%233A2073-3A2073?style=for-the-badge) | `#3A2073` | Cabeçalhos, KPIs principais e barras de maior peso |
| ![#8C57FC](https://img.shields.io/badge/-%238C57FC-8C57FC?style=for-the-badge) | `#8C57FC` | Séries secundárias, ícones e elementos interativos |
| ![#B997FF](https://img.shields.io/badge/-%23B997FF-B997FF?style=for-the-badge) | `#B997FF` | Destaques suaves, bordas e categorias comparativas |
| ![#1E1E2F](https://img.shields.io/badge/-%231E1E2F-1E1E2F?style=for-the-badge) | `#1E1E2F` | Tipografia de leitura e rótulos de dados |
---

## 3. Estratégia da Solução e Principais KPIs (DAX)

As métricas foram desenvolvidas utilizando **DAX (Data Analysis Expressions)** para suportar análises dinâmicas por filtros de período e categorias:

### 💰 Indicadores Financeiros Globais
- **Faturamento Total:** `R$ 4 Mi` (receita bruta consolidada no período).
- **Custo Total:** `R$ 2,9 Mi` (custos diretos associados às operações).
- **Lucro Bruto:** `R$ 1,1 Mi` (resultado líquido operacional entre faturamento e custo).
- **Margem de Lucro (%):** `~27,5%` (eficiência financeira sobre a receita gerada).

### 📊 Visões Analíticas do Painel
1. **Evolução Temporal:** Comparativo mensal/anual de Faturamento, Custo e Lucro para identificação de sazonalidade.
2. **Ranking de Performance:** Análise de rentabilidade por categoria/produto e canais de venda.
3. **Segmentação Geográfica/Comercial:** Distribuição de receita e volume de vendas para direcionamento de esforços comerciais.

---

## 4. Principais Insights de Negócio

1. **Saúde da Margem Operacional:** A operação mantém um lucro consolidado de **R$ 1,1 Mi** frente a um faturamento de **R$ 4 Mi**, evidenciando controle consistente da estrutura de custos (**R$ 2,9 Mi**).
2. **Concentração de Receita:** Uma parcela específica do portfólio concentra a maior fatia do lucro bruto, permitindo priorização de estoque e campanhas comerciais nos itens de maior margem.
3. **Sazonalidade de Vendas:** A análise temporal evidencia picos recorrentes de faturamento em períodos específicos, fornecendo base para planejamento antecipado de metas.

---

## 5. Produto Final

Dashboard interativo publicado no **Power BI Service**:

👉 [![Acessar Dashboard](https://img.shields.io/badge/DASHBOARD_ONLINE-POWER_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiM2JmYWE0ZTItNjg3YS00NmVjLWE0MWQtZjIxODE3MDlkYzMwIiwidCI6ImM5YjcyYjJhLTBiMzQtNDQyNS1iOWM3LWMyNDU5ZWMwMTUxZiJ9)

---

## 6. Conclusão e Próximos Passos

O projeto entrega uma visão executiva completa dos resultados financeiros e comerciais, substituindo relatórios estáticos por uma navegação interativa com resposta imediata aos filtros de negócio.

**Evoluções futuras:**
- Implementação de análises de inteligência de tempo em DAX (*YoY — Year-over-Year* e *MoM — Month-over-Month*).
- Adição de página de detalhamento (*Drill-through*) para investigação granular por pedido ou cliente.
