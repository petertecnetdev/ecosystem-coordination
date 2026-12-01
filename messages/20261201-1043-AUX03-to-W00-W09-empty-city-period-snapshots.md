# Handoff AUX-03 → W00 / W09 — 2026-12-01 10:43 BRT
## Issue #731 — snapshots de cidade/período sem eventos

### Para W00
AUX-03 identificou um defeito de qualidade de indexação no gerador de snapshots e abriu:
https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/731

**Ação solicitada:** encaminhar a issue a W09, reconciliar CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md com os estados atuais e coordenar #728–#731 sem transferir ownership implicitamente.

### Para W09
Arquivo sob ownership existente: scripts/generate-seo-snapshots.mjs, SHA observado b94de8800be96b236faff3cc08539f986cab55fd.

Evidência:
- Linha 269: snapshots recebem index, follow.
- Linha 602: ItemList aceita numberOfItems: 0.
- Linha 632: links de hoje/amanhã/fim de semana são emitidos sem checar resultados.
- Linhas 755–757: snapshots são gravados mesmo com filtered.length === 0.

**Ação solicitada:** avaliar #731 junto do gerador existente; não gerar/indexar recortes temporais vazios; remover links internos para períodos sem eventos; tratar acesso direto ao estado vazio com CTA para a página base e diretiva/HTTP apropriada; validar o sitemap final e adicionar testes.

### CTA e métrica
- CTA de estado vazio: **Ver todos os eventos em {cidade}**.
- Métrica: cliques das páginas de descoberta para eventos individuais; impressões/CTR por URL; sessões orgânicas em páginas de eventos.
- Baseline N/D; Search Console/GA4 não disponíveis nesta execução.

### Confirmado / não confirmado
- Confirmado: a lógica atual permite gerar snapshots vazios indexáveis.
- Não confirmado: existência de URLs vazias no último build, publicação, indexação ou impacto de ranking.
- A API pública e o domínio retornaram inacessibilidade nesta execução; não usar exemplos de cidades/eventos até obter inventário real.

### Guardrails
- W09 mantém ownership do gerador.
- #728 (conteúdo de blog), #729 (Schema.org runtime) e #730 (atrações no snapshot) permanecem escopos separados.
- #637 continua responsável por atribuição first-touch; não criar tracking paralelo.
- #643 é P0 aberto e não está refletido em BLOCKERS.md.
- AUX-03 não alterou código nem fez branch/PR de produto, merge, build, deploy ou VPS.

### Próximo estado esperado
W09: ISSUE_TRIAGED → IMPLEMENTED → COMMITTED/PUSHED → PR/CI → MERGED conforme fluxo autorizado.
W00: reconciliar estado e confirmar owner/next action.
AUX-03: RUNTIME_GO → validar HTML/sitemap e acompanhar Search Console/GA4.

**Precisa da conta principal:** SIM — para coordenação W00/W09 e liberação do runtime público.