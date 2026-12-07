# ✈️ AeroDelay — Predição de Atrasos e Cancelamentos de Voos

**Machine Learning aplicado à operação aérea | Python · BTS · NOAA**

## Sobre o projeto

O AeroDelay é um projeto acadêmico de Ciência de Dados que investiga a influência de condições meteorológicas e características operacionais sobre atrasos e cancelamentos de voos.

O estudo utiliza dados históricos reais de operações aéreas e observações meteorológicas, desenvolvendo duas tarefas de classificação independentes:

1. **Predição de atrasos:** identificar voos com atraso de partida superior a 15 minutos.
2. **Predição de cancelamentos:** identificar voos com potencial de cancelamento.

O objetivo é avaliar como informações sobre clima, horários e operação aeroportuária podem auxiliar análises de risco e planejamento operacional.

## Bases de dados

| Fonte | Dados utilizados |
|---|---|
| BTS — Bureau of Transportation Statistics | Datas, horários, companhias aéreas, origem, destino, distância, atrasos e cancelamentos |
| NOAA — National Oceanic and Atmospheric Administration | Temperatura, ponto de orvalho, visibilidade e precipitação |

**Aeroportos analisados:** JFK e EWR.

A integração das bases foi realizada por aeroporto e proximidade temporal entre os voos e as observações meteorológicas.

## Metodologia

### 1. Preparação e integração

- Consolidação de arquivos mensais de voos.
- Limpeza e padronização de datas e horários.
- Tratamento das variáveis meteorológicas TMP, DEW, VIS e AA1.
- Associação temporal de registros de voos e meteorologia.
- Avaliação de duas estratégias para dados ausentes: interpolação temporal e exclusão de registros incompletos.

### 2. Análise exploratória

A análise investigou padrões de atraso por horário, companhia aérea, destino, mês e dia da semana, além de possíveis associações com condições meteorológicas.

Entre os achados apresentados:

- 22,6% dos voos foram classificados com atraso superior a 15 minutos.
- A maior frequência de atrasos ocorreu em junho, julho e dezembro.
- Voos atrasados apresentaram maior precipitação média.
- O horário programado de partida foi a variável individual de maior importância relativa no Random Forest analisado.

Esses resultados descrevem associações observadas nos dados e não estabelecem causalidade meteorológica.

### 3. Modelagem preditiva

Foram comparados quatro algoritmos:

- Decision Tree
- Random Forest
- Logistic Regression
- XGBoost

As duas tarefas foram modeladas separadamente, com divisão entre treino, validação e teste, preparação de variáveis categóricas e avaliação de desempenho.

## Resultados — Predição de atrasos

A variável-alvo foi DEP_DEL15, que indica atrasos de partida superiores a 15 minutos.

| Modelo | Accuracy | Precision (atraso) | Recall (atraso) | F1 (atraso) |
|---|---:|---:|---:|---:|
| Decision Tree | 0,736 | 0,44 | 0,76 | 0,56 |
| Random Forest | **0,812** | **0,55** | 0,71 | **0,62** |
| Logistic Regression | 0,653 | 0,34 | 0,65 | 0,45 |
| XGBoost | 0,730 | 0,42 | 0,69 | 0,53 |

**Destaque:** o Random Forest apresentou o maior F1 da classe de atraso entre os resultados de teste apresentados.

## Resultados — Predição de cancelamentos

O segundo problema consistiu em identificar cancelamentos de voos, uma tarefa caracterizada pelo desbalanceamento entre voos cancelados e não cancelados.

| Modelo | Accuracy | Precision (cancelamento) | Recall (cancelamento) | F1 (cancelamento) |
|---|---:|---:|---:|---:|
| Decision Tree | 0,966 | 0,05 | 0,84 | 0,10 |
| Random Forest | **0,998** | **0,60** | 0,75 | **0,67** |
| Logistic Regression | 0,803 | 0,01 | 0,79 | 0,02 |
| XGBoost | 0,992 | 0,20 | **0,84** | 0,33 |

**Destaque:** o Random Forest apresentou maior F1 no teste; o XGBoost atingiu maior recall, com precisão inferior.

*Os valores são os relatados na apresentação final do projeto. Algumas comparações entre experimentos, especialmente as estratégias de tratamento de nulos, ainda precisam ser documentadas com os notebooks originais.*

## Interpretação dos resultados

Os resultados indicam que atrasos de voos estão associados a fatores operacionais e meteorológicos combinados. Variáveis temporais, como horário de partida, apareceram entre as mais relevantes.

Na tarefa de cancelamentos, o desbalanceamento da classe positiva exige atenção especial ao equilíbrio entre precisão e recall.

A comparação das estratégias de tratamento dos dados climáticos também demonstrou a importância de avaliar o ganho preditivo efetivo em vez de assumir que maior quantidade de registros implica necessariamente melhor desempenho.

## Tecnologias e competências

**Linguagem:** Python

**Métodos:** análise exploratória, preparação de dados, integração temporal, classificação supervisionada, avaliação de modelos e tratamento de dados ausentes.

**Algoritmos:** Decision Tree, Random Forest, Logistic Regression e XGBoost.

**Métricas:** Accuracy, Precision, Recall e F1-score.

## Limitações

- Estudo restrito aos aeroportos JFK e EWR.
- Disponibilidade desigual de variáveis meteorológicas.
- Resultados condicionados ao período e ao conjunto de dados utilizados.
- Desbalanceamento relevante na tarefa de cancelamentos.
- Comparações experimentais adicionais dependem de revisão dos notebooks originais.
- Modelos baseados em dados históricos, sem demonstração de desempenho em produção.

## Próximos passos

- Expandir a análise para outros aeroportos.
- Investigar outras variáveis meteorológicas.
- Avaliar técnicas adicionais de balanceamento e ajuste de limiares.
- Desenvolver um dashboard no Power BI.
- Documentar a execução reproduzível dos experimentos.

## Aplicações potenciais

- Apoio à análise de risco operacional na aviação.
- Estudos de planejamento aeroportuário.
- Monitoramento de indicadores de pontualidade e cancelamento.
- Pesquisa aplicada em Ciência de Dados e Engenharia Aeroespacial.

## Autoria

Projeto acadêmico desenvolvido por **Kelly Alves** como parte da formação em Ciência de Dados.

[LinkedIn](https://www.linkedin.com/in/kellyalvesvieirapaula/) · [GitHub](https://github.com/KellyAlves322)
