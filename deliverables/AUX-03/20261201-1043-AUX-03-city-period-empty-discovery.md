# AUX-03 — 2026-12-01 10:43 BRT
## SEO de descoberta pública: não indexar páginas de cidade/período sem eventos

**Objetivo:** evitar que o gerador SEO publique páginas de descoberta vazias como landing pages indexáveis e manter a navegação de cidades útil para participantes.

## Área
SEO de páginas públicas, descoberta de eventos, páginas de cidade/período, links internos e conversão para páginas de eventos.

## Oportunidade
A Cutinapp já gera páginas de descoberta por cidade e por período (hoje, amanhã, fim de semana e próximos 7 dias). Esses recortes são úteis quando apresentam eventos reais. Quando não há eventos no período, uma URL com lista vazia não atende à intenção de busca nem ajuda o participante a encontrar uma experiência.

## Confirmado — código na main
Repositório: petertecnetdev/cutinapp.petertecnet.com.br

Arquivo: [scripts/generate-seo-snapshots.mjs](https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/blob/main/scripts/generate-seo-snapshots.mjs)

SHA observado: b94de8800be96b236faff3cc08539f986cab55fd.

Pontos verificados:
- Linha 269: applySeo() aplica robots=index, follow a todos os snapshots.
- Linha 602: discoverySchema() usa numberOfItems: events.length, inclusive quando o total é zero.
- Linha 632: discoveryBody() sempre apresenta links para hoje, amanhã e fim de semana na página da cidade, sem verificar se esses períodos têm eventos.
- Linhas 755–757: o loop calcula filtered e grava o snapshot mesmo quando filtered.length === 0.

**Defeito confirmado:** a lógica permite gerar snapshots de período com lista vazia e sinalização global index, follow.

**Não confirmado:** se a última execução real do gerador produziu alguma URL vazia, se essas URLs foram publicadas ou se o Google as indexou. A API pública não pôde ser consultada nesta execução e o domínio público retornou HTTP 530.

## Hipótese
Páginas de cidade/período sem resultados podem oferecer pouco valor à intenção de busca e consumir rastreamento sem acrescentar descoberta. A documentação do Google recomenda controlar conteúdo de baixo valor e URLs de navegação facetada que não oferecem resultados úteis; isso não prova penalização ou perda de ranking neste domínio.

## Recomendação
1. Não gerar snapshot indexável de período quando filtered.length === 0.
2. Não incluir links internos da página da cidade para períodos sem eventos.
3. Para acesso direto a um recorte sem resultados, apresentar um estado vazio útil e contextual, com noindex, follow ou resposta HTTP apropriada conforme o contrato de rota:
   - H1: **Nenhum evento encontrado para este período em {cidade}**
   - Texto: **Confira todos os eventos disponíveis ou escolha outro período.**
   - CTA: **Ver todos os eventos em {cidade}**
4. Preservar indexabilidade, canonical, ItemList e BreadcrumbList para períodos com eventos reais.
5. Validar o sitemap final e retirar URLs de período vazias, identificando o gerador de sitemap efetivamente usado no build.
6. Testar cidade com eventos, período preenchido, período vazio, links internos, robots e artefato de sitemap.

## Entregável concreto
Issue [#731 — Não gerar páginas de cidade/período indexáveis sem eventos](https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/731), criada no repositório do frontend com evidências, critérios de aceite, CTA, métricas e ownership de W09 preservado.

## Canal, CTA e métrica
**Canal:** Google Search → página de cidade/período → página de evento.

**CTA do estado vazio:** Ver todos os eventos em {cidade}.

**Métrica principal:** cliques das páginas de descoberta para páginas individuais de eventos.

**Métricas complementares:** impressões, cliques e CTR por URL de cidade/período; sessões orgânicas em páginas de eventos; intenção de compra/início de checkout quando instrumentado.

**Baseline:** N/D. Não há dados de Search Console/GA4 disponíveis nesta execução.

## Coordenação consultada
- CURRENT_STATE.md SHA 5a531c3469945a62f589a4a8d4f228c733144a3a: última consolidação encontrada em 30/10/2026; não reflete issues recentes de Cutinapp.
- PRIORITIES.md SHA fd4d80e89b89753bb68c53e2bbd631803e8b2d68: alocação histórica de 30/10; P1 inclui SEO que impeça indexação comercial e P2 inclui expansão editorial após P0/P1.
- BLOCKERS.md SHA 3472cea057d2835ed7f151bae7f3ec404700f936: contém FIN-P0-001, mas não espelha a issue Cutinapp #643.
- Worklog e claim concluídos de AUX-03 em 29/11 consultados.
- Assignment AUX-03 W2: AVAILABLE; W1: BLOCKED; W3: DONE.
- Issues #728, #729 e #730 abertas e já encaminhadas a W09; #731 trata somente dos snapshots de período vazios.
- Issue #643 permanece aberta (P0 runtime/Nginx); issue #637 permanece aberta e claimada para atribuição first-touch.

## Ownership e limites
- scripts/generate-seo-snapshots.mjs permanece sob ownership de W09 conforme issues #728–#730.
- Esta entrega é um handoff de aquisição/SEO, não transfere ownership.
- Nenhum código de produto alterado; nenhuma branch ou PR de produto criada.
- Nenhum merge, build, deploy ou acesso à VPS.
- Não foram inventados eventos, cidades com oferta, disponibilidade ou resultados de indexação.

## Próxima ação
1. W00 encaminhar #731 a W09 e coordenar o escopo com #728–#730 sem fundir ownership.
2. W09 avaliar a correção no gerador existente e validar sitemap/robots no mesmo SHA.
3. Após runtime GO, AUX-03 validar uma cidade real e seus recortes no HTML público.
4. Medir cliques para eventos e CTR por URL com Search Console/GA4.

**Precisa da conta principal:** SIM — para coordenação W00/W09 e liberação do runtime público para validação.

## Estado
ISSUE_731_CREATED — SEO_GAP_CONFIRMED_IN_CODE — LIVE_EMPTY_URLS_NOT_VERIFIED — W09_HANDOFF_REQUIRED — NOT_IMPLEMENTED — NOT_DEPLOYED.

## Fontes oficiais
- Google Search Central — [Control what you share with Google Search](https://developers.google.com/search/docs/crawling-indexing/control-what-you-share).
- Google Search Central — [Robots meta tag specifications](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag).
- Google Crawling Infrastructure — [Managing crawling of faceted navigation URLs](https://developers.google.com/crawling/docs/faceted-navigation).