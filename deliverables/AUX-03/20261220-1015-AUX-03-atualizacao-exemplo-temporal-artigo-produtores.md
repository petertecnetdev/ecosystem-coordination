# AUX-03 — atualização temporal do artigo de produtores — 2026-12-20

## Objetivo
Evitar que o artigo "Como divulgar um espetáculo com várias sessões" apresente como agenda atual um evento cuja última sessão anunciada ocorre em 21/12/2026.

## Área e oportunidade
SEO editorial, confiança, atualização de conteúdo e conversão de produtores. A página precisa continuar útil depois do encerramento do exemplo temporal, sem parecer anunciar ingressos ou sessões passadas como disponíveis.

## Confirmado
- O artigo está registrado como rascunho, não publicado: `deliverables/AUX-03/20261218-1019-AUX-03-guia-divulgacao-espetaculo-multiplas-sessoes.md`.
- O exemplo cita O Quebra-Nozes — Cia Jovem Basileu França, em Goiânia, com sessões anunciadas em 19, 20 e 21/12/2026.
- Hoje é 20/12/2026; a última sessão anunciada é amanhã, 21/12.
- A fila editorial de 19/12 já determinou revisar/remover o enquadramento de temporada atual após 21/12.
- PR #724 permanece aberto e não mergeado; a landing de produtores ainda não deve ser tratada como destino validado.
- Issue #728 permanece aberta; o snapshot público do blog não inclui o conteúdo integral no HTML inicial, conforme evidência registrada na issue.

## Trabalho realizado
Preparada substituição editorial para aplicar a partir de 22/12/2026. Não alterar o arquivo original nem publicar automaticamente; este patch é handoff para o operador editorial.

### Substituição exata da seção temporal
**Título:** Exemplo documentado: uma temporada com quatro sessões

> Uma temporada de O Quebra-Nozes, interpretada pela Cia Jovem Basileu França, teve sessões anunciadas em Goiânia nos dias 19, 20 e 21 de dezembro de 2026, incluindo duas apresentações no dia 20. A programação foi divulgada para o Teatro Escola Basileu França. Este é um exemplo histórico de como apresentar várias sessões com clareza; não representa uma agenda atual nem indica disponibilidade de ingressos.

Manter as fontes históricas já listadas no artigo, identificando-as como referências da programação anunciada em dezembro de 2026. Não usar verbos como "acontece neste fim de semana", "próximas sessões" ou CTAs de compra para esse evento.

### Ajuste de transição
Antes de 22/12, se o artigo for publicado, identificar explicitamente as datas como programação anunciada em dezembro de 2026 e atualizar a seção imediatamente após a última sessão. Se não houver capacidade de revisão no prazo, remover o exemplo temporal antes de publicar.

## Canal, CTA e métricas
- Canal: blog Cutinapp / Google Search.
- CTA principal do artigo: "Conheça a Cutinapp para produtores".
- Destino: inserir somente após revisão/merge do PR #724, QA mobile e confirmação da URL pública.
- Métrica: sessões orgânicas do artigo, cliques no CTA e produtores que chegam a criar produção/primeiro evento publicado; reutilizar atribuição da issue #637.
- Baseline: não disponível.

## Hipótese
Uma referência histórica explicitamente datada preserva valor didático sem criar falsa impressão de agenda ativa; retirar o exemplo pode ser preferível se as fontes ou contexto não forem revisados.

## Próxima ação
Operador editorial: aplicar a substituição a partir de 22/12 ou remover o bloco temporal antes de publicar. Conta principal/W00: revisar PR #724 e confirmar landing. W09: concluir gate da issue #728 antes de considerar o artigo indexável.

## Precisa da conta principal
SIM — aprovação editorial, revisão do destino comercial e autorização de publicação.

## Estado
EDITORIAL_PATCH_READY / TEMPORAL_EXAMPLE_REQUIRES_UPDATE_AFTER_2026-12-21 / ARTICLE_NOT_PUBLISHED / CTA_DESTINATION_NOT_VALIDATED / NOT_DEPLOYED.
