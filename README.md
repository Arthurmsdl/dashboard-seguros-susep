# 📊 Dashboard do Mercado Segurador Brasileiro — SUSEP (2021–2026)

Análise executiva e setorial do mercado de seguros no Brasil utilizando dados públicos do **Sistema de Estatísticas da SUSEP (SES)**, cobrindo evolução de prêmios, sinistralidade, comissionamento, rentabilidade por ramo e concentração de mercado.

---

## 🎯 Objetivo do Projeto
Transformar dados brutos regulatórios da SUSEP em um painel analítico interativo para responder a perguntas estratégicas de negócio:
- Como evoluíram os **Prêmios Emitidos** em comparação ao ano anterior (YoY)?
- Qual o comportamento da **Sinistralidade** mensal e acumulada em 12 meses?
- Quais **Grupos e Ramos** lideram a arrecadação e apresentam melhor equilíbrio técnico entre sinistralidade e comissionamento?
- Qual o grau de **concentração de mercado (Top 10)** e como cada seguradora performa frente à média do setor?

---

## 🛠️ Stack & Arquitetura da Solução
- **Fonte de Dados:** Base pública oficial **SUSEP / SES** (`Ses_seguros.csv`, `Ses_cias.csv`, `Ses_ramos.csv`, `ses_gruposramos.csv`).
- **ETL & Power Query (Linguagem M):**
  - Parametrização dinâmica do diretório local (`PastaSUSEP`) para facilitar portabilidade e atualização.
  - Preservação de códigos identificadores com zeros à esquerda (`coenti`, `coramo`) via tipagem explícita em texto antes da transformação numérica.
  - Tratamento de datas (`damesano`), padronização de nomes (`Text.Proper`, `Text.Trim`) e filtragem otimizada da tabela fato a partir de 2021.
- **Modelagem de Dados (Star Schema):**
  - Tabela fato `fSeguros` conectada a três dimensões (`dCalendario`, `dRamo` e `dSeguradora`) com relacionamentos `1:*` unidirecionais e tabela dedicada `_Medidas`.
- **Análise & DAX:**
  - **Indicadores Técnicos:** `Sinistralidade`, `Comissionamento`, `Prêmio Emitido` e `Prêmio Ganho`.
  - **Inteligência de Tempo:** `SAMEPERIODLASTYEAR` (YoY), `TOTALYTD` (Acumulado no Ano) e janela móvel de 12 meses com `DATESINPERIOD` (`Sinistralidade 12m`).
  - **Análise Competitiva:** `Market Share`, `RANKX` dinâmico (`Ranking Prêmio`), `TOPN` (`Participação Top 10`) e diferencial em pontos percentuais contra a média do mercado (`Dif. vs Mercado (p.p.)`).

---

## 🖥️ Estrutura do Dashboard

### 1. Visão Executiva
Panorama geral do setor com KPIs consolidados, evolução mensal vs. ano anterior, curva de sinistralidade 12m e rankings dos principais grupos de ramo e seguradoras.
![Visão Executiva](assets/visao-executiva.png)

### 2. Ramos & Produtos
Composição hierárquica da carteira (Treemap), matriz de dispersão cruzando **Sinistralidade vs. Comissionamento** por ramo e tabela detalhada expansível.
![Ramos e Produtos](assets/ramos-produtos.png)

### 3. Seguradoras & Concentração
Análise de concentração de mercado (Top 10), ranking completo com variação anual e desvio técnico frente à média do setor, além de comparativo temporal individualizado por seguradora.
![Seguradoras](assets/seguradoras.png)

### 4. Modelo de Dados (Star Schema)
![Modelo de Dados](assets/modelo.png)

---

## 🚀 Como Reproduzir
1. Baixe a base de dados **SES** no portal oficial de dados abertos da **SUSEP**.
2. Extraia os arquivos CSV na pasta `C:\SUSEP\` (ou altere o parâmetro `PastaSUSEP` no Power Query).
3. Abra o arquivo `.pbix` no **Power BI Desktop** e clique em **Atualizar (Refresh)**.
