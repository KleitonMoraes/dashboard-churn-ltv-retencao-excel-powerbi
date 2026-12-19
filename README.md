# Dashboard de Churn, LTV e Retenção por Coorte — Excel + Power BI

Projeto de portfólio de **Kleiton Almeida Moraes** com dashboard interativo para analisar **churn (cancelamentos), LTV (valor do cliente ao longo do tempo) e retenção por coorte**, combinando a modelagem e os cálculos no **Excel** com a visualização e as medidas **DAX** no **Power BI**.

## 📁 Arquivo do projeto

- `Dashboard_Churn_LTV_Retencao_Excel_PowerBI.xlsx` — planilha com a base, os cálculos e o dashboard interativo.

## 🎯 Objetivo

Responder, de forma visual e clicável, perguntas de negócio como:

- Qual é a taxa de churn e como ela evolui ao longo do tempo?
- Quanto vale um cliente ao longo da relação com a empresa (LTV)?
- Quais coortes (grupos de clientes que entraram no mesmo período) retêm melhor ou pior nos meses seguintes?
- Quais planos, segmentos e regiões concentram maior cancelamento ou maior valor?

## 📊 Indicadores (KPIs)

- **Taxa de churn (%)** — clientes cancelados em relação à base ativa no período.
- **Clientes ativos, novos e cancelados** no período.
- **LTV médio** — receita média acumulada por cliente.
- **Receita / MRR** e receita perdida com cancelamentos.
- **Retenção por coorte (%)** — percentual da coorte que permanece ativa mês a mês.
- **Tempo médio de permanência** dos clientes.

## 🔎 Filtros clicáveis (segmentações)

O dashboard permite filtrar todos os indicadores e gráficos clicando em:

- **Plano**
- **Segmento**
- **Região**
- **Status** (ativo / cancelado)

Ao selecionar um filtro, os cartões de KPI, os gráficos e a tabela de coorte são recalculados automaticamente.

## 📈 Gráficos e análises

- **Mapa de calor de retenção por coorte** — linhas são as coortes de entrada e colunas são os meses decorridos; as cores mostram onde a retenção cai mais rápido.
- Evolução mensal do churn e dos clientes ativos/cancelados.
- LTV e receita por plano, segmento e região.
- Comparativos de cancelamento entre planos e regiões para priorizar ações de retenção.

## 🧮 Medidas DAX (Power BI)

Exemplos das medidas utilizadas na versão em Power BI:

```DAX
Clientes Ativos = CALCULATE(DISTINCTCOUNT(Clientes[ID]), Clientes[Status] = "Ativo")

Clientes Cancelados = CALCULATE(DISTINCTCOUNT(Clientes[ID]), Clientes[Status] = "Cancelado")

Taxa de Churn % = DIVIDE([Clientes Cancelados], [Clientes Ativos] + [Clientes Cancelados])

Receita Total = SUM(Clientes[Receita])

LTV Medio = DIVIDE([Receita Total], DISTINCTCOUNT(Clientes[ID]))

Retencao Coorte % = DIVIDE([Clientes Ativos], [Clientes da Coorte])
```

## 🛠️ Tecnologias e habilidades demonstradas

- **Excel:** tabelas estruturadas, fórmulas, tabelas dinâmicas, segmentações de dados (filtros clicáveis), formatação condicional (mapa de calor) e gráficos dinâmicos.
- **Power BI:** modelagem de dados, medidas DAX, segmentações interativas e storytelling visual.
- **Análise de dados:** definição de KPIs de churn, LTV e retenção, análise de coorte e leitura de negócio para ações de retenção.

## ▶️ Como usar

1. Baixe e abra `Dashboard_Churn_LTV_Retencao_Excel_PowerBI.xlsx` no Excel.
2. Use os filtros clicáveis de plano, segmento, região e status.
3. Observe os KPIs, os gráficos e o mapa de calor de coorte se atualizarem.
4. No Power BI, conecte a mesma base e recrie os visuais com as medidas DAX acima.

## 👤 Autor

**Kleiton Almeida Moraes** — Analista de Dados | Excel • Power BI • BI

Aberto a oportunidades em **São José dos Pinhais, Curitiba e remoto**. Recrutadores e empresas: fiquem à vontade para explorar o repositório e entrar em contato pelo LinkedIn.
