# Case: Previsão de custos operacionais de agências bancárias

## 1. Contextualização do problema de negócio

Imagine um banco com **3.000 agências** distribuídas pelo Brasil.

Atualmente, o planejamento orçamentário é realizado manualmente, utilizando históricos de despesas e estimativas dos gestores regionais.

Esse processo apresenta alguns problemas:

- Baixa previsibilidade orçamentária.
- Superestimação e subestimação de despesas.
- Dificuldade para identificar agências com custos anormais.
- Ausência de critérios estatísticos para estimar custos.
- Dificuldade para simular cenários futuros.

Nosso desafio será construir um modelo capaz de **prever o custo operacional mensal de uma agência bancária**.

Além da previsão, queremos compreender quais variáveis estão associadas ao aumento ou à redução desses custos.

## 2. Roadmap do projeto

Utilizaremos o **CRISP-DM (Cross-Industry Standard Process for Data Mining)** como referência metodológica, complementado por práticas modernas de **MLOps**.

| Etapa | Atividade | Entregável |
| :---: | --- | --- |
| 01 | Business Understanding | Definição do problema |
| 02 | Data Understanding | Conhecimento dos dados |
| 03 | Data Profiling | Diagnóstico da qualidade |
| 04 | EDA | Análise exploratória |
| 05 | Statistical Analysis | Análise estatística |
| 06 | Data Preparation | Dados preparados |
| 07 | Feature Engineering | Variáveis explicativas |
| 08 | Data Splitting | Treino, validação e teste |
| 09 | Baseline | Modelo de referência |
| 10 | Modeling | Regressão linear |
| 11 | Model Evaluation | Métricas de desempenho |
| 12 | Residual Analysis | Diagnóstico dos resíduos |
| 13 | Model Assumptions | Validação das suposições |
| 14 | Model Interpretation | Interpretação dos coeficientes |
| 15 | Model Optimization | Ridge, Lasso e Elastic Net |
| 16 | Experiment Tracking | MLflow |
| 17 | Deployment | Disponibilização do modelo |
| 18 | Monitoring | Drift e performance |
| 19 | Business Impact | Mensuração de valor |

Em cada etapa, vamos estudar não apenas **como fazer**, mas **por que fazer**.

---

## ETAPA 01 — Business Understanding

### 1.1 Enquadramento do problema

Antes de escrever qualquer código, precisamos definir matematicamente o problema.

| Característica | Definição |
| --- | --- |
| Tipo de aprendizado | Supervisionado |
| Classe do problema | Regressão |
| Algoritmo inicial | Regressão linear múltipla |
| Requer fit? | Sim |
| Variável-alvo | Custo operacional mensal |
| Unidade de análise | Agência × mês |
| Frequência de previsão | Mensal |
| Horizonte de previsão | Próximo mês |
| Tipo de inferência | Batch |
| Interpretabilidade | Alta |

Utilizaremos uma **regressão linear múltipla** porque teremos diversas variáveis explicativas.

### 1.2 Variáveis do modelo

Nosso dataset terá as seguintes informações:

| Variável | Tipo | Descrição |
| --- | --- | --- |
| `id_agencia` | Identificador | Código da agência |
| `mes_referencia` | Temporal | Mês de referência |
| `area_m2` | Numérica contínua | Área construída |
| `qtd_funcionarios` | Numérica discreta | Número de funcionários |
| `fluxo_clientes` | Numérica discreta | Fluxo mensal estimado |
| `idade_imovel` | Numérica | Idade do imóvel em anos |
| `qtd_equipamentos` | Numérica discreta | Equipamentos instalados |
| `tarifa_energia` | Numérica contínua | Tarifa de energia prevista |
| `regiao` | Categórica nominal | Região geográfica |
| `tipo_agencia` | Categórica nominal | Porte da agência |
| `custo_operacional` | Numérica contínua | Variável-alvo |

> [!IMPORTANT]
> Todas as variáveis utilizadas na previsão deverão estar disponíveis no momento em que ela for realizada. Caso contrário, poderemos introduzir **Data Leakage**.
