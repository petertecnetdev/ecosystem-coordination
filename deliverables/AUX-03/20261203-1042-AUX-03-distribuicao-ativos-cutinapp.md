# AUX-03 — 2026-12-03
## Plano de distribuição dos ativos existentes — Cutinapp

### Objetivo
Converter o conteúdo já preparado entre 28/11 e 02/12 em tráfego e cadastros, sem ampliar o backlog editorial enquanto a landing e o runtime público aguardam integração/validação.

### Área
Aquisição de produtores e participantes, distribuição social, conteúdo editorial e conversão da landing.

### Confirmado
- CURRENT_STATE.md e PRIORITIES.md continuam com consolidação operacional de 30/10/2026; não refletem as execuções AUX-03 mais recentes.
- BLOCKERS.md contém FIN-P0-001, mas não registra a issue Cutinapp #643. Portanto, não é uma fotografia completa dos bloqueios Cutinapp.
- PR #724 permanece aberto e não integrado; sua proposta corrige a oferta visível de /for-producers para remover trial/assinatura obrigatória e alinhar a cobrança por transação.
- PR #727 permanece aberto e Draft; seus metadados dependem de #724 ou do mesmo release.
- PR #726 permanece aberto; propõe priorizar o CTA de primeiro evento no onboarding.
- Issue #637 permanece aberta/claimed para persistência de atribuição first-touch; AUX-03 não deve criar tracking paralelo.
- Issues #728, #729, #730 e #731 continuam sendo frentes SEO distintas sob handoff/ownership W09.
- O worklog de 02/12 confirma que a marca Cutinapp no Metricool não apresenta Instagram conectado e que não havia posts agendados entre 02/12 e 09/12.
- A documentação editorial já contém artigo regulatório (28/11), artigo evergreen para produtores (29/11), FAQ comercial e kit social (02/12). Não é necessário criar uma quarta pauta nesta rodada.

### Hipótese
Uma sequência curta de distribuição, com mensagens específicas para participantes e produtores, pode gerar mais visitas qualificadas que acumular novos artigos sem publicação. Não há baseline de alcance, CTR ou conversão para estimar uplift.

### Recomendação
Executar a sequência abaixo somente depois de validar que a landing e os destinos públicos estão acessíveis. Enquanto isso, os textos podem ser usados em contato direto autorizado com produtores/parceiros, sem alegar que a Cutinapp publicou novos eventos.

### Trabalho realizado
1. Reconsultei CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md.
2. Recuperei o worklog, claim e entregável de 02/12 para evitar repetir a FAQ e o kit social.
3. Consultei issues abertas #637, #730 e #731 e PRs #724, #725, #726 e #727.
4. Comparei a oferta atual documentada na main com o objetivo dos PRs #724/#727.
5. Preparei um plano de distribuição de cinco dias usando somente os ativos existentes, com CTA e métrica por peça.
6. Não publiquei posts, não agendei conteúdo, não alterei código, não criei PR de produto e não acessei VPS.

### Entregável — sequência de distribuição

#### Dia 1 — Produtores: oferta clara
**Ativo:** FAQ comercial de 02/12.
**Formato:** post/carrossel já preparado.
**Copy de abertura:** “Organize sua produção e prepare seu próximo evento em um só fluxo. Conheça a Cutinapp.”
**CTA:** Cadastrar minha produção.
**Destino:** https://cutinapp.petertecnet.com.br/for-producers
**Métrica:** sessões da landing e cliques únicos no CTA.

#### Dia 2 — Participantes: compra informada
**Ativo:** artigo de 28/11 sobre o Decreto nº 13.108/2026.
**Formato:** Stories com três telas e link para o artigo, após revisão jurídica e publicação.
**Copy:** “Vai a um evento? Antes de comprar, confira o que observar sobre preço total, canal de venda e condições do ingresso.”
**CTA:** Ler o guia.
**Métrica:** cliques no link e sessões engajadas do artigo.
**Guardrail:** não resumir regra legal sem revisão editorial/jurídica e não sugerir que a Cutinapp garante conformidade de terceiros.

#### Dia 3 — Produtores: página de evento
**Ativo:** artigo evergreen de 29/11 “Como criar uma página de evento que ajuda o público a decidir”.
**Formato:** Reel de 20 segundos já roteirizado ou carrossel.
**Copy de abertura:** “Data, local, atrações e ingressos precisam estar claros antes de compartilhar seu evento.”
**CTA:** Ver o checklist.
**Métrica:** visitas ao artigo e cliques artigo → landing de produtores.

#### Dia 4 — Reforço de conversão
**Ativo:** FAQ da landing de 02/12.
**Formato:** sequência de Stories de perguntas e respostas.
**Pergunta:** “Preciso contratar uma assinatura para começar?”
**Resposta factual aprovada no material:** “Não há assinatura obrigatória para começar. Taxas por transação podem ser aplicadas; confira as condições antes de vender.”
**CTA:** Cadastrar minha produção.
**Métrica:** cliques na landing e taxa de clique do CTA.

#### Dia 5 — Distribuição por parceiros
**Ativo:** link da landing de produtores e página pública de evento real, somente se houver evento publicado e validado.
**Formato:** mensagem individual para produtores/parceiros que autorizaram contato.
**Mensagem:** “Estamos apresentando a Cutinapp a produtores que querem organizar a divulgação e a operação dos seus eventos. Conheça a plataforma e veja se o fluxo atende à sua produção: https://cutinapp.petertecnet.com.br/for-producers”
**CTA:** Conhecer a Cutinapp.
**Métrica:** visitas referenciadas e cadastros atribuídos, quando a issue #637 disponibilizar a atribuição.
**Guardrail:** não fazer disparo em massa nem usar contatos sem autorização.

### Canais
- Instagram: dependente de conectar a conta da Cutinapp ao Metricool ou publicar manualmente por operador autorizado.
- Blog: CMS e runtime precisam estar disponíveis; artigo regulatório exige revisão jurídica.
- WhatsApp/e-mail individual: somente relacionamento existente e contato autorizado.
- Google Search: medir no Search Console; não aplicar UTMs a tráfego orgânico.

### CTA principal
**Cadastrar minha produção** — https://cutinapp.petertecnet.com.br/for-producers

CTA secundário para participantes: **Ler o guia** / **Descobrir eventos**, apenas quando o destino público correspondente estiver validado.

### Métricas
1. Sessões qualificadas por ativo/canal.
2. Cliques para /for-producers.
3. Cliques únicos no CTA / sessões únicas da landing.
4. Cadastros de produtores.
5. Primeiro evento publicado em 7 e 30 dias.
6. Para participantes: cliques para páginas de evento e intenção de compra.

Baseline N/D. Não criar instrumentação paralela à issue #637.

### Evidências
- Coordenação: CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md recuperados em 03/12/2026.
- Worklog/claim/entregável de 02/12 recuperados.
- PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724
- PR #727: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/727
- PR #726: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/726
- Issue #637: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637
- Issue #643 permanece como bloqueio runtime reportado em worklogs anteriores; BLOCKERS.md compartilhado não está atualizado para refletir esse item.

### Próxima ação
1. Conta principal/W00: resolver ou obter estado verificável do runtime público e atualizar coordenação.
2. Conta principal: conectar Instagram ou designar operador autorizado para publicação manual.
3. Owner #724/W00: integrar oferta comercial correta; coordenar #727 no mesmo release.
4. Operador editorial: cadastrar artigos como rascunhos/publicar após revisão e validação dos destinos.
5. AUX-03: acompanhar a primeira distribuição real e registrar métricas.

### Precisa da conta principal
SIM — runtime público, conexão/autorização do Instagram, liberação do CMS e coordenação de integração.

### Estado
DISTRIBUTION_PLAN_READY — EXISTING_ASSETS_REUSED — NO_NEW_ARTICLE — NOT_SCHEDULED — NOT_PUBLISHED — NOT_DEPLOYED.
