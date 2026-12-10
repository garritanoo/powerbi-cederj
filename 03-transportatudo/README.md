# Projeto: Painel de Performance & Contas a Receber (TransportaTudo) — Power BI

![Preview do Dashboard TransportaTudo](imagens/dashboard-transportatudo.png)
![Power BI](https://img.shields.io/badge/Power_BI-181717?style=for-the-badge&logo=powerbi&logoColor=F2C811)
![Power Query](https://img.shields.io/badge/Power_Query_(ETL)-181717?style=for-the-badge&logo=microsoftexcel&logoColor=217346)
![DAX](https://img.shields.io/badge/DAX-181717?style=for-the-badge&logo=microsoft&logoColor=00A4EF)
![UI/UX Design](https://img.shields.io/badge/UI/UX-181717?style=for-the-badge&logo=figma&logoColor=F24E1E)

---

## 1. Problema de Negócio

A empresa de logística **TransportaTudo** (*"Com você em todas as entregas"*) precisava monitorar a saúde financeira de sua carteira de recebíveis e o comportamento de pagamento de sua base de clientes. Sem uma visão consolidada de inadimplência, atrasos médios e concentração de receita por cliente, torna-se difícil agir preventivamente na cobrança e na gestão de fluxo de caixa.

O objetivo deste projeto — desenvolvido como avaliação final do curso de Power BI da **Fundação CEDERJ** — foi integrar as bases de **Contas a Receber** (`base_recebimento`) e **Cadastro de Clientes** (`Clientes`), construindo um **Painel de Performance** completo para monitoramento contínuo de recebimentos, atrasos e encargos financeiros.

---

## 2. Premissas, Modelagem e Arquitetura Visual (UI/UX)

- **Relacionamento & Modelagem de Dados:** Integração entre a tabela fato de movimentações financeiras (`base_recebimento`) e a dimensão de clientes (`Clientes`), estruturada com tabela calendário (`dCalendario`) para análises temporais consistentes.
- **Identidade Visual & Canvas Customizado:** Criação de tela de fundo personalizada alinhada à identidade da **TransportaTudo** (azul-marinho corporativo combinado com laranja de destaque para alertas de atraso), incluindo menu lateral de navegação (*Visão Geral, Vendas, Entrega, Clientes e Configurações*) e hierarquia clara entre KPIs primários, gráficos centrais e faixa de monitoramento operacional.
- **Cálculos Dinâmicos (DAX):** Desenvolvimento de medidas para apuração de valores recebidos, saldo em aberto, taxa percentual de atraso, média de dias em atraso, ticket médio e encargos (juros e multas).

### 🎨 Identidade Visual & Paleta de Cores

A interface combina um cabeçalho e menu institucional em azul-marinho profundo com área analítica clara e alertas em laranja vibrante, guiando a atenção do gestor imediatamente para os indicadores de risco e atraso:

| Cor | Hexadecimal | Aplicação no Dashboard |
| :--- | :--- | :--- |
| ![#0B2545](https://img.shields.io/badge/-%230B2545-0B2545?style=for-the-badge) | `#0B2545` | Cabeçalho, menu lateral e cartão de Recebimentos |
| ![#FF8C00](https://img.shields.io/badge/-%23FF8C00-FF8C00?style=for-the-badge) | `#FF8C00` | Alertas críticos (% de Atraso) e fatia de inadimplência |
| ![#F4F6F9](https://img.shields.io/badge/-%23F4F6F9-F4F6F9?style=for-the-badge) | `#F4F6F9` | Fundo da área analítica e cartões de monitoramento |
| ![#2B59C3](https://img.shields.io/badge/-%232B59C3-2B59C3?style=for-the-badge) | `#2B59C3` | Botão ativo do menu, gráficos de evolução e indicadores |
| ![#FFFFFF](https://img.shields.io/badge/-%23FFFFFF-FFFFFF?style=for-the-badge) | `#FFFFFF` | Contêineres dos gráficos centrais e texto sobre fundo escuro |

---

## 3. Estratégia da Solução e Principais KPIs (DAX)

O painel foi dividido em três camadas de leitura executiva:

### 💰 KPIs Principais (Destaque Superior)
- **Valor Total Recebido:** `R$ 2,26 Bi` (montante efetivamente liquidado no período).
- **Recebimentos com Atraso (%):** `10,96%` (percentual da carteira liquidada fora do prazo).

### 📊 Visões Analíticas Centrais
1. **Valor Recebido ao Longo do Tempo (Gráfico de Área/Linha):** Evolução mensal dos recebimentos de *janeiro a dezembro* (oscilando entre ~`140 Mi` e ~`210 Mi`/mês).
2. **Recebimentos no Prazo vs. Com Atraso:** Proporção visual da pontualidade da carteira (**91,29%** no prazo contra **8,71%** fora do prazo na métrica de volume/status).
3. **Top 5 Clientes por Valor Recebido:** Ranking dos maiores pagadores da carteira (*Non Bibendum Limited, Molestie Sed Inc., Id Enim Corporation, Pharetra LLC e Lorem Donec Elementum Industries*), somando `R$ 135.478.320,00`.
4. **Segmentador Temporal:** Filtro dinâmico por **Período** no canto superior direito.

### 🔎 Indicadores de Monitoramento (Faixa Inferior)
- **Valor em Aberto:** `R$ 2,40 Bi` (saldo a receber pendente de liquidação).
- **Dias Médios de Atraso:** `4,23 dias` (tempo médio de atraso nos títulos vencidos).
- **% de Recebimentos com Atraso:** `10,96%`.
- **Ticket Médio de Recebimento:** `R$ 118,27 Mil`.
- **Total de Juros e Multas:** `R$ 6,82 Mi` (encargos financeiros gerados por atrasos).

### 📊 Principais Medidas
```dax
_TotalJurosEmultas = SUMX(Base_Recebimento, Base_Recebimento[ValorJuros] + Base_Recebimento[ValorMulta])

_PercRecbimentosEmAtraso = DIVIDE([_ContRecebimentosEmAtraso], [_ContTotalDiasAtraso])

_ContRecebimentosEmAtraso = CALCULATE(COUNT(Base_Recebimento[DiasAtraso]),Base_Recebimento[DiasAtraso]>0)
```

---

## 4. Principais Insights de Negócio

1. **Volume Expressivo em Aberto vs. Recebido:** Enquanto **R$ 2,26 Bi** já foram recebidos, há **R$ 2,40 Bi** em aberto na carteira, exigindo acompanhamento próximo da régua de cobrança para evitar elevação da inadimplência.
2. **Impacto Financeiro dos Atrasos:** Embora **91,29%** dos registros ocorram dentro do prazo, os **10,96%** de recebimentos com atraso (média de **4,23 dias**) já acumulam **R$ 6,82 Mi** em juros e multas.
3. **Recuperação Consistente Após Fevereiro:** Após uma queda acentuada nos recebimentos em **fevereiro** (próximo a `R$ 140 Mi`), o fluxo apresenta recuperação contínua a partir de março, estabilizando acima de **R$ 200 Mi/mês** no segundo semestre.
4. **Relevância do Top 5 Clientes:** Os cinco principais clientes respondem juntos por **R$ 135,48 Mi** em recebimentos, justificando atendimento dedicado e monitoramento preventivo de crédito.

---

## 5. Produto Final

Dashboard interativo publicado no **Power BI Service** com tela de fundo personalizada:

[![Acessar Dashboard](https://img.shields.io/badge/DASHBOARD_ONLINE-POWER_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiZGZjNWViMmEtY2NhOS00ZjQyLTk0MzUtYTFjZmE2NjY4OWM0IiwidCI6ImM5YjcyYjJhLTBiMzQtNDQyNS1iOWM3LWMyNDU5ZWMwMTUxZiJ9)

---

## 6. Conclusão e Próximos Passos

O painel consolida os principais indicadores de **Contas a Receber** e **Performance de Clientes** da **TransportaTudo**, permitindo à gestão financeira acompanhar em segundos a liquidez realizada, o risco de atraso e os maiores geradores de receita.

**Evoluções futuras:**
- Criação de matriz de *Aging List* (faixas de vencimento: 1–15 dias, 16–30 dias, 31–60 dias e +60 dias) sobre os **R$ 2,40 Bi** em aberto.
- Implementação de navegação funcional para as abas laterais (*Vendas, Entrega e Clientes*).
  

> _Neste projeto os dados originais não foram disponibilozados, pois o arquivo pbix já continha as tabelas necessárias._
