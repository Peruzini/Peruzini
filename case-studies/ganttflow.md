# GanttFlow for Power BI — Executive Project Controls

**Projeto autoral · Business Intelligence & Product Engineering · Validação nativa documentada em 07/12/2026 (0.1.0.27)**

[**Vitrine pública**](https://peruzini.github.io/bi-analytics-portfolio/ganttflow/) · [**Laboratório interativo**](https://peruzini.github.io/bi-analytics-portfolio/ganttflow/#demonstracao) · [Resumo das evidências](https://github.com/Peruzini/bi-analytics-portfolio/blob/main/ganttflow/README.md)

[![Demonstração HTML independente](https://raw.githubusercontent.com/Peruzini/bi-analytics-portfolio/main/ganttflow/lab-preview.png)](https://peruzini.github.io/bi-analytics-portfolio/ganttflow/#demonstracao)

## Problema de negócio

PMOs, planejamento e engenharia precisam compreender hierarquia de atividades, progresso e desvios de prazo no mesmo ambiente onde analisam os indicadores de negócio. Um Gantt básico não oferece toda essa leitura executiva.

## Solução implementada

GanttFlow é um visual personalizado Power BI que reúne EAP interativa, progresso, marcos, baseline/forecast/actual, dependências, filtros e seleção nativa, zoom, foco atual, temas, legenda e tooltip premium. O contrato tabular aceita 22 papéis de dados. A camada de transformação permite adaptar fontes de cronograma ao contrato, sem afirmar integração direta com todos os sistemas.

## Arquitetura

Power BI DataView → conversão e qualidade → hierarquia e métricas de cronograma → renderização TypeScript/DOM/Less → interações e Formatting Model. Empacotamento PBIVIZ, testes unitários e controle de versões.

## Resultado técnico em 07/12/2026

| Indicador | Evidência representativa |
|---|---|
| Candidato nativo | 0.1.0.27 |
| Papéis de dados preservados | 22 |
| Completude em fronteira nativa | 2.999 / 3.000 / 3.001 / 5.000 registros recebidos integralmente |
| Temas | 6 |
| Idiomas | PT / EN / ES |
| Testes do carregador segmentado | 5/5 na etapa |
| Build, lint e typecheck | PASS na etapa |

O cenário de 3.000 registros apresentou alerta preventivo de completude; o cenário de 5.000 recebeu todos os registros e exibiu 4.749 atividades. Não se trata de benchmark de desempenho sustentado ou certificação universal.

## Limites e evolução

Validação nativa representativa no Desktop; desempenho sustentado, ciclo de vida, revisão de dependências, Service, acessibilidade ampliada, licenciamento e AppSource ainda pendentes. Não existe alegação de lançamento comercial ou certificação Microsoft. A demonstração pública HTML usa 27 registros sintéticos e não executa o PBIVIZ original. Código, pacote e relatório privados permanecem protegidos.

## Competências demonstradas

| Área | Aplicação no projeto |
| --- | --- |
| Business Intelligence e planejamento | Contrato de dados de cronograma, EAP, avanço, baseline, forecast e análise de desvios. |
| Engenharia de software | Componentes TypeScript, Power BI Visual SDK, conversão do DataView, renderização DOM/Less e Formatting Model. |
| Engenharia de produto | Requisitos de negócio, UX analítica, hierarquia, temas, personalização e internacionalização. |
| Qualidade e entrega | Testes unitários, typecheck, lint, build, versionamento Git e empacotamento PBIVIZ. |

A vitrine e o laboratório público complementam as evidências nativas com uma apresentação independente e navegável. As competências acima descrevem o escopo documentado do projeto, não resultados de clientes ou uma certificação de produção.

[Voltar ao perfil profissional](../README.md) · [Explorar os demais cases](https://peruzini.github.io/bi-analytics-portfolio/#cases)
