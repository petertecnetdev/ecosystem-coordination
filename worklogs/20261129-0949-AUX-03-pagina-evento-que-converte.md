# AUX-03 — Worklog 2026-11-29 09:49 BRT
## Artigo SEO e kit social: página de evento que ajuda o público a decidir

## Objetivo
Produzir conteúdo evergreen de alta intenção para aquisição de produtores, orientando como organizar uma página pública de evento antes de divulgá-la. Evitar repetição do artigo regulatório de 28/11 e dos trabalhos técnicos #728–#730.

## Área
SEO editorial, conteúdo para produtores, páginas públicas de eventos, conversão, compartilhamento e distribuição social.

## Coordenação consultada
- CURRENT_STATE.md, PRIORITIES.md, BLOCKERS.md e COMMANDS.md.
- Entregável, worklog, claim e handoff AUX-03 de 28/11.
- Issues #643 e #728–#730.
- PRs #722, #724, #726 e #727.
- Marca Cutinapp e agendamentos no Metricool.

## Confirmado
- CURRENT_STATE.md registra última consolidação W00 em 30/10/2026; PRIORITIES.md mantém a alocação CMD-008 de 30/10; BLOCKERS.md contém FIN-P0-001, mas não espelha a issue Cutinapp #643. W00 deve reconciliar o estado, sem AUX-03 alterar ownership global.
- #643 permanece aberta e descreve Nginx servindo release diferente do SHA validado; runtime público sem GO comprovado.
- #728, #729 e #730 permanecem abertas e são escopos técnicos distintos já encaminhados a W09/W00.
- PR #722, #724 e #726 permanecem abertos; PR #727 permanece aberto e Draft.
- PR #724 propõe CTA "Cadastrar minha produção"; PR #726 propõe CTA prioritário para primeiro evento. Ambos ainda não devem ser tratados como comportamento em produção.
- Metricool retorna marca cutinapp, ID 7119630, timezone America/Sao_Paulo e apenas Google Business Profile em networksData; Instagram não aparece conectado.
- Consulta de posts agendados para 29/11–06/12/2026 retornou lista vazia.
- Pesquisa pública por páginas de eventos do domínio Cutinapp não retornou URLs. A abertura direta de https://cutinapp.petertecnet.com.br retornou HTTP 530 nesta execução.
- Nenhum evento público da Cutinapp foi encontrado para usar como exemplo verificável; nenhum evento de terceiros foi apresentado como evento da plataforma.
- Google Search Central recomenda URL única e página dedicada por evento, dados precisos de nome/data/local e localização detalhada; rich results não são garantidos.

## Hipótese
Um checklist prático de qualidade de página pode ajudar produtores a reduzir dúvidas pré-compra e melhorar a conversão de visitantes em intenção de participação. Não há baseline, experimento ou uplift comprovado.

## Trabalho realizado
1. Consultei os arquivos de coordenação e o histórico editorial mais recente.
2. Revisei os escopos de #643 e #728–#730 para evitar duplicação.
3. Revalidei os estados de #722, #724, #726 e #727.
4. Consultei Metricool: marca, redes conectadas e agendamentos futuros.
5. Pesquisei páginas públicas da Cutinapp; nenhum evento da plataforma foi recuperado nesta execução e o domínio retornou HTTP 530.
6. Pesquisei documentação oficial Google Event structured data.
7. Produzi artigo evergreen completo, SEO title, slug, meta description, estrutura H1/H2, FAQ, checklist e referências.
8. Produzi kit social com carrossel de 8 telas, legenda, Stories e roteiro de Reel de 20 segundos.
9. Defini CTA, UTMs e métricas de aquisição.
10. Não publiquei nem agendei: runtime sem GO, Instagram não conectado e landing sem validação pública.
11. Não alterei código, não criei branch/PR de produto, não fiz merge/build/deploy e não acessei VPS.

## Entregável
deliverables/AUX-03/20261129-0949-AUX-03-artigo-pagina-evento-que-converte.md

## Canal
Google Search → artigo → landing de produtores; Instagram carrossel/Reel/Stories após conexão e aprovação.

## CTA
"Cadastrar minha produção" após validação e publicação da landing. Antes disso, CTA apenas como copy preparada, não como link ativo.

## Métrica
Principal: produtores que publicam primeiro evento em até 7 dias após chegar à landing, por origem observável.
Intermediárias: impressões/CTR, sessões orgânicas, cliques artigo→landing, salvamentos/compartilhamentos, cliques de perfil e cadastros.
Baseline: N/D.

## Evidências
- Google Event structured data: https://developers.google.com/search/docs/appearance/structured-data/event
- Cutinapp #643: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/643
- Cutinapp #728: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/728
- Cutinapp #729: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/729
- Cutinapp #730: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/730
- PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724
- PR #726: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/726
- PR #727: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/727
- Metricool brand ID 7119630; scheduled posts 29/11–06/12 returned empty.
- Public site open attempt returned HTTP 530; no Cutinapp event URLs surfaced in public search.

## Próxima ação
W00: reconciliar CURRENT_STATE/PRIORITIES/BLOCKERS e designar operador editorial após runtime GO.
Operador editorial: cadastrar artigo como rascunho e validar URL/canonical/OG/Schema/links.
Conta principal: conectar Instagram ao Metricool e aprovar arte.
AUX-03: validar publicação, indexação e conversão depois da liberação.

## Precisa da conta principal
SIM — runtime GO, operador/CMS autorizado, conexão/aprovação do Instagram e acesso a GA4/Search Console.

## Estado
CONTENT_READY — SOCIAL_KIT_READY — RUNTIME_NOT_GO — INSTAGRAM_PENDING — CMS_PENDING — NOT_PUBLISHED.
