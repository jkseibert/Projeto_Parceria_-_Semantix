# Análise de Atrasos Logísticos — GlobalFlow Logistics

Projeto de análise de dados desenvolvido em parceria com a Semantix, a partir de um problema real de operação logística: atrasos sistemáticos nas entregas e o impacto disso em custo, cancelamentos e confiança do cliente.

## Problema

A GlobalFlow Logistics enfrenta atrasos recorrentes entre os centros de distribuição (CDs) e os clientes finais. A pergunta central do projeto é: **onde estão os gargalos — em quais regiões, CDs e transportadoras — e o que pode ser ajustado para reduzir atrasos e cancelamentos?**

## Dados

- Dataset simulado de pedidos (OMS), com **1.000 registros e 8 colunas**: região, CD de origem, transportadora, custo de frete, prazo prometido, prazo real e status da entrega.
- Dados anonimizados, em conformidade com a LGPD/GDPR.

## Método

1. **Limpeza e tratamento** dos dados com Pandas (verificação de nulos e tipos).
2. **Análise exploratória (EDA)**: distribuição de status, custo médio por transportadora e cruzamentos de atraso por região, CD e transportadora.
3. **Visualizações** com Matplotlib e Seaborn para comparar performance entre regiões, CDs e transportadoras.
4. **Exportação do dataset tratado** para construção de dashboard no Looker Studio.

## Principais resultados

- **46,1% dos pedidos foram entregues com atraso** e 16,8% foram cancelados — só 37,1% chegaram no prazo.
- A região **Sudeste tem a maior taxa de atraso (49,6%)**, e o **CD de Minas Gerais** concentra a maior taxa de atraso entre os CDs (47,2%).
- O **CD de São Paulo** tem a maior incidência de cancelamentos (20,2%).
- Entre as transportadoras, a **GlobalExpress tem o menor custo médio, mas a maior taxa de atraso (46,7%)** — um sinal de alerta para revisão de contrato.
- Quanto menor o prazo prometido ao cliente, maior o atraso médio: prometer 3 dias gera, em média, 5,5 dias de atraso. O prazo exibido na compra não condiz com a capacidade operacional.

## Recomendações

- Priorizar a otimização dos processos de despacho no CD de São Paulo, foco dos cancelamentos.
- Rever o contrato e os níveis de serviço da transportadora com pior desempenho.
- Ajustar o prazo prometido ao cliente na hora da compra para valores realistas, reduzindo atrasos e cancelamentos.

## Ferramentas

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook (Google Colab) · Looker Studio

## Como executar

Abra o notebook `Projeto_Parceria_|_Semantix.ipynb` no Google Colab ou em um ambiente Jupyter com as bibliotecas acima instaladas e execute as células em ordem.
