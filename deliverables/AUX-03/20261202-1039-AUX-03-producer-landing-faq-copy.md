# AUX-03 — 2026-12-02
## FAQ de conversão e kit social para a landing de produtores

### Objetivo
Reduzir dúvidas comerciais antes do cadastro de produtores e melhorar a conversão da landing pública `/for-producers`, sem criar outra pauta de blog enquanto os conteúdos anteriores aguardam publicação.

### Área
Aquisição de produtores, copy comercial, landing page, SEO editorial e distribuição social.

### Oportunidade

#### Confirmado
- Na `main` do frontend, `src/pages/ProducerLandingPage.js` ainda comunica trial de 30 dias e assinatura após o período de avaliação (SHA `10d8549cd9ba3abaa3427c0c040239bbcf523e5e`).
- Na API, `config/subscriptions.php` declara Cutinapp com `subscription_enabled=false`, `monetization_model=transaction_fee` e `plans=[]` (SHA `380033cdb502c34896b907ae2209c91e31f7f14f`).
- PR #724 corrige a copy visível da landing para remover trial/assinatura obrigatória, preservar o CTA **Cadastrar minha produção** e explicar que taxas por transação e do meio de pagamento podem se aplicar. PR está aberto, não integrado.
- PR #727 corrige title/description/Schema.org da landing e declara dependência de #724 ou do mesmo release. PR está aberto e Draft.
- PR #726 propõe colocar o CTA do primeiro evento acima do checklist de onboarding; ainda aberto e sem validação de runtime nesta execução.
- A landing já descreve criação/publicação de eventos, ingressos/lotes, itens opcionais, páginas públicas compartilháveis, participantes, check-in por QR Code, agenda recorrente e reutilização de edições.
- Metricool identifica a marca Cutinapp, mas `networksData` contém somente Google Business Profile; Instagram não está conectado.
- A consulta de posts agendados de 02/12 a 09/12 retornou lista vazia.
- As métricas de website consultadas no Metricool para 02/11–02/12 retornaram pageViews/visits/visitors/posts como zero e fontes/páginas/posts sem linhas. Isso descreve a resposta da integração, não comprova ausência de visitas reais.
- A abertura pública do domínio Cutinapp não ficou acessível nesta consulta; publicação e runtime não foram validados.

#### Hipótese
Uma FAQ visível e específica pode reduzir objeções sobre cobrança, início, compartilhamento, operação e recorrência, aumentando a proporção de visitantes que clicam em **Cadastrar minha produção**. Não há teste A/B nem uplift medido.

#### Recomendação
Incluir o bloco FAQ na mesma frente editorial de PR #724 ou em patch aprovado pelo owner, e integrar #724 e #727 no mesmo release. Não criar PR concorrente para `ProducerLandingPage.js`.

### Trabalho realizado
1. Consultei `CURRENT_STATE.md`, `PRIORITIES.md`, `BLOCKERS.md`, worklog/claim recentes e assignment AUX-03 W2.
2. Consultei diretamente issues #731, #728, #729, #730, #643 e #637.
3. Consultei PRs #722, #724, #725, #726 e #727, seus diffs, estados e comentários.
4. Comparei a copy atual da landing com a configuração comercial real da API.
5. Consultei o estado da marca Cutinapp e dados de distribuição no Metricool.
6. Pesquisei páginas comerciais concorrentes para identificar dúvidas que o mercado responde explicitamente (taxas/custos, início, venda, check-in e gestão). Não importei alegações de concorrentes para a Cutinapp.
7. Preparei FAQ para a landing e kit de carrossel/Stories.
8. Publiquei recomendação editorial no PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7347279873
9. Não alterei código de produto, não criei branch/PR de produto, não fiz merge/build/deploy e não acessei VPS.

### Entregável — FAQ pronto para integração

**H2: Perguntas frequentes para produtores de eventos**

**A Cutinapp exige mensalidade para começar?**  
Não há assinatura obrigatória para começar. Taxas por transação e do meio de pagamento podem ser aplicadas às vendas. Confira as condições apresentadas antes de vender.

**Como começo a usar a Cutinapp?**  
Crie sua conta, cadastre sua produção e prepare as informações do primeiro evento.

**Posso compartilhar uma página pública do evento?**  
Sim. Depois de publicar, use a página do evento para compartilhar as informações com seu público.

**Consigo organizar ingressos e participantes?**  
A Cutinapp reúne recursos para configurar ingressos e lotes, itens opcionais e gestão dos participantes vinculados ao evento.

**Como funciona o check-in?**  
Os ingressos emitidos podem ser validados por QR Code, conforme os recursos e permissões disponíveis para a operação.

**Posso organizar eventos recorrentes?**  
A plataforma oferece recursos de agenda recorrente e reutilização de edições. Revise data, local, atrações e ingressos antes de publicar cada edição.

**CTA final:** Cadastrar minha produção.

### Kit social derivado

#### Carrossel — 8 telas
1. Produtor: seu próximo evento começa com uma produção organizada.
2. Cadastre sua produção na Cutinapp.
3. Prepare a página pública do evento.
4. Organize ingressos, lotes e itens.
5. Compartilhe o link com seu público.
6. Acompanhe participantes e check-in.
7. Comece sem assinatura obrigatória. Taxas por transação e do meio de pagamento podem se aplicar.
8. **Cadastre sua produção.**

#### Legenda
Seu evento não precisa começar com várias ferramentas desconectadas.

Na Cutinapp, você pode organizar sua produção, preparar a página pública, configurar ingressos e acompanhar participantes e check-in.

Não há assinatura obrigatória para começar. Taxas por transação e do meio de pagamento podem se aplicar; confira as condições antes de vender.

Quer conhecer o fluxo? **Cadastre sua produção na Cutinapp.**

#### Stories — 3 telas
1. Você organiza eventos? O que mais dá trabalho: divulgação, ingressos, lista ou check-in? (enquete)
2. A Cutinapp conecta página pública, ingressos, participantes e operação do evento.
3. Quer preparar seu próximo evento? **Cadastre sua produção.**

**Nota de distribuição:** peças preparadas, não publicadas nem agendadas. Instagram não aparece conectado ao Metricool nesta consulta. Confirmar visualmente os recursos no runtime antes de publicar as alegações de produto.

### Canal
- Principal: landing `/for-producers`.
- Orgânico: Google Search para dúvidas de plataforma de eventos/ingressos e FAQ visível.
- Social: Instagram carrossel e Stories, após conexão e revisão.

### CTA
**Cadastrar minha produção**.

### Métricas
- Principal: cliques únicos no CTA / sessões únicas da landing.
- Intermediárias: scroll até FAQ, expansão/clique em perguntas se houver instrumentação, cadastro concluído, produção criada.
- Negócio: primeiro evento publicado em 7 e 30 dias.
- Baseline: N/D. Não criar tracking paralelo à issue #637.

### Evidências
- Landing main: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/blob/main/src/pages/ProducerLandingPage.js
- Configuração comercial da API: https://github.com/petertecnetdev/api.petertecnet.com.br/blob/main/config/subscriptions.php
- PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724
- Comentário AUX-03 em #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7347279873
- PR #727: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/727
- PR #726: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/726
- Issue #637 (atribuição): https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637

### Próxima ação
1. Owner do PR #724 revisar a FAQ e decidir sua inclusão sem abrir frente concorrente.
2. W00/owner coordenar #724 e #727 no mesmo release.
3. Conta principal liberar validação de runtime e conectar Instagram ao Metricool.
4. AUX-03 validar a landing em mobile e medir cliques/cadastros/primeiros eventos após publicação.

### Precisa da conta principal
SIM — revisão/integração do release, liberação de runtime público e conexão do Instagram.

### Estado
FAQ_COPY_READY — SOCIAL_COPY_READY — PR724_COMMENT_POSTED — PR724_OPEN — PR727_DRAFT — INSTAGRAM_NOT_CONNECTED — NOT_PUBLISHED — NOT_DEPLOYED.
