# Public Budget Analysis

## Project overview

Brazilian federal, state and municipal budget data.

## Research or development question

How do revenue and expenditure profiles differ across government levels?

## Objectives and proposed methodology

Harmonize fiscal classifications and distinguish budget authorization from execution.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# 📊 Orçamento Público – Análise  
Exploração e visualização de dados orçamentários federais, estaduais e municipais. O objetivo é tornar mais acessível a compreensão do fluxo de receitas e despesas públicas no Brasil, promovendo transparência e contribuindo para a tomada de decisão em políticas públicas.

---

## 🎯 Objetivo  
Este projeto visa analisar e visualizar dados orçamentários de diferentes níveis de governo, com foco em:

- 🧾 Entender a alocação de recursos por áreas (saúde, educação, segurança etc.);
- 📈 Identificar padrões de gastos e variações ao longo do tempo;
- 🧩 Comparar prioridades orçamentárias entre entes federativos;
- 💡 Fornecer ferramentas visuais que facilitem o monitoramento dos gastos públicos.

---

## 🧰 Tecnologias e Ferramentas  
- 🐍 Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly)  
- 📓 Jupyter Notebooks  
- 🗃️ Git e GitHub  
- 🏛️ Dados do SIOP, Tesouro Nacional, Portal da Transparência  
- 🌎 Dados socioeconômicos do IBGE  

---

## 📁 Estrutura do Projeto orcamento-publico-analise/

├── data/ # Dados brutos e processados

├── notebooks/ # Jupyter Notebooks com análises

├── src/ # Scripts auxiliares e funções

├── preprocessing/ # Pré-processamento e limpeza de dados

├── outputs/ # Gráficos, tabelas e resultados

├── analise/ # Relatórios e interpretações

├── docs/ # Documentação complementar

├── tests/ # Testes do código

├── README.md # Este arquivo

├── requirements.txt # Dependências do projeto

├── .gitignore # Arquivos a serem ignorados pelo Git

└── LICENSE # Licença do projeto


---

## 📊 Fontes de Dados  
- 🏛️ **SIOP** – Sistema Integrado de Planejamento e Orçamento  
- 💰 **Tesouro Nacional** – Finanças públicas  
- 🔍 **Portal da Transparência** – Gastos governamentais  
- 🌍 **IBGE** – Indicadores demográficos e econômicos complementares  

---

## 🔍 Possíveis Perguntas de Pesquisa  
- 📉 Como variam os gastos por área entre diferentes estados ou municípios?  
- 💡 Qual a proporção do orçamento destinada à saúde e educação ao longo do tempo?  
- 💸 Há correlação entre PIB per capita e investimentos em políticas sociais?  
- 📊 Os gastos executados condizem com os orçamentos previstos?

---

## 📌 Status do Projeto  
🟢 Em desenvolvimento

---

## 📄 Licença  
Este projeto está licenciado sob os termos da **MIT License**.
