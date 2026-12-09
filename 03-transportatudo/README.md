# Projeto: Painel de Performance & Contas a Receber (TransportaTudo) — Power BI

![Preview do Dashboard TransportaTudo](imagens/dashboard-transportatudo.png)
![Power BI](https://img.shields.io/badge/Power_BI-181717?style=for-the-badge&logo=powerbi&logoColor=F2C811)
![Power Query](https://img.shields.io/badge/Power_Query_(ETL)-181717?style=for-the-badge&logo=microsoftexcel&logoColor=217346)
![DAX](https://img.shields.io/badge/DAX-181717?style=for-the-badge&logo=microsoft&logoColor=00A4EF)
![UI/UX Design](https://img.shields.io/badge/UI/UX_&_Canvas_Design-181717?style=for-the-badge&logo=figma&logoColor=F24E1E)

---

## 1. Problema de Negócio

A empresa de logística **TransportaTudo** (*"Com você em todas as entregas"*) precisava monitorar a saúde financeira de sua carteira de recebíveis e o comportamento de pagamento de sua base de clientes[cite: 3]. Sem uma visão consolidada de inadimplência, atrasos médios e concentração de receita por cliente, torna-se difícil agir preventivamente na cobrança e na gestão de fluxo de caixa.

O objetivo deste projeto — desenvolvido como avaliação final do curso de Power BI da **Fundação CEDERJ** — foi integrar as bases de **Contas a Receber** (`base_recebimento`) e **Cadastro de Clientes** (`Clientes`), construindo um **Painel de Performance** completo para monitoramento contínuo de recebimentos, atrasos e encargos financeiros[cite: 3].

---

## 2. Premissas, Modelagem e Arquitetura Visual (UI/UX)

- **Relacionamento & Modelagem de Dados:** Integração entre a tabela fato de movimentações financeiras (`base_recebimento`) e a dimensão de clientes (`Clientes`), estruturada com tabela calendário (`dCalendario`) para análises temporais consistentes[cite: 3].
- **Identidade Visual & Canvas Customizado:** Criação de tela de fundo personalizada alinhada à identidade da **TransportaTudo** (azul-marinho corporativo combinado com laranja de destaque para alertas de atraso), incluindo menu lateral de navegação (*Visão Geral, Vendas, Entrega, Clientes e Configurações*) e hierarquia clara entre KPIs primários, gráficos centrais e faixa de monitoramento operacional[cite: 3].
- **Cálculos Dinâmicos (DAX):** Desenvolvimento de medidas para apuração de valores recebidos, saldo em aberto, taxa percentual de atraso, média de dias em atraso, ticket médio e encargos (juros e multas)[cite: 3].

---

## 3. Estratégia da Solução e Principais KPIs (DAX)

O painel foi dividido em três camadas de leitura executiva[cite: 3]:

### 💰 KPIs Principais (Destaque Superior)
- **Valor Total Recebido:** `R$ 2,26 Bi` (montante efetivamente liquidado no período)[cite: 3].
- **Recebimentos com Atraso (%):** `10,96%` (percentual da carteira liquidada fora do prazo)[cite: 3].

### 📊 Visões Analíticas Centrais
1. **Valor Recebido ao Longo do Tempo (Gráfico de Área/Linha):** Evolução mensal dos recebimentos de *janeiro a dezembro* (oscilando entre ~`140 Mi` e ~`210 Mi`/mês)[cite: 3].
2. **Recebimentos no Prazo vs. Com Atraso:** Proporção visual da pontualidade da carteira (**91,29%** no prazo contra **8,71%** fora do prazo na métrica de volume/status)[cite: 3].
3. **Top 5 Clientes por Valor Recebido:** Ranking dos maiores pagadores da carteira (*Non Bibendum Limited, Molestie Sed Inc., Id Enim Corporation, Pharetra LLC e Lorem Donec Elementum Industries*), somando `R$ 135.478.320,00`[cite: 3].
4. **Segmentador Temporal:** Filtro dinâmico por **Período** no canto superior direito[cite: 3].

### 🔎 Indicadores de Monitoramento (Faixa Inferior)
- **Valor em Aberto:** `R$ 2,40 Bi` (saldo a receber pendente de liquidação)[cite: 3].
- **Dias Médios de Atraso:** `4,23 dias` (tempo médio de atraso nos títulos vencidos)[cite: 3].
- **% de Recebimentos com Atraso:** `10,96%`[cite: 3].
- **Ticket Médio de Recebimento:** `R$ 118,27 Mil`[cite: 3].
- **Total de Juros e Multas:** `R$ 6,82 Mi` (encargos financeiros gerados por atrasos)[cite: 3].

---

## 4. Principais Insights de Negócio

1. **Volume Expressivo em Aberto vs. Recebido:** Enquanto **R$ 2,26 Bi** já foram recebidos, há **R$ 2,40 Bi** em aberto na carteira, exigindo acompanhamento próximo da régua de cobrança para evitar elevação da inadimplência[cite: 3].
2. **Impacto Financeiro dos Atrasos:** Embora **91,29%** dos registros ocorram dentro do prazo, os **10,96%** de recebimentos com atraso (média de **4,23 dias**) já acumulam **R$ 6,82 Mi** em juros e multas[cite: 3].
3. **Recuperação Consistente Após Fevereiro:** Após uma queda acentuada nos recebimentos em **fevereiro** (próximo a `R$ 140 Mi`), o fluxo apresenta recuperação contínua a partir de março, estabilizando acima de **R$ 200 Mi/mês** no segundo semestre[cite: 3].
4. **Relevância do Top 5 Clientes:** Os cinco principais clientes respondem juntos por **R$ 135,48 Mi** em recebimentos, justificando atendimento dedicado e monitoramento preventivo de crédito[cite: 3].

---

## 5. Produto Final

Dashboard interativo publicado no **Power BI Service** com tela de fundo personalizada:

[![Acessar Dashboard](https://img.shields.io/badge/DASHBOARD_ONLINE-POWER_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiZGZjNWViMmEtY2NhOS00ZjQyLTk0MzUtYTFjZmE2NjY4OWM0IiwidCI6ImM5YjcyYjJhLTBiMzQtNDQyNS1iOWM3LWMyNDU5ZWMwMTUxZiJ9)

---

## 6. Conclusão e Próximos Passos

O painel consolida os principais indicadores de **Contas a Receber** e **Performance de Clientes** da **TransportaTudo**, permitindo à gestão financeira acompanhar em segundos a liquidez realizada, o risco de atraso e os maiores geradores de receita[cite: 3].

**Evoluções futuras:**
- Criação de matriz de *Aging List* (faixas de vencimento: 1–15 dias, 16–30 dias, 31–60 dias e +60 dias) sobre os **R$ 2,40 Bi** em aberto[cite: 3].
- Implementação de navegação funcional para as abas laterais (*Vendas, Entrega e Clientes*)[cite: 3].
