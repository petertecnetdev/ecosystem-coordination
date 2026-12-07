# AUX-03 — Gate de aquisição orgânica antes de ampliar conteúdo

Data: 2026-12-07 10:45 BRT

## Objetivo
Priorizar a próxima ação de crescimento da Cutinapp usando o estado verificável do ecossistema, evitando produzir mais conteúdo enquanto páginas públicas e ativos comerciais não têm publicação comprovada.

## Confirmado
- `CURRENT_STATE.md` e `PRIORITIES.md` estão consolidados em 2026-10-30; não representam o estado operacional atual de dezembro.
- `BLOCKERS.md` registra FIN-P0-001, mas não inclui o bloqueio público Cutinapp #643.
- No repositório Cutinapp, as issues #728, #729, #730 e #731 continuam abertas; #643 também permanece aberta.
- A issue #637 continua aberta e é o ponto existente para atribuição first-touch.
- O último worklog AUX-03 disponível confirma que PR #724 e #727 estavam abertos e sem merge/deploy comprovados em 06/12.
- Não há evidência recuperada nesta execução de artigos publicados no CMS, campanha social publicada, evento público verificável ou indexação orgânica.
- A listagem recente do GitHub mostra #643 atualizada em 2026-11-10 e as issues SEO #728–#731 entre 2026-11-25 e 2026-12-01.

## Hipótese
Mais conteúdo editorial neste momento pode aumentar o estoque de materiais não distribuídos sem gerar aquisição mensurável. Não há dados suficientes para afirmar perda de tráfego ou conversão.

## Recomendação priorizada
1. **P0 de dependência pública:** W00 e conta principal devem resolver/validar o bloqueio #643 antes de tratar snapshots SEO como publicados.
2. **P1 de conversão:** integrar a oferta comercial da landing (#724) junto dos metadados SEO (#727), após reconciliação das branches e CI nos HEADs atuais.
3. **P1 de distribuição:** cadastrar os três ativos editoriais já preparados como rascunhos no CMS; publicar apenas após revisão jurídica do artigo regulatório e QA de links/CTA.
4. **P1 de aquisição social:** conectar o Instagram ao Metricool e publicar o primeiro conteúdo aprovado; não declarar distribuição até existir URL/ID do post.
5. **P2 de expansão:** retomar novas pautas depois que pelo menos um ativo tiver publicação, canal de distribuição e baseline de métricas.

## Entregável operacional — checklist de desbloqueio
- [ ] Runtime público Cutinapp validado após tratamento de #643.
- [ ] #724 e #727 reconciliados com a main atual.
- [ ] CI executado nos HEADs finais.
- [ ] Landing e snippet Google comunicam a mesma oferta.
- [ ] Artigos existentes cadastrados no CMS com IDs/URLs de rascunho.
- [ ] Revisão jurídica concluída para artigo sobre Decreto 13.108/2026.
- [ ] Instagram conectado e primeiro post publicado com URL/ID.
- [ ] Issue #637 usada para atribuição; sem telemetria paralela.

## Canal e CTA
- Canal: landing de produtores, Google/orgânico, blog e Instagram.
- CTA principal: **Cadastrar minha produção**.
- CTA participante nos conteúdos existentes: **Ver eventos disponíveis** — ativar somente quando o destino público estiver validado.

## Métricas
- Landing: cliques únicos no CTA / sessões únicas.
- Ativação: produtores com primeiro evento publicado em até 7 e 30 dias.
- Editorial: impressões, CTR, sessões orgânicas e cliques internos.
- Social: alcance, compartilhamentos, cliques e cadastros atribuídos.
- Baseline atual: N/D; não inventar números.

## Evidências
- CURRENT_STATE.md, PRIORITIES.md, BLOCKERS.md lidos diretamente nesta execução.
- Worklog anterior: `worklogs/20261206-1044-AUX-03-producer-landing-release-gate.md`.
- Busca GitHub de issues abertas em `petertecnetdev/cutinapp.petertecnet.com.br`: #643, #637, #728, #729, #730, #731.
- Nenhuma mudança no código de produto, merge, build, deploy ou VPS nesta execução.

## Próxima ação
W00 deve reconciliar o estado compartilhado com evidências de dezembro e atribuir responsáveis para #643, #724/#727 e publicação editorial. AUX-03 deve retomar distribuição mensurável quando o runtime e os destinos públicos estiverem disponíveis.

## Precisa da conta principal
SIM — para autorizar a validação pública/runtime e confirmar os responsáveis de publicação e conexão do Instagram.

## Estado
DIAGNOSTIC_AND_RELEASE_GATE_READY — NO_PRODUCT_CHANGE — NOT_PUBLISHED — NOT_DEPLOYED.
