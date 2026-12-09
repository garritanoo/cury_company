# Projeto: Cury Company — Análise de Crescimento & KPIs de Marketplace

[![Acessar Dashboard](https://img.shields.io/badge/DASHBOARD_ONLINE-STREAMLIT-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://juarez-cury-company.streamlit.app/)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-181717?style=for-the-badge&logo=streamlit&logoColor=FF4B4B)

**Fonte dos dados:** [Food Delivery Dataset (Kaggle)](https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset?select=train.csv)

---

## 1. Problema de Negócio

A **Cury Company** é uma empresa de tecnologia que opera um aplicativo de delivery no modelo **Marketplace**, conectando três pontas: **restaurantes parceiros**, **entregadores** e **consumidores finais**.

Embora o volume de entregas estivesse em expansão, a liderança (CEO) não possuía visibilidade centralizada dos indicadores-chave de desempenho (KPIs) para acompanhar a operação e tomar decisões rápidas. O objetivo deste projeto foi estruturar um painel estratégico de Business Intelligence reunindo as métricas essenciais de crescimento, eficiência logística e qualidade do serviço.

---

## 2. Premissas e Escopo da Análise

- **Período analisado:** 11/02/2022 a 06/04/2022.
- **Modelo de negócio:** Marketplace (intermediação entre restaurantes, entregadores e clientes).
- **Tratamento de dados (ETL):** Limpeza de registros inconsistentes/nulos, padronização de tipos de dados e criação de colunas derivadas para análise temporal e geográfica.
- **Dimensões de análise:** O painel foi dividido em três visões gerenciais: **Empresa**, **Restaurantes** e **Entregadores**.

---

## 3. Estratégia da Solução e Métricas (KPIs)

O dashboard interativo foi construído para responder às perguntas de negócio de cada frente operacional:

### 🏢 Visão Empresa (Crescimento e Demanda)
1. Volume de pedidos por dia e por semana.
2. Participação percentual (%) de pedidos por condição de trânsito.
3. Volume de pedidos segmentado por tipo de tráfego e por cidade.
4. Volume de pedidos por tipo de entrega.
5. Cruzamento de pedidos por condição de trânsito e perfil de cidade.

### 🍽️ Visão Restaurantes (Operação e Tempo de Entrega)
1. Total de pedidos únicos realizados.
2. Distância média percorrida entre restaurantes e clientes.
3. Tempo médio e desvio padrão de entrega em períodos de festival vs. dias normais.
4. Tempo médio e distribuição das entregas por cidade.
5. Tempo médio de entrega segmentado por tipo de pedido.

### 🛵 Visão Entregadores (Performance e Frota)
1. Perfil etário da base (entregador mais velho e mais novo).
2. Avaliação média por condição de veículo (melhor e pior estado).
3. Avaliação média individual por entregador.
4. Impacto das condições de trânsito e climáticas na avaliação das entregas.
5. Tempo médio dos entregadores mais rápidos (geral e por cidade).

---

## 4. Principais Insights de Negócio

1. **Sazonalidade diária previsível:** O volume de pedidos apresenta variação cíclica de aproximadamente **10%** entre dias consecutivos, permitindo melhor planejamento de escala de entregadores.
2. **Gargalo de tráfego em cidades *Semi-Urban*:** Cidades classificadas como *Semi-Urban* não registram cenários de trânsito baixo, exigindo maior margem de segurança nas estimativas de entrega (SLA).
3. **Variabilidade climática:** As maiores dispersões (variações) no tempo de entrega ocorrem em dias de **clima ensolarado**, indicando que fatores externos além da chuva (como picos de demanda ou trânsito intenso) impactam fortemente a previsibilidade logística.
 
> _**SLA** é a sigla em inglês para Service Level Agreement, que significa Acordo de Nível de Serviço. Na prática, é um acordo que define o que será entregue, em quanto tempo ou com qual qualidade, como isso vai ser medido e o que acontece se a meta não for cumprida._

---

## 5. Produto Final

Solução de BI publicada em nuvem, interativa e acessível via navegador:

👉 **[Acessar Dashboard Interativo — Cury Company](https://juarez-cury-company.streamlit.app/)**

---

## 6. Conclusão e Próximos Passos

O painel consolidou 20 indicadores operacionais e estratégicos em uma interface única, eliminando a necessidade de consultas manuais dispersas e evidenciando o crescimento consistente do volume de pedidos entre as **semanas 06 e 13 de 2022**.

**Evoluções futuras:**
- Inclusão de filtros dinâmicos de SLA para identificação de pedidos atrasados.
- Desenvolvimento de modelo preditivo (Machine Learning) para estimar o tempo de entrega com base em distância, clima e trânsito.

O painel pode ser acessado através do link: [Dashboard - Cury Company](https://juarez-cury-company.streamlit.app/)

