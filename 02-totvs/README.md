# Projeto: Gestão de Tesouraria (TOTVS) — Power BI & UI/UX Design

![Preview do Dashboard TOTVS - Gestão de Tesouraria](imagens/dashboard-totvs.png)
![Power BI](https://img.shields.io/badge/Power_BI-181717?style=for-the-badge&logo=powerbi&logoColor=F2C811)
![Power Query](https://img.shields.io/badge/Power_Query_(ETL)-181717?style=for-the-badge&logo=microsoftexcel&logoColor=217346)
![DAX](https://img.shields.io/badge/DAX-181717?style=for-the-badge&logo=microsoft&logoColor=00A4EF)

---

## 1. Problema de Negócio

A área de **Gestão de Tesouraria** precisava consolidar o fluxo financeiro (entradas, saídas, liquidez por banco e meios de pagamento) em uma interface executiva moderna, intuitiva e alinhada à identidade visual corporativa da **TOTVS**.

O desafio deste projeto — desenvolvido como avaliação prática no curso de Power BI da **Fundação CEDERJ** — foi unir **engenharia/análise de dados** à **construção de uma tela de fundo (canvas UI) personalizada**, garantindo leitura imediata da posição de caixa, margem financeira líquida e evolução mensal do saldo para tomada de decisão gerencial.

---

## 2. Premissas, ETL e Arquitetura Visual (UI/UX)

- **Identidade Visual & Canvas Customizado:** Criação de layout próprio em modo escuro (*Dark UI*) respeitando o branding da **TOTVS**, combinando fundo azul-marinho profundo com destaques em ciano e roxo para hierarquia de leitura, menu lateral de navegação entre áreas (*Visão Geral, Receita, Despesas, Clientes, Compras, Estoque, Colaboradores, Financeiro e Redes Sociais*) e contêineres dedicados aos cartões, filtros e gráficos.
- **Tratamento de Dados (Power Query):** Limpeza e tipagem das movimentações financeiras de recebimentos, pagamentos, instituições bancárias e instrumentos financeiros.
- **Modelagem & Medidas (DAX):** Criação de métricas dinâmicas para apuração do saldo financeiro líquido, margem percentual e variação acumulada mensal (*Waterfall*).

### 🎨 Identidade Visual & Paleta de Cores

A interface foi projetada em modo escuro (*Dark UI*) seguindo o branding institucional da **TOTVS**, aplicando princípios de contraste e hierarquia visual para destacar indicadores críticos sem gerar fadiga visual:

| Cor | Hexadecimal | Aplicação no Dashboard |
| :--- | :--- | :--- |
| ![#051923](https://img.shields.io/badge/-%23051923-051923?style=for-the-badge) | `#051923` | Fundo principal do canvas e menu lateral |
| ![#0A2233](https://img.shields.io/badge/-%230A2233-0A2233?style=for-the-badge) | `#0A2233` | Contêineres dos cartões e gráficos |
| ![#00D1FF](https://img.shields.io/badge/-%2300D1FF-00D1FF?style=for-the-badge) | `#00D1FF` | KPIs principais, ícones e destaques positivos |
| ![#8C57FC](https://img.shields.io/badge/-%238C57FC-8C57FC?style=for-the-badge) | `#8C57FC` | Categorias secundárias e botão de seção ativa |
| ![#FFFFFF](https://img.shields.io/badge/-%23FFFFFF-FFFFFF?style=for-the-badge) | `#FFFFFF` | Tipografia principal e rótulos de leitura |

---

## 3. Estratégia da Solução e Principais KPIs (DAX)

O painel **Financeiro — Gestão de Tesouraria** foi estruturado para responder às perguntas-chave de liquidez e distribuição de recursos:

### 💰 Indicadores Executivos de Caixa
- **Recebimentos Totais:** `R$ 40,43 Mi` (volume total de entradas financeiras).
- **Pagamentos Totais:** `R$ 15,64 Mi` (volume total de saídas e compromissos quitados).
- **Saldo Financeiro Consolidado:** `R$ 24,79 Mi` (`R$ 24.789.237,97` exatos em caixa).
- **Margem Financeira Líquida:** `61%` (proporção do saldo líquido retido em relação ao total de recebimentos).

### 📊 Visões Analíticas do Painel
1. **Saldo Financeiro por Instituição Bancária:** Ranking detalhado da liquidez alocada em cada Instituição (*Itaú, Nubank, Banco do Brasil, Sofisa e Bradesco*).
2. **Saldo Financeiro por Instrumento Financeiro (Treemap):** Distribuição do caixa por meio de liquidação (*Cartão de Débito, Cartão de Crédito, Boleto e Pix*).
3. **Evolução Mensal do Saldo (Gráfico de Cascata / Waterfall):** Acompanhamento mês a mês (*janeiro a dezembro*) dos incrementos e reduções no saldo financeiro acumulado.
4. **Segmentadores Dinâmicos:** Três filtros superiores permitindo recortes instantâneos da operação, respectivamente, `Estado`, `Mês` e `Instituição`.

### ➡️ Principais Medidas

```dax
_Recebimento = CALCULATE(SUM(db_tesouraria[Valor da Movimentacao]),db_tesouraria[Tipo]="Recebimento")

_Pagamentos = -CALCULATE(SUM(db_tesouraria[Valor da Movimentacao]),db_tesouraria[Tipo] = "Pagamento")
```
---

## 4. Principais Insights de Negócio

1. **Alta Eficiência de Caixa (61% de Margem Líquida):** Dos **R$ 40,43 Mi** recebidos, **R$ 24,79 Mi** permaneceram como saldo financeiro líquido após **R$ 15,64 Mi** em pagamentos, demonstrando forte geração de caixa operacional.
2. **Concentração Bancária no Itaú:** Mais da metade de todo o saldo financeiro (**R$ 12,73 Mi**, ou ~51,4% do total) está concentrada no **Itaú**, seguida pelo **Nubank** (**R$ 5,79 Mi**) e **Banco do Brasil** (**R$ 2,53 Mi**), dado essencial para gestão de risco e alocação de investimentos de curto prazo.
3. **Predominância de Cartões no Saldo:** **Cartão de Débito** (`R$ 8,61 Mi`) e **Cartão de Crédito** (`R$ 7,46 Mi`) somam **R$ 16,07 Mi** (~64,8% do saldo), superando **Boleto** (`R$ 4,52 Mi`) e **Pix** (`R$ 4,20 Mi`).
4. **Inflexão de Crescimento a partir de Junho:** O gráfico de cascata evidencia estabilidade nos cinco primeiros meses do ano, com forte salto de acumulação de saldo a partir de **junho** e novo patamar de expansão em **setembro**.

---

## 5. Produto Final

Dashboard interativo publicado no **Power BI Service** com tela de fundo personalizada:

[![Acessar Dashboard](https://img.shields.io/badge/DASHBOARD_ONLINE-POWER_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiYTgxYTMwMzktNjQ5Yy00ZjMzLTkyMDAtZWI2ZGZiZDVjZjZkIiwidCI6ImM5YjcyYjJhLTBiMzQtNDQyNS1iOWM3LWMyNDU5ZWMwMTUxZiJ9)

---

## 6. Conclusão e Próximos Passos

O projeto demonstra a integração entre **análise financeira (Tesouraria)** e **design de interfaces (UI/UX para BI)**, transformando dados bancários e de meios de pagamento em um painel executivo de leitura imediata.

**Evoluções futuras:**
- Implementação de navegação funcional via botões para as demais abas do menu lateral (*Receita, Despesas, Clientes, Compras e Estoque*).
- Inclusão de indicadores de projeção de fluxo de caixa (*Contas a Pagar vs. Contas a Receber* futuros) e alertas de concentração bancária.
