


<img width="1712" height="835" alt="image" src="https://github.com/user-attachments/assets/e5f06d4a-423b-4a70-ad58-8f907cfdb926" />


# Analise-comercial
Estou desenvolvendo meu portfólio como analista de dados e montei uma análise comercial de vendas de chocolate (3.282 registros, 6 países, jan/2022 a ago/2024). Compartilho o processo e o aprendizado.

Pipeline
🐍 Python (pandas): tratamento e padronização da base antes da modelagem
📊 Power BI: importação via Power Query, medidas em DAX (faturamento, ticket médio, nº de vendas) e construção do dashboard

O principal aprendizado: validação de totais
O CSV tratado usava ponto como separador decimal. Na importação, o Power BI com localidade pt-BR interpretou o ponto como separador de milhar. Como as casas decimais variavam por linha (1 casa em 2022, 2 casas nos anos seguintes), os valores foram inflados em 10x e 100x, e isso criou um salto artificial na série temporal. Esse salto foi o sinal de alerta. Validei a soma de total_venda no pandas, corrigi a tipagem da coluna e os totais passaram a bater.

Principais resultados
▪️ Faturamento: US$ 19,79 mi | 540.437 caixas | 3.282 vendas
▪️ Ticket médio: US$ 6.030 | receita por caixa: ~US$ 36,6
▪️ Distribuição por país: entre US$ 3,04 mi e 3,65 mi, e o maior (Austrália) representa ~18% do total
▪️ Série mensal: entre US$ 0,7 mi e 1,0 mi, sem tendência clara de crescimento
▪️ Produtos: os 5 primeiros ficam entre US$ 1,0 mi e 1,12 mi, sem produto dominante

Conclusão
O desempenho comercial é estável e com baixa concentração (país, produto e vendedor), o que reduz o risco de dependência. Em contrapartida, a receita está estagnada no período. Como próximos passos, pretendo analisar sazonalidade e a incorporar dados de custo para avaliar margem. A base cobre apenas jan a ago de cada ano e não tem custos, o que limita as conclusões.

Feedbacks e dicas de boas práticas são muito bem-vindos! 🙌

#PowerBI #Python #Pandas #AnáliseDeDados #DAX #PowerQuery #DataAnalytics
