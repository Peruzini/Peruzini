<div align="center">

<img src="assets/profile-banner.svg" alt="Rafael Peruzini — Business Intelligence, Analytics Engineering, Data &amp; Automation" width="100%">

**Transformo dados operacionais em informação confiável, indicadores de negócio e soluções analíticas.**

[**Portfólio BI & Analytics**](https://github.com/Peruzini/bi-analytics-portfolio) &nbsp;·&nbsp; [**Projetos**](#projetos-em-destaque) &nbsp;·&nbsp; [**Experiência**](#experiência) &nbsp;·&nbsp; [**Competências**](#stack) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/peruzini-rafael/)

</div>

---

## Engenharia, dados e negócio

Formado em **Engenharia de Minas e Ciência de Dados**, com experiência em **BI e automação na FGV IBRE** e em **planejamento e indicadores operacionais na CSN**. Conecto requisitos de negócio, qualidade dos dados, modelagem e visualização.

**Áreas de atuação:** Business Intelligence · Analytics Engineering · Data Engineering · Automação.

## Projetos em destaque

Três cases complementares, da engenharia de dados à tomada de decisão. Explore a solução, o código e as evidências de cada projeto.

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/fleet-dax-advanced"><img src="assets/case-fleet.svg" alt="Fleet Analytics: 4 dashboards, 68 medidas analíticas e 60 medidas de UX" width="100%"></a><br><strong><a href="https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/fleet-dax-advanced">Fleet Analytics →</a></strong></td>
<td width="33%" align="center"><a href="https://github.com/Peruzini/analytics-engineering-snowflake-dbt"><img src="assets/case-ecommerce.svg" alt="E-commerce Analytics: 6 fontes sintéticas, 7 marts dbt e 39 medidas DAX" width="100%"></a><br><strong><a href="https://github.com/Peruzini/analytics-engineering-snowflake-dbt">E-commerce Analytics →</a></strong></td>
<td width="33%" align="center"><a href="https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/big-data-equipamentos"><img src="assets/case-equip.svg" alt="EquipAnalytics: 100 mil eventos únicos, 7 testes aprovados e 99.698 registros válidos Silver" width="100%"></a><br><strong><a href="https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/big-data-equipamentos">EquipAnalytics →</a></strong></td>
</tr>
</table>

**Ir direto:** [Fleet](#01--fleet-analytics--business-intelligence-operacional) · [E-commerce](#02--e-commerce-analytics--analytics-engineering) · [EquipAnalytics](#03--equipanalytics--data-engineering)

### 01 · Fleet Analytics — Business Intelligence operacional

**Problema:** identificar os ativos que concentram perdas de desempenho, manutenção e custos.  
**Solução:** modelo dimensional, DAX avançado e quatro dashboards integrados de gestão de equipamentos.

<a href="https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/fleet-dax-advanced"><img src="https://raw.githubusercontent.com/Peruzini/bi-analytics-portfolio/main/projetos/fleet-dax-advanced/results/gallery/01-executiva.png" alt="Captura real da Visão Executiva no Power BI Desktop" width="100%"></a>

[**Galeria completa**](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/fleet-dax-advanced) · [PBIP editável](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/powerbi/fleet) · [Case técnico](case-studies/fleet-analytics.md)

<details>
<summary><strong>Arquitetura e linhagem — Power Query, modelo dimensional e DAX</strong></summary>

[![Arquitetura Fleet Analytics: Power Query, modelo estrela, DAX e Power BI](assets/architecture-fleet.svg)](assets/architecture-fleet.svg)

[Modelo dimensional e regras de negócio](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/fleet-dax-advanced) · [Modelo semântico](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/powerbi/fleet/FleetAnalytics.SemanticModel)

</details>

<details>
<summary><strong>Ver os outros três dashboards nativos</strong></summary>

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Peruzini/bi-analytics-portfolio/blob/main/projetos/fleet-dax-advanced/results/gallery/02-performance.png"><img src="https://raw.githubusercontent.com/Peruzini/bi-analytics-portfolio/main/projetos/fleet-dax-advanced/results/gallery/02-performance.png" alt="Performance da Frota" width="100%"></a><br><strong>Performance</strong></td>
<td width="33%" align="center"><a href="https://github.com/Peruzini/bi-analytics-portfolio/blob/main/projetos/fleet-dax-advanced/results/gallery/03-manutencao.png"><img src="https://raw.githubusercontent.com/Peruzini/bi-analytics-portfolio/main/projetos/fleet-dax-advanced/results/gallery/03-manutencao.png" alt="Manutenção e Pareto" width="100%"></a><br><strong>Manutenção &amp; Pareto</strong></td>
<td width="33%" align="center"><a href="https://github.com/Peruzini/bi-analytics-portfolio/blob/main/projetos/fleet-dax-advanced/results/gallery/04-criticidade.png"><img src="https://raw.githubusercontent.com/Peruzini/bi-analytics-portfolio/main/projetos/fleet-dax-advanced/results/gallery/04-criticidade.png" alt="Criticidade e Priorização" width="100%"></a><br><strong>Criticidade</strong></td>
</tr>
</table>

As quatro páginas desktop foram visualmente aprovadas pelo autor e publicadas. Os dados são 100% sintéticos.

</details>

### 02 · E-commerce Analytics — Analytics Engineering

**Problema:** consolidar fontes comerciais com granularidades distintas e evitar duplicidade na receita.  
**Solução:** dbt staging, intermediate e marts, controles de qualidade, processamento incremental, snapshot SCD2 e consumo em Power BI.

| Pedidos sintéticos | Receita reconhecida no cenário | Marts analíticos |
| :---: | :---: | :---: |
| **4.200** | **R$ 2,70 milhões** | **7** |

[**Repositório**](https://github.com/Peruzini/analytics-engineering-snowflake-dbt) · [Case técnico](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/blob/main/docs/PORTFOLIO_CASE_STUDY.md) · [PBIP](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/tree/main/powerbi) · [Modelos dbt](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/tree/main/models)

<a href="https://github.com/Peruzini/analytics-engineering-snowflake-dbt/tree/main/labs/ecommerce-analytics"><img src="https://raw.githubusercontent.com/Peruzini/analytics-engineering-snowflake-dbt/main/labs/ecommerce-analytics/gallery/executiva.png" alt="Captura real do dashboard HTML E-commerce Analytics — Receita e performance" width="100%"></a>

[**Galeria HTML completa — 4 dashboards**](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/tree/main/labs/ecommerce-analytics) · [Receita](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/tree/main/labs/ecommerce-analytics/gallery/executiva.png) · [Pedidos](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/tree/main/labs/ecommerce-analytics/gallery/pedidos.png) · [Clientes](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/tree/main/labs/ecommerce-analytics/gallery/clientes.png) · [Canais](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/tree/main/labs/ecommerce-analytics/gallery/canais.png)

*Capturas reais do navegador, dados 100% sintéticos. A vitrine HTML possui filtros, gráficos interativos e exportação; é independente do PBIP.*

<details>
<summary><strong>Arquitetura e linhagem — seeds, dbt, marts e Power BI</strong></summary>

[![Linhagem E-commerce: seeds CSV, dbt DuckDB, marts, Power Query e Power BI](assets/architecture-ecommerce.svg)](assets/architecture-ecommerce.svg)

[Documentação de linhagem dbt](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/blob/main/docs/model-lineage.md) · [Baseline Snowflake](https://github.com/Peruzini/analytics-engineering-snowflake-dbt/blob/main/docs/SNOWFLAKE_INTEGRATION_BASELINE_2026-10-12.md)

</details>

### 03 · EquipAnalytics — Data Engineering

**Problema:** garantir a confiabilidade dos indicadores operacionais diante de duplicidades, rejeições e valores inconsistentes.  
**Solução:** processamento PySpark em Bronze/Silver/Gold, validação, deduplicação, reconciliação e persistência Parquet.

<a href="https://github.com/Peruzini/bi-analytics-portfolio/tree/main/labs/equipanalytics"><img src="https://raw.githubusercontent.com/Peruzini/bi-analytics-portfolio/main/labs/equipanalytics/gallery/pipeline.png" alt="Captura real da vitrine HTML EquipAnalytics — Pipeline e escala" width="100%"></a>

[**Galeria HTML — 3 dashboards**](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/labs/equipanalytics) · [Pipeline e escala](https://github.com/Peruzini/bi-analytics-portfolio/blob/main/labs/equipanalytics/gallery/pipeline.png) · [Qualidade](https://github.com/Peruzini/bi-analytics-portfolio/blob/main/labs/equipanalytics/gallery/qualidade.png) · [Eficiência operacional](https://github.com/Peruzini/bi-analytics-portfolio/blob/main/labs/equipanalytics/gallery/operacao.png)

| Eventos únicos gerados | Rejeições | Versões duplicadas |
| :---: | :---: | :---: |
| **100.000** | **302** | **200** |

[**Case técnico**](case-studies/equipanalytics.md) · [Código](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/big-data-equipamentos) · [Registro da execução](https://github.com/Peruzini/bi-analytics-portfolio/blob/main/projetos/big-data-equipamentos/results/ci-100k.json) · [CI registrada](https://github.com/Peruzini/bi-analytics-portfolio/actions/runs/34867957046)

*Capturas reais do navegador. Pipeline e qualidade usam as contagens históricas de execução Spark local em CI (14/09/2026); eficiência operacional usa exclusivamente os agregados versionados da amostra de 10 registros (4 válidos). Não são capturas Power BI nem nova execução Spark.*

<details>
<summary><strong>Arquitetura e fluxo — Bronze, qualidade, Silver e Gold</strong></summary>

[![Pipeline EquipAnalytics: Bronze, validação PySpark, Silver, Gold e quarentena](assets/architecture-equip.svg)](assets/architecture-equip.svg)

[Validação e reconciliação](https://github.com/Peruzini/bi-analytics-portfolio/blob/main/projetos/big-data-equipamentos/docs/validacao.md) · [Registro CI de 100 mil eventos](https://github.com/Peruzini/bi-analytics-portfolio/blob/main/projetos/big-data-equipamentos/results/ci-100k.json)

</details>

<details>
<summary><strong>Outros estudos analíticos — projetos, comercial e marketing</strong></summary>

| Projeto | Competências demonstradas | Explore |
| --- | --- | --- |
| **Indicadores de projetos** | Backlog, prazos, planejamento e desempenho de equipes | [3 dashboards HTML](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/labs/projetos) · [Estudo](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/indicadores-projetos) |
| **Análise comercial** | Receita, margem, categorias e lojas | [3 dashboards HTML](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/labs/comercial) · [Estudo](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/analise-comercial) |
| **Marketing Analytics** | Aquisição, conversão, CAC e ROAS | [3 dashboards HTML](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/labs/marketing) · [Estudo](https://github.com/Peruzini/bi-analytics-portfolio/tree/main/projetos/marketing-analytics) |

</details>

---

## Experiência

**FGV IBRE — Analista de BI**  
Power BI, SQL/Oracle, Snowflake, automações, indicadores, qualidade de dados e apoio a áreas de negócio.

**CSN — Técnico Especialista em Planejamento**  
Planejamento, KPIs operacionais, análise de equipamentos, acompanhamento de desempenho e suporte à tomada de decisão.

## Stack

<img src="assets/competencias.svg" alt="Mapa de competências: BI, Analytics Engineering, Data Engineering e Automação" width="100%">

**BI:** Power BI, DAX e Power Query · **Analytics Engineering:** SQL, dbt e Snowflake · **Data Engineering:** Python e PySpark · **Automação:** APIs e Power Automate.

<details>
<summary><strong>Ver stack técnica completa</strong></summary>

| Área | Tecnologias e práticas |
| --- | --- |
| **Business Intelligence** | Power BI, DAX, Power Query/M, modelagem dimensional, dashboards, KPIs |
| **Analytics Engineering** | SQL, dbt, Snowflake, Oracle, SQL Server, transformação, testes e regras de negócio |
| **Data Engineering** | Python, pandas, PySpark, Spark SQL, Parquet, AWS Athena, Databricks |
| **Automação e integração** | APIs, requests, Power Automate, SharePoint, rotinas Python |
| **IA aplicada a Analytics** | Snowflake Cortex, validação de respostas, preparação de contexto e casos de uso analíticos |
| **Engenharia de software** | Git, GitHub, branches, pull requests, GitHub Actions, testes e documentação |
| **Web / produto** | PHP, HTML, CSS, JavaScript, WordPress, Node.js |
| **Negócio** | Levantamento de requisitos, planejamento, indicadores, análise de desvios e melhoria de processos |

</details>

---

## Outros projetos e produtos digitais

Além de dados e BI, desenvolvo ferramentas, automações, produtos web e projetos de pesquisa aplicada.

| Projeto | Conheça |
| --- | --- |
| GanttFlow — planejamento no Power BI | [Case](case-studies/ganttflow.md) |
| CYBER ÁTRIA — segurança digital | [Case](case-studies/cyber-atria.md) |
| VTT Scene Compiler — IA aplicada | [Case](case-studies/vtt-scene-compiler.md) |
| Forja Mineira D20 — WordPress | [Repositório](https://github.com/Peruzini/forja-mineira-d20) |
| Portfólio Web — desenvolvimento para negócios | [Repositório](https://github.com/Peruzini/portfolio-web) |

<details>
<summary><strong>Explorar projetos recentes, pesquisa e catálogo de repositórios</strong></summary>

### Projetos recentes — registro de novembro de 2026

Além dos cases de BI, estou desenvolvendo produtos de software e ferramentas com fluxos de teste, documentação e evolução incremental. O **estado de cada projeto é explicitado**, sem confundir protótipo, PR de desenvolvimento e entrega em produção.

| Projeto | Escopo demonstrável | Situação |
| --- | --- | --- |
| **[Competir — eventos e fotografias](docs/PROJETOS_RECENTES_2026-11-21.md#competir--eventos-e-fotografias)** | Plataforma para organizadores e fotógrafos: galerias, inscrições simuladas, painéis operacionais e backup/restauração sintéticos | Protótipo local; OPS-02E2 integrada à `main`; pagamentos reais em HOLD |
| **[Noite Infinita — jogo HTML5](docs/PROJETOS_RECENTES_2026-11-21.md#noite-infinita--jogo-html5)** | Jogo de sobrevivência para desktop/mobile, arte, progressão, armas e inimigos | Release candidate privado na `main`; melhorias GD-07/08 em PRs draft |
| **[Forja WP Bridge](docs/PROJETOS_RECENTES_2026-11-21.md#forja-wp-bridge--integração-chatgpt-e-wordpress)** | Pesquisa de integração ChatGPT/WordPress, OAuth, multiusuário e segurança em staging | Provas e branches em desenvolvimento; conexão real ainda não homologada |
| **[Warhammer TTS Narrator](docs/PROJETOS_RECENTES_2026-11-21.md#warhammer-tts-narrator--pesquisa-em-voz-ia)** | Pesquisa de narração PT-BR com TTS open-source, Colab e Drive | Pesquisa em PRs draft; não há versão de produção homologada |

[Ver panorama atualizado, limites e evidências](docs/PROJETOS_RECENTES_2026-11-21.md).

### Todos os repositórios

[**Catálogo dos 29 repositórios da conta — conferência em 21/11/2026**](docs/REPOSITORY_CATALOG_2026-11-21.md) — projetos ativos, cases, trabalhos acadêmicos e forks de terceiros. Os repositórios privados só são acessíveis a quem tem permissão. O inventário anterior de 19/10 permanece como registro histórico.

### Produtos digitais e portfólio web

#### Forja Mineira D20 — WordPress e evolução de produto

[Ver código e documentação](https://github.com/Peruzini/forja-mineira-d20) · [Site público](https://forjamineirad20.com.br/)

Projeto editorial e técnico com desenvolvimento e manutenção de plugins PHP/CSS/JavaScript, organização de conteúdo, SEO e estratégias de atualização e rollback. A integração própria Forja WP Bridge permanece em pesquisa; **a conexão MCP real no Chat normal não está homologada**.

#### Portfólio Web — desenvolvimento para negócios

[Ver repositório](https://github.com/Peruzini/portfolio-web)

Sites institucionais e landing pages em PHP, HTML, CSS e JavaScript, com atenção a responsividade, formulários e implantação. Os [materiais de apresentação](https://github.com/Peruzini/portfolio-web/tree/main/docs/previews) são prévias de projeto, não validação de funcionamento dos sites.

### R&D e produtos em desenvolvimento

Além dos estudos de portfólio, desenvolvo projetos de pesquisa, ferramentas e automações que complementam meu trabalho em dados, arquitetura de software e IA aplicada.

| Projeto | Foco | Evidência pública |
| --- | --- | --- |
| **GanttFlow for Power BI** | Produto de Gantt para planejamento, baseline e análise de desvios no Power BI | [Case study](case-studies/ganttflow.md) |
| **VTT Scene Compiler** | Pipeline assistido por IA para reconstrução estrutural de battlemaps | [Case study com arquitetura e benchmarks](case-studies/vtt-scene-compiler.md) |
| **CYBER ÁTRIA** | Scanner passivo e autorizado com saída estruturada para revisão | [Case study com pipeline e validação prática](case-studies/cyber-atria.md) |
| **API de gerenciamento do Facebook** | Integração entre Página do Facebook, Meta Graph API e clientes autorizados | [Repositório público](https://github.com/Peruzini/API-de-gerenciamento-do-Facebook) |

> A visibilidade dos repositórios varia de acordo com o projeto. Quando houver dados internos ou evidências não publicáveis, compartilho apenas material autorizado.

[Estudo acadêmico de NBA Data Analytics](https://github.com/Peruzini/M3-NBA-DataAnalytics-SQL)

</details>

## Como trabalho

**Negócio → Dados → Modelagem → Analytics → Entrega**

Requisitos e regras de negócio, qualidade de dados, transformação, medidas, visualização e documentação.

Versiono código, medidas, regras e evidências para manter a rastreabilidade. Distingo implementação, testes automatizados, protótipos e aceites visuais; os resultados demonstrativos não representam operações reais.

---

<div align="center">

**Dados confiáveis. Indicadores claros. Decisões melhores.**

[Portfólio de BI e Analytics](https://github.com/Peruzini/bi-analytics-portfolio) · [Analytics Engineering](https://github.com/Peruzini/analytics-engineering-snowflake-dbt) · [Catálogo de projetos](docs/REPOSITORY_CATALOG_2026-11-21.md) · [LinkedIn](https://www.linkedin.com/in/peruzini-rafael/)

</div>
