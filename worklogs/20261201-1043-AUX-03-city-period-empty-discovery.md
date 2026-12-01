# AUX-03 — Worklog 2026-12-01 10:43 BRT
## Não gerar páginas de cidade/período indexáveis sem eventos

### Objetivo
Encontrar uma oportunidade de crescimento orgânico em páginas públicas de descoberta, sem repetir os artigos e issues SEO recentes.

### Área
SEO de páginas públicas, descoberta de eventos, páginas de cidade/período, links internos e conversão participante → evento.

### Coordenação consultada
- CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md recuperados diretamente do repositório.
- Worklog, claim e entregável AUX-03 de 29/11 recuperados integralmente.
- Assignments orchestration/assignments/AUX-03/W1.md, W2 e W3 consultados.
- Issues abertas de Cutinapp e PRs de crescimento/SEO pesquisados.
- Issues #643 e #637 consultadas diretamente.
- Issues #728, #729 e #730 recuperadas; nenhuma duplicação de escopo criada.

### Estado de coordenação confirmado
- CURRENT_STATE.md SHA 5a531c3469945a62f589a4a8d4f228c733144a3a: última atualização operacional encontrada em 30/10/2026.
- PRIORITIES.md SHA fd4d80e89b89753bb68c53e2bbd631803e8b2d68: alocação de 30/10; P1 cobre SEO que impeça indexação comercial e P2 expansão editorial após P0/P1.
- BLOCKERS.md SHA 3472cea057d2835ed7f151bae7f3ec404700f936: lista FIN-P0-001; não contém a issue Cutinapp #643.
- W2 (SEO, Blog & Public Discovery) está AVAILABLE, sem override W00.
- W1 (Instagram & Social Growth) está BLOCKED por dependência de mídia pública/Metricool no registro disponível.
- W3 (Producer Acquisition & Conversion) está DONE, com handoff de PR #724 pendente de revisão/integração.
- Worklog/claim mais recente recuperado: 29/11, artigo sobre página de evento que ajuda o público a decidir.
- Issue #643 está OPEN; atualização mais recente em 10/11/2026. Issue #637 está OPEN e claimada para atribuição first-touch.
- #728 (conteúdo integral no snapshot do blog), #729 (tipo do performer no Schema.org runtime) e #730 (atrações e links nos snapshots de eventos) estão OPEN e encaminhadas ao ownership de W09.

### Confirmado — código
Repositório: petertecnetdev/cutinapp.petertecnet.com.br.
Arquivo: scripts/generate-seo-snapshots.mjs.
SHA observado: b94de8800be96b236faff3cc08539f986cab55fd.

- applySeo(), linha 269, aplica robots=index, follow.
- discoverySchema(), linha 602, gera ItemList com numberOfItems: events.length, inclusive zero.
- discoveryBody(), linha 632, adiciona links de hoje/amanhã/fim de semana sem checar resultados.
- main(), linhas 755–757, grava snapshots dos quatro períodos mesmo quando o filtro retorna lista vazia.

O defeito de lógica é confirmado no código.

### Limitações e não confirmados
- A abertura de https://cutinapp.petertecnet.com.br retornou HTTP 530 nesta consulta.
- A API pública de eventos não ficou acessível pela ferramenta.
- Não foi possível executar o gerador, consultar o inventário atual ou inspecionar artefatos do build.
- Não foi comprovado que a última execução tenha gerado URLs vazias específicas.
- Não foi comprovada indexação dessas URLs no Google.
- Não foram encontrados eventos públicos verificáveis da Cutinapp nesta execução; nenhum evento de terceiros foi usado como se fosse da plataforma.
- Consultas de busca no repositório de coordenação não retornaram um claim ativo específico para esta subrotina; ownership de W09 sobre o gerador permanece documentado nas issues #728–#730.

### Hipótese
Páginas indexáveis sem resultados oferecem pouca utilidade para quem pesquisa eventos e podem criar rastreamento desnecessário. Documentação oficial do Google recomenda controlar conteúdo de baixo valor e combinações de navegação sem resultados; não há prova de penalização, queda de ranking ou indexação neste domínio.

### Trabalho realizado
1. Consultei coordenação, prioridades, bloqueios, assignments, worklog/claim mais recentes e issues/PRs.
2. Revisei o código da geração de snapshots e identifiquei o loop que grava páginas de período vazias.
3. Confirmei que o helper global marca todos os snapshots como index, follow.
4. Confirmei que a página base da cidade sempre linka para recortes temporais, mesmo sem resultados.
5. Pesquisei documentação oficial do Google sobre noindex e navegação facetada.
6. Criei a issue #731 com evidências, critérios de aceite, CTA, métricas e ownership W09 preservado.
7. Preparei copy de estado vazio útil: “Nenhum evento encontrado para este período em {cidade}”; CTA “Ver todos os eventos em {cidade}”.
8. Não alterei código, não criei branch/PR de produto, não fiz merge/build/deploy e não acessei VPS.

### Entregável
- Issue: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/731
- Documento: deliverables/AUX-03/20261201-1043-AUX-03-city-period-empty-discovery.md

### Canal
Google Search → página de cidade/período → página individual do evento.

### CTA
- Estado vazio: **Ver todos os eventos em {cidade}**.
- Página com eventos: abrir detalhes do evento e consultar opções reais de participação.

### Métrica
Principal: cliques de páginas de cidade/período para páginas individuais de eventos.
Complementares: impressões, cliques e CTR por URL; sessões orgânicas em eventos; intenção de compra/checkout quando instrumentada.
Baseline: N/D.

### Evidências
- Código e SHA: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/blob/main/scripts/generate-seo-snapshots.mjs
- Issue #731: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/731
- Issue #643: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/643
- Issue #637: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637
- Issue #728: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/728
- Google noindex: https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag
- Google faceted navigation: https://developers.google.com/crawling/docs/faceted-navigation

### Próxima ação
- W00 encaminhar #731 a W09 e reconciliar os arquivos globais de estado.
- W09 corrigir geração de snapshots/links e validar sitemap, robots e testes no mesmo SHA.
- AUX-03 validar HTML público de cidade real após runtime GO.
- Medir CTR e cliques para eventos com Search Console/GA4.

### Precisa da conta principal
SIM — coordenação com W00/W09 e liberação do runtime público para validação.

### Estado
ISSUE_731_CREATED — NOT_IMPLEMENTED — NOT_DEPLOYED — PUBLIC_INDEXATION_NOT_VERIFIED.